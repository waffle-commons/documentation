# Configuration Keys Reference

> **Release:** `0.1.0-beta8` &nbsp;|&nbsp; *Every `waffle.*` key of the skeleton's `config/app.yaml`, with its reader*

Each key below is declared in the skeleton's `config/app.yaml`, except those whose template value reads *not set*:
they are read when present. **Template value** is what that file sets; **default** is what the code uses when the key
is absent. A `%env(VAR)%` value is read from the environment
registry (the process environment wins over `.env`, see [config.md](config.md#environment-registry)).
The keys are frozen by beta8 `[FRZ-03]`; names may still change until then. `waffle.debug`, `waffle.log.channel` and
`waffle.log.stream` were removed in `0.1.0-beta7`: nothing read them (`public/index.php` reads `APP_DEBUG` itself,
and the kernel factory builds its loggers with their channels).

Most keys are read by the application's kernel factory (`App\Factory\*` in the skeleton), not by the
components: a component receives the value through its constructor. Where a component reads a key itself,
the reader names it.

**Production** below means every environment except `dev` and `test` (`SecretFactory::isProduction()`): `prod`,
`staging` or a misspelt name all get the production guards. **The key-material rule** is utils' `KeyMaterial`
([utils.md](utils.md#keymaterial--the-rule-for-a-configured-secret)): at least 32 bytes once a hex or base64 value is
decoded, at least 10 distinct bytes, no repeated 8-byte sequence, no `changeme`. Generate every secret with
`openssl rand -hex 32`. In production a secret that fails it refuses the boot (`WeakSecretException`, naming the
variable, never the value); in `dev` and `test` it is ignored with a warning and replaced by its derivation or a
random per-process value.

## Runtime

| Key | Type | Template value | Default | Read by |
| :--- | :--- | :--- | :--- | :--- |
| `waffle.env` | string | `%env(APP_ENV)%` | the `APP_ENV` process variable, else `prod` | waffle's `AbstractKernel::boot()`, once per worker: the kernel's environment, which decides the write protection of the deprecated compiled container (relaxed in `dev` and `test` only, see [aot.md](aot.md)). With the key absent or empty, the kernel reads `APP_ENV` from the process environment, then falls back to `prod`; that fallback stays through 1.x (*since `0.1.0-beta8`*; before, the kernel read only the process environment). A value that is not a string refuses the boot. Also read by `MetricsFactory` (when the factory is given no environment) and the demo `AuthDemoController`. |
| `waffle.trusted_hosts` | list<string> | `[localhost]` | `[]` | `AppKernelFactory` → `TrustedHostMiddleware`. The `TRUSTED_HOSTS` environment variable (comma-separated) replaces the list when it is set. In production an empty list refuses the boot (`allowEmpty: false`); in `dev` and `test` it disables the check. |

## Probes and shutdown — OPS-01/02

| Key | Type | Template value | Default | Read by |
| :--- | :--- | :--- | :--- | :--- |
| `waffle.health.required` | list<string> | `[]` | `[]` | `HealthFactory` → `ReadinessProbe`. A listed probe is critical; a listed name with no registered probe makes the pod not ready. The skeleton requires none: a database that every instance shares would take them all out at once when it restarts. |
| `waffle.health.drain_marker` | string | `/tmp/waffle-draining` | `null` (no marker) | `HealthFactory` → `ReadinessProbe`. While the file exists, `/readyz` answers 503. |

## Telemetry access — metrics and the readiness report

Read by the skeleton's `App\Factory\MetricsFactory`. One rule grants both `/waffle-metrics` and the detailed `/readyz`
report; see [How to Enable Telemetry and Metrics](../how-to/enable-telemetry-and-metrics.md#in-the-template-apps).

| Key | Type | Template value | Default | Read by |
| :--- | :--- | :--- | :--- | :--- |
| `waffle.telemetry.metrics.token` | string | `%env(METRICS_TOKEN)%` | none (no token access) | `MetricsFactory::token()` → `MetricsMiddleware`, `ProbeMiddleware`. The bearer token. Empty means absent. It follows the key-material rule: in production a weak token refuses the boot; in `dev` and `test` it is ignored with a warning, so it grants nothing. *Added `0.1.0-beta8`.* |
| `waffle.telemetry.metrics.allowed_ips` | list<string> | `[]` | `[]` | `MetricsFactory::allowedIps()`. Exact `REMOTE_ADDR` values (no CIDR ranges); a non-string entry is ignored. A request carrying a proxy-forwarding header is never granted by its address. *Added `0.1.0-beta8`.* |

With both empty, which is the template's setting, nobody is granted, the loopback address included.

`CADDY_GRACE_PERIOD` (25 s) and `CADDY_SHUTDOWN_DELAY` (0 s) are environment variables of the Caddyfile,
not `waffle.*` keys — see [How to: Run on Kubernetes](../how-to/run-on-kubernetes.md#2-drain-before-sigterm).

## Security

| Key | Type | Template value | Default | Read by |
| :--- | :--- | :--- | :--- | :--- |
| `waffle.security.level` | int | `10` | `1` | `Waffle\Commons\Security\Security` itself. The `SecureContainer` integrity ladder, 1 to 10. |
| `waffle.secret` | string | `%env(APP_SECRET)%` | the `APP_SECRET` variable | `SecretFactory::csrf()`. The application's root secret: when `waffle.security.csrf.secret` is empty, the CSRF key is 32 bytes of HKDF-SHA256 over it (context `waffle-commons/csrf/v1`), the same in every worker. In production it must pass the key-material rule; in `dev` and `test`, 32 bytes are enough (it is never a key itself). Never used for `waffle.auth.secret`. |
| `waffle.security.csrf.secret` | string | `%env(WAFFLE_CSRF_SECRET)%` | the `WAFFLE_CSRF_SECRET` variable | `SecretFactory::csrf()`. Optional: set, it is the CSRF key instead of the one derived from `waffle.secret`. It follows the key-material rule; in `dev` and `test` a rejected value gives way to the derivation. |
| `waffle.security.cookie.secure` | bool | `true` | `false` | `AppKernelFactory` → `AnonymousSessionMiddleware($securityContext, forceSecureCookie: …)`. `true` always sets the `WAFFLE_SID` cookie's `Secure` attribute, even when the request reaches PHP over plain HTTP behind a TLS-terminating proxy. In production a missing or `false` value refuses the boot (`InsecureSessionCookieException`); set `false` only for plain-HTTP development. *Added `0.1.0-beta8`.* |
| `waffle.security.cors.allowed_origins` | list<string> | `[]` | `[]` | `AppKernelFactory` → `CorsPolicy`. Empty refuses every cross-origin request. |
| `waffle.security.ssrf.allowed_hosts` | list<string> | `[]` | `[]` | `AppKernelFactory` → `SsrfGuard`. Hosts or CIDR ranges exempted from the private-address check. |

### Rate limiting — NET-01

Read by the skeleton's `App\Factory\RateLimitFactory`. See [How to: Rate-Limit Requests](../how-to/rate-limit-requests.md).

| Key | Type | Template value | Default | Notes |
| :--- | :--- | :--- | :--- | :--- |
| `waffle.security.rate_limit.enabled` | bool | `true` | off | Anything but `true` mounts nothing. |
| `waffle.security.rate_limit.capacity` | int | `120` | `120` | Requests per period, bursts included (`TokenBucket::$capacity`, ≥ 1). |
| `waffle.security.rate_limit.period_seconds` | int | `60` | `60` | Full refill time, 1 to 86 400. |
| `waffle.security.rate_limit.on_storage_failure` | string | `open` | `open` | `open` or `closed` (`StorageFailureMode`); an unknown value means `open`. |
| `waffle.security.rate_limit.trusted_proxies` | list<string> | `[]` | `[]` | Proxy addresses or CIDR ranges whose `X-Forwarded-For` is read: for the buckets, and for the client each denial log names. A non-string entry is ignored; a malformed one refuses the boot. |
| `waffle.security.rate_limit.redis_dsn` | string | `%env(REDIS_DSN)%` | `redis://127.0.0.1:6379` | `redis[s]://[[user]:password@]host[:port]`, database 0. A database index (`/2`), a fragment or any option but the cache's two time limits refuses the boot (*since `0.1.0-beta8`*): it used to be ignored. *Added `0.1.0-beta7`.* |
| `waffle.security.rate_limit.redis_prefix` | string | not set | `waffle:ratelimit:` | The Redis key prefix of every bucket; give each application sharing one Redis its own. |
| `waffle.security.rate_limit.ipv6_prefix_length` | int | not set | `64` (`RateLimitMiddleware::DEFAULT_IPV6_PREFIX_LENGTH`) | Every bucket counts an IPv6 client by this prefix, 1 to 128 (outside refuses the boot). IPv4 clients count by their address. *Added `0.1.0-beta8`.* |
| `waffle.security.rate_limit.pre_auth.enabled` | bool | `true` | on | The bucket mounted just before `AuthenticationMiddleware`: it counts refused credentials, per client IP. An accepted credential, or a request without one, costs nothing. `false` removes it alone. *Added `0.1.0-beta8`.* |
| `waffle.security.rate_limit.pre_auth.capacity` | int | `10` | `10` | Refusals per period. The one that empties the bucket stops the address: for one period, any credential it presents gets a `429` before it is checked. |
| `waffle.security.rate_limit.pre_auth.period_seconds` | int | `60` | `60` | |
| `waffle.security.rate_limit.probes.enabled` | bool | `true` | on | The bucket for `/readyz` alone, one per instance and source address, mounted directly ahead of `ProbeMiddleware`: each readiness call queries the database. Always fails open, whatever `on_storage_failure` says; `/healthz` never counts. `false` removes it alone. *Added `0.1.0-beta8`.* |
| `waffle.security.rate_limit.probes.capacity` | int | `60` | `60` | One probe a second. Size it for every caller sharing one source address (the kubelet, a monitor on the same node). |
| `waffle.security.rate_limit.probes.instance` | string | not set | the host name | What separates one instance's bucket from another's. Set it only when instances share a host name: the `hostNetwork` pods of one node, or two pods of one name in different namespaces on one Redis. *Added `0.1.0-beta8`.* |
| `waffle.security.rate_limit.probes.period_seconds` | int | `60` | `60` | |

Every bucket needs `waffle.security.rate_limit.enabled: true`. A Redis outage applies `on_storage_failure` (the probe
bucket: always open) with a warning and increments `waffle_ratelimit_storage_errors_total{mode}`; each refusal is
logged and counted in `waffle_ratelimit_denials_total`.

## Outbound HTTP client — NET-02/03

Read by the skeleton's `App\Factory\HttpClientFactory`; a missing key takes the contract default. See
[How to: Make Outbound Calls Resilient](../how-to/make-outbound-calls-resilient.md).

| Key | Type | Template value | Default | Bounds |
| :--- | :--- | :--- | :--- | :--- |
| `waffle.http_client.resilience.connect_timeout_ms` | int | `1000` | `1000` | 1 to 30 000 (`TimeoutPolicy`) |
| `waffle.http_client.resilience.total_timeout_ms` | int | `10000` | `10000` | 1 to 120 000 |
| `waffle.http_client.resilience.max_attempts` | int | `3` | `3` | 1 to 10, the first attempt included (`RetryPolicy`) |
| `waffle.http_client.resilience.base_delay_ms` | int | `100` | `100` | 1 to 60 000; at most `max_delay_ms` |
| `waffle.http_client.resilience.max_delay_ms` | int | `2000` | `2000` | 1 to 60 000; at most `budget_ms`; a `Retry-After` may exceed it within the budget |
| `waffle.http_client.resilience.budget_ms` | int | `15000` | `15000` | 1 to 120 000; no wait starts past it |
| `waffle.http_client.resilience.retry_non_idempotent` | bool | `false` | `false` | `true` also retries `POST` / `PATCH` |
| `waffle.http_client.breaker.enabled` | bool | `true` | off | Anything but `true` builds no breaker. |
| `waffle.http_client.breaker.failure_rate_percent` | int | `50` | `50` | 1 to 100 (`CircuitBreakerPolicy`) |
| `waffle.http_client.breaker.minimum_calls` | int | `10` | `10` | ≥ 1 (no ceiling); keep it at most the number of PHP workers of all instances |
| `waffle.http_client.breaker.window_seconds` | int | `60` | `60` | 1 to 3 600; keep it at least `total_timeout_ms` |
| `waffle.http_client.breaker.cool_down_seconds` | int | `30` | `30` | 1 to 3 600 |
| `waffle.http_client.breaker.half_open_trials` | int | `1` | `1` | 1 to 10 |
| `waffle.http_client.breaker.redis_dsn` | string | `%env(REDIS_DSN)%` | `redis://127.0.0.1:6379` | The same rule as `waffle.security.rate_limit.redis_dsn`. *Added `0.1.0-beta7`.* |

The bounds come from `RetryPolicy`, `TimeoutPolicy` and `CircuitBreakerPolicy` in `waffle-commons/contracts` (`contracts/BC-POLICY.md` states what is stable). A value outside its range, or a base delay above the cap, or a cap above the budget, throws `\InvalidArgumentException` when the policy is built: the boot fails.

## Universal Authentication Bridge — RFC-021

| Key | Type | Template value | Default | Read by |
| :--- | :--- | :--- | :--- | :--- |
| `waffle.auth.secret` | string | `%env(WAFFLE_AUTH_SECRET)%` | the `WAFFLE_AUTH_SECRET` variable | `SecretFactory::auth()`. Follows the key-material rule; missing in production, the boot is refused. Shared with the other services of the bridge, so never derived from `waffle.secret`. It signs nothing itself: it is the root of one key per purpose, `hash_hkdf('sha256', secret, 32, label)` with the labels `waffle-commons/auth/assertion/v1`, `waffle-commons/auth/jwt-hs256/v1` and `waffle-commons/auth/oauth-transaction/v1` (`SecretFactory::authKeys()`). See [bridge interop](../how-to/authentication.md#7-make-a-bridge-peer-interoperate). |
| `waffle.auth.assertion_secret` | string | not set | the `WAFFLE_AUTH_ASSERTION_SECRET` variable, else derived | `SecretFactory::authKeys()`. Replaces the derived assertion key (`X-Wfl-Assert-User` and its client-IP hash) only. Follows the key-material rule. *Added `0.1.0-beta8`.* |
| `waffle.auth.jwt.secret` | string | not set | the `WAFFLE_AUTH_JWT_SECRET` variable, else derived | Replaces the derived HS256 JWT key only. *Added `0.1.0-beta8`.* |
| `waffle.auth.oauth.transaction_secret` | string | not set | the `WAFFLE_AUTH_OAUTH_SECRET` variable, else derived | Replaces the derived OAuth transaction-cookie key only. *Added `0.1.0-beta8`.* |
| `waffle.auth.legacy_raw_assertion_key` | bool | `false` | `false` | `AuthKeySeparation`. In production two equal bridge keys, or a per-purpose key equal to `WAFFLE_AUTH_SECRET`, refuse the boot (`SharedAuthKeyException`, naming the variables). `true` lets the assertion key alone equal the raw secret, for a bridge peer that does not derive its keys yet (set `WAFFLE_AUTH_ASSERTION_SECRET` to the value of `WAFFLE_AUTH_SECRET`); a warning is logged at every boot. *Added `0.1.0-beta8`.* |
| `waffle.auth.tenant` | string | `skeleton` | `null` | `AssertionCredentialsProvider` (`ten` claim of outbound assertions). |
| `waffle.auth.jwt.issuer` | string | `https://waffle-dev.local` | same | `JwtConfig` of the demo Bearer scheme. |
| `waffle.auth.jwt.audience` | string | `waffle-skeleton` | same | `JwtConfig`. |
| `waffle.auth.webauthn.enabled` | bool | `true` | `true` | `WebAuthnFactory::enabled()`. `false` wires no ceremony route (a `POST` to their paths then answers 405 behind the skeleton's `GET` catch-all, 404 without it), store, ceremony or authenticator, so production may run on any cache adapter. With passkeys on, production requires `waffle.cache.adapter: redis` (`NonAtomicWebAuthnStoreException` otherwise); `dev` and `test` fall back to the PSR-16 cache with a warning. *Added `0.1.0-beta8`.* |
| `waffle.auth.webauthn.registration` | string | not set | `open` in `dev` and `test`, `disabled` elsewhere | `RegistrationMode::of()`: who may register a passkey. `open`: anyone, under a random user handle, for one day. `authenticated`: a signed-in account, for itself. `disabled`: nobody, the two registration routes do not exist. Any other value refuses the boot. *Added `0.1.0-beta8`.* |
| `waffle.auth.webauthn.rp_id` | string | `localhost` | same | `WebAuthnLibAdapter`; a domain, never an origin. |
| `waffle.auth.webauthn.rp_name` | string | `Waffle Skeleton` | same | `WebAuthnLibAdapter`. |
| `waffle.auth.webauthn.allowed_origins` | list<string> | `[https://localhost]` | same | `WebAuthnLibAdapter`. |
| `waffle.auth.webauthn.user_verification` | string | `required` | `required` | `WebAuthnLibAdapter`: `required` or `preferred`; any other value refuses the boot. |
| `waffle.auth.webauthn.redis_prefix` | string | `waffle:webauthn:` | `waffle:webauthn:` | The Redis key prefix of the passkey stores (challenges, registrations, credentials), on the `waffle.cache.redis_dsn` connection. |
| `waffle.auth.assert_hosts` | list<string> | `[]` | `[]` | `AssertionCredentialsProvider`: hosts that receive the signed `X-Wfl-Assert-User` assertion. |

## Paths

| Key | Type | Template value | Default | Read by |
| :--- | :--- | :--- | :--- | :--- |
| `waffle.paths.controllers` | string | `src/Controller` | none | `AbstractKernel` (container discovery, under the application root: `waffle.paths.root`, else `APP_ROOT`), the `Router`, and `bin/waffle`. |
| `waffle.paths.services` | string | `src/Service` | none | `AbstractKernel` (container discovery, under the application root, as above). |
| `waffle.paths.event_listeners` | string | `src/EventListener` | none | `EventListenerDiscovery`, under `APP_ROOT` like the two keys above. *Fixed in `0.1.0-beta7`:* the template pointed at `app/EventListener`, which the skeleton does not have, and the path was not resolved under `APP_ROOT`. |
| `waffle.paths.root` | string | not set | the `APP_ROOT` constant | `AbstractKernel` itself: the application root. The preferred way to name it: the `APP_ROOT` constant stays a fallback throughout 1.x. With neither, the boot throws `InvalidConfigurationException`. *Added `0.1.0-beta8`.* |
| `waffle.paths.compiled_container` | string | not set | `var/cache/CompiledContainer.php` | `AbstractKernel` itself: where the deprecated compiled container is, absolute or relative to the root. Outside `dev` and `test` the loader refuses a file the worker could rewrite. *Added in `0.1.0-beta8` and removed in `1.0.0-RC1`*, with the compiled container ([aot.md](aot.md#deprecated-the-compiled-container-and-the-route-export)). |

## Cache — RFC-013

Read by `AppKernelFactory::buildCache()` → `Waffle\Commons\Cache\Factory\CacheFactory`.

| Key | Type | Template value | Default | Notes |
| :--- | :--- | :--- | :--- | :--- |
| `waffle.cache.adapter` | string | `redis` | `array` | `array` (emptied at the end of each request), `file` or `redis`. `redis` also registers the cache readiness probe. |
| `waffle.cache.directory` | string | `var/cache/psr16` | `var/cache/psr16` | `file` adapter, under `APP_ROOT`. |
| `waffle.cache.redis_dsn` | string | `%env(REDIS_DSN)%` | Predis default (`tcp://127.0.0.1:6379`) | `redis` adapter, through Predis. Connecting and each read give up after 1 s unless the DSN sets `?timeout=…&read_write_timeout=…` (*since `0.1.0-beta7`*, RFC-023 §3.2). With passkeys on, their stores open this address too, under the rule of `waffle.security.rate_limit.redis_dsn`. |
| `waffle.cache.default_ttl` | int | `3600` | none | Seconds. |
| `waffle.cache.prefix` | string | `waffle:cache:` | none | `redis` adapter. |

With `adapter: redis`, `RedisCache` throws `CacheBackendUnavailableException` when it cannot reach Redis,
rather than serving without it, and each caller decides how to degrade (RFC-013 §4). The router does not use
the cache (*since `0.1.0-beta8`*), so a worker that starts or recycles during a Redis outage keeps serving,
`/healthz` included, while `/readyz` reports the cache as down.

## Database — RFC-022

Read by the skeleton's `App\Factory\ConnectionPoolFactory`, and `migrations_path` by `MigrationRunner` too.
See [How to: Run Database Migrations](../how-to/database-migrations.md).

| Key | Type | Template value | Default |
| :--- | :--- | :--- | :--- |
| `waffle.database.driver` | string | `pgsql` | `pgsql` |
| `waffle.database.host` | string | `%env(DB_HOST)%` | `127.0.0.1` |
| `waffle.database.port` | string | `%env(DB_PORT)%` | `5432` |
| `waffle.database.database` | string | `%env(DB_NAME)%` | `''` |
| `waffle.database.username` | string | `%env(DB_USER)%` | `waffle` |
| `waffle.database.password` | string | `%env(DB_PASSWORD)%` | `''` |
| `waffle.database.charset` | string | `utf8` | `utf8` (ignored by `pgsql`) |
| `waffle.database.pool_size` | string | `%env(DB_POOL_SIZE)%` | `8`; an invalid value falls back to it |
| `waffle.database.ping_freshness_ms` | string | `%env(DB_PING_FRESHNESS_MS)%` | `500`; `0` probes every lease, a negative or invalid value falls back to `500` (*added in `0.1.0-beta7`*, CARRY-01) |
| `waffle.database.connect_timeout` | string | `%env(DB_CONNECT_TIMEOUT)%` | `2` seconds, passed as `PDO::ATTR_TIMEOUT` for `pgsql`, `mysql` and `mariadb` (SQLite opens no network connection); below `1` or invalid falls back to `2`. Keep it shorter than the readiness probe's `timeoutSeconds` (*added in `0.1.0-beta7`*, RFC-023 §3.2) |
| `waffle.database.statement_timeout_ms` | string | `%env(DB_STATEMENT_TIMEOUT_MS)%` | `5000`; `0` turns it off, a negative or invalid value falls back to `5000`. Set on every new connection: `statement_timeout` (PostgreSQL), `max_execution_time` (MySQL), `max_statement_time` (MariaDB) (*added in `0.1.0-beta8`*) |
| `waffle.database.keepalives_idle` | string | `%env(DB_KEEPALIVES_IDLE)%` | `5` seconds; PostgreSQL only, in the libpq DSN; below `1` or invalid falls back (*added in `0.1.0-beta8`*) |
| `waffle.database.keepalives_interval` | string | `%env(DB_KEEPALIVES_INTERVAL)%` | `2` seconds; as above |
| `waffle.database.keepalives_count` | string | `%env(DB_KEEPALIVES_COUNT)%` | `3` probes; as above. With the defaults, an idle connection whose server has gone is declared dead in about 11 s |
| `waffle.database.tcp_user_timeout_ms` | string | `%env(DB_TCP_USER_TIMEOUT_MS)%` | `5000`; PostgreSQL only: a query no longer acknowledged by the network fails within it; `0` turns it off (*added in `0.1.0-beta8`*) |
| `waffle.database.migrations_path` | string | `migrations` | `migrations` (`MigrationRunner::DEFAULT_PATH`) |

## Related

- [Config Reference](config.md) — the loader, the typed getters and the environment registry.
- [How to: Manage Configuration](../how-to/configuration.md) — adding a key and injecting it.
