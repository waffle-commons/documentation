# How to Run on Kubernetes

> **Release:** `0.1.0-beta8` &nbsp;|&nbsp; *Probes, graceful shutdown and migrations (OPS-01/02/03, RFC-023, RFC-014)*

This guide deploys an application built from the skeleton's production image so that Kubernetes routes
traffic only to ready pods, drains a pod before it stops, and migrates the schema before the new version
takes traffic. The skeleton ships every piece wired; what remains is your manifest.

## 1. Point the probes at `/healthz` and `/readyz`

`pipeline`'s `ProbeMiddleware` serves both paths:

- **`/healthz` — liveness.** `200 {"status":"ok"}` while the worker can serve a request. It never checks a
  dependency: one database blip must not restart every pod.
- **`/readyz` — readiness.** Runs the registered probes and answers `200 {"status":"ok"}` when ready,
  `503 {"status":"unavailable"}` otherwise. The public body names no dependency; the per-probe report goes
  only to the bearer token or an exact `REMOTE_ADDR` of `waffle.telemetry.metrics.allowed_ips`, the same access
  rule as `/waffle-metrics`. The template apps grant nobody by default, the loopback address included: set
  `METRICS_TOKEN` (`openssl rand -hex 32`) or list the scraper's address. In production a token that fails the
  key-material rule stops the boot; in `dev` and `test` it is ignored with a warning, so it grants nothing. A request
  that reaches the pod through a proxy (it carries `Forwarded`, `X-Forwarded-For` or a similar header) is never
  granted by its address: it needs the token.

The skeleton registers a probe for the relational pool (`db.pool`) and, when the cache adapter is `redis`,
one for the cache (`cache`). It requires neither: when one is down, the detailed report and `/waffle-metrics` say
so, and the pod stays ready. Every pod shares the database, so requiring it would take them all out of the Service
at once when it restarts, the pages that never query it included.

A probe named in `waffle.health.required` is critical: absent or down, the pod is not ready. List `db.pool` when
the application can serve nothing without its database:

```yaml
# config/app.yaml
waffle:
  health:
    required:
      - db.pool   # the skeleton ships an empty list
```

The middleware is mounted before `TrustedHostMiddleware`, because kubelet probes carry the pod IP as the
`Host` header. Directly ahead of it sits a rate-limit bucket for `/readyz` alone, because every readiness call
queries the database and RFC-023 forbids caching the answer. Each pod has its own (its host name is in the key): a
kubelet or a load balancer probes every pod from one address, and a shared bucket would make them all unready at once:

```yaml
# config/app.yaml
waffle:
  security:
    rate_limit:
      probes:
        enabled: true
        capacity: 60        # a kubelet probe every 5 s spends 12 a minute
        period_seconds: 60
```

The bucket always fails open, so a Redis outage never makes the pod unready, and `/healthz` never counts against
it. Size `capacity` for every caller that shares one source address (the kubelet, and a monitoring system that
reaches the pod from the same node). The application's main and pre-authentication buckets come after the probes and
never see them.

```yaml
          livenessProbe:
            httpGet: { path: /healthz, port: 80 }
            periodSeconds: 10
            failureThreshold: 3
          readinessProbe:
            httpGet: { path: /readyz, port: 80 }
            periodSeconds: 5
            timeoutSeconds: 3
            failureThreshold: 1
```

`timeoutSeconds: 3` leaves room for each check's own timeout, as RFC-023 §3.2 asks, so a dependency that is down or
unreachable yields an answer (a 503 when it is required) instead of a probe that times out, which would take the pod
out of the Service all the same. Opening a database connection gives up after
`waffle.database.connect_timeout` (`DB_CONNECT_TIMEOUT`, 2 s by default). Redis gives up after 1 s, to connect and
to read, on the skeleton's phpredis pools (rate limiter, circuit breaker) and on the cache's Predis client unless
its DSN sets its own timeouts. Kubernetes' default of 1 s would cut a `/readyz` that is still waiting for the
database.

**A frozen database is not bounded.** These timeouts cover a server that is down, slow or unreachable. A PostgreSQL
server that is frozen while its machine still acknowledges packets (stuck storage, a suspended process) triggers none
of them: PHP's driver has no read timeout, so any query on a connection that is already open, the `db.pool` check
included (required or not), holds its worker until the server answers. `max_execution_time` takes effect only then, and restarts the
worker. Kubernetes cuts the probe after `timeoutSeconds` and takes the pod out of the Service; once every worker is
held, `/healthz` fails too and the liveness probe restarts the pod, whose new connections give up after
`connect_timeout`. PgBouncer in front of the database, with its `query_timeout`, bounds this case.

Each `/readyz` call times every probe and exports `waffle_health_check_duration_seconds{check}` and
`waffle_health_check_up{check}` on `/waffle-metrics`.

## 2. Drain before SIGTERM

Kubernetes removes a terminating pod from its Service endpoints, but that takes a moment to reach every
proxy. During that moment the pod must still serve, and `/readyz` should already say "not ready". The
skeleton does it with a **drain marker**:

1. The pod's `preStop` hook creates `/tmp/waffle-draining` (`waffle.health.drain_marker`) and sleeps.
2. While the file exists, `/readyz` answers `503` without running any probe, and PHP keeps serving every
   other path.
3. SIGTERM follows. Caddy closes its listeners and lets the requests in flight finish within
   `grace_period` (`CADDY_GRACE_PERIOD`, 25 s by default).

```yaml
      terminationGracePeriodSeconds: 35   # > preStop sleep (5 s) + grace_period (25 s)
      containers:
        - name: app
          lifecycle:
            preStop:
              exec:
                command: ["sh", "-c", "touch /tmp/waffle-draining && sleep 5"]
```

If `terminationGracePeriodSeconds` is shorter than the sleep plus the grace period, the kubelet kills the
pod in the middle of the drain.

**Without a `preStop` hook** — plain Docker, Compose, ECS — set `CADDY_SHUTDOWN_DELAY` instead (for
example `5s`): after SIGTERM, Caddy keeps serving for that long and answers `/readyz` itself with the public
`503`, then closes its listeners and drains. The orchestrator's stop timeout must exceed the delay plus the
grace period; the skeleton's `docker-compose.prod.yml` sets `CADDY_SHUTDOWN_DELAY: 5s` and
`stop_grace_period: 35s`. Leave it at its `0s` default under Kubernetes, where the marker has already
flipped readiness. This path needs FrankenPHP 1.13.1 or later: 1.12.7 answered `500` to every PHP request
during the delay.

## 3. Keep the root filesystem read-only

The production image runs as a non-root user. Give it the same writable paths as
`docker-compose.prod.yml` — the drain marker in `/tmp`, Caddy's state in `/config` and `/data`, and
`var/` — and nothing else:

```yaml
          securityContext:
            readOnlyRootFilesystem: true
            allowPrivilegeEscalation: false
          volumeMounts:
            - { name: tmp, mountPath: /tmp }
            - { name: caddy-config, mountPath: /config }
            - { name: caddy-data, mountPath: /data }
            - { name: app-var, mountPath: /app/var }
      volumes:
        - { name: tmp, emptyDir: {} }
        - { name: caddy-config, emptyDir: {} }
        - { name: caddy-data, emptyDir: {} }
        - { name: app-var, emptyDir: {} }
```

## 4. Migrate from the release image, before the rollout

The production image ships `bin/` and `migrations/`, so a Job runs the migrations from the very image the
Deployment is about to roll out:

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: app-migrate-1-0-0
spec:
  backoffLimit: 0
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: migrate
          image: registry.example.com/app:1.0.0
          command: ["php", "bin/waffle", "db:migrate"]
          envFrom:
            - secretRef: { name: app }
```

`db:status` and `db:rollback --steps=N` run the same way. Write migrations that the previous version of the
code can still run against, so the old pods keep working while the new ones start — see
[How to: Run Database Migrations](database-migrations.md).

## 5. Feed it its configuration

Everything environment-specific comes from the environment, never from the image: `APP_ENV=prod`,
`APP_DEBUG=0`, `APP_SECRET` and `WAFFLE_AUTH_SECRET` (each must pass the key-material rule, or the boot is
refused in production: generate them with `openssl rand -hex 32`), `METRICS_TOKEN` when something scrapes the pod,
`DB_*`, `REDIS_DSN`, `TRUSTED_HOSTS` (an empty list refuses the boot outside `dev` and `test`). Keep secrets in a Secret, as the Job above does. The CSRF
key derives from `APP_SECRET` unless `WAFFLE_CSRF_SECRET` is set, so give every replica the same `APP_SECRET`:
a token one pod issues must validate on the pod that receives the next request.

## Related

- [Reference: Pipeline — orchestrator probes](../reference/pipeline.md#orchestrator-probes-ops-0102)
- [Reference: Contracts — health checks](../reference/contracts.md#health-checks-ops-01)
- [Reference: Configuration Keys](../reference/configuration-keys.md)
- [How to: Rate-Limit Requests](rate-limit-requests.md)
