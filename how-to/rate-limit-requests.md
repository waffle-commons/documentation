# How to Rate-Limit Requests

> **Release:** `0.1.0-beta8` &nbsp;|&nbsp; *Token-bucket rate limiting at the edge (NET-01, RFC-017 §3.1)*

This guide turns on the token-bucket limiter, picks what a bucket is counted against, and decides what
happens when its storage is down. The skeleton ships it wired and enabled; the steps below show what that
wiring does, so you can tune it or reproduce it in your own kernel factory.

## 1. Give it a shared Redis

The limiter keeps its buckets in Redis, never in worker memory: a FrankenPHP pod runs many workers, and a
per-worker bucket would admit *capacity × workers* requests. Each check is one Lua script on the Redis
server, so concurrent workers never admit more than the bucket holds.

The skeleton's `docker-compose.yml` runs a `waffle-redis` service and `.env.example` points `REDIS_DSN` at
it. In production, give `REDIS_DSN` your own Redis:

```dotenv
REDIS_DSN=redis://:a-password@redis.internal:6379
```

The limiter always uses database 0, and an address that names another one (`redis://…:6379/2`) stops the boot. When
several applications share one Redis, tell them apart by `waffle.security.rate_limit.redis_prefix`.

The limiter talks to Redis through the phpredis pool of `waffle-commons/data`, so the image needs the
`redis` extension (the skeleton's `docker/Dockerfile` installs it, and its `composer.json` requires
`ext-redis`).

## 2. Configure the bucket

```yaml
# config/app.yaml
waffle:
  security:
    rate_limit:
      enabled: true
      capacity: 120                  # requests per period, bursts included
      period_seconds: 60             # 1 to 86400
      on_storage_failure: 'open'     # open | closed
      trusted_proxies: []            # proxy addresses or CIDR ranges
      redis_dsn: '%env(REDIS_DSN)%'
```

`capacity: 120` with `period_seconds: 60` is a `TokenBucket(120, 60)`: a client may send 120 requests at
once, then one more every half second as the bucket refills. Every key is listed in
[Reference: Configuration Keys](../reference/configuration-keys.md).

## 3. Mount it after authentication

The middleware counts against the **authenticated subject** when there is one, otherwise against the
**client IP**. Mount it after `AuthenticationMiddleware`, so the subject is known, and after the probes
and `/waffle-metrics`, so orchestrator and Prometheus traffic is never throttled. The skeleton's
`App\Factory\RateLimitFactory` does both:

```php
// src/Factory/AppKernelFactory.php — after AuthenticationMiddleware
$rateLimit = RateLimitFactory::middleware($config, $securityContext, $responseFactory, $secureLogger, $metricsRegistry);
if ($rateLimit !== null) {
    $stack->add(middleware: $rateLimit);
}
```

Its core builds the limiter from the configuration:

```php
$limiter = new RateLimiter(
    new RedisLimiterStateStorage(RedisPoolFactory::create($dsn)),
    new TokenBucket($capacity, $periodSeconds),
    StorageFailureMode::tryFrom($onStorageFailure) ?? StorageFailureMode::Open,
    $logger,
    $metrics,   // counts storage outages
);

return new RateLimitMiddleware(
    $limiter,
    new TrustedProxyClientIpResolver($trustedProxies),
    $securityContext,
    $responseFactory,
);
```

`RateLimitMiddleware` takes three more optional arguments, last (*since `0.1.0-beta8`*). Pass them to see
and tune what the limiter refuses:

```php
return new RateLimitMiddleware(
    $limiter,
    new TrustedProxyClientIpResolver($trustedProxies),
    $securityContext,
    $responseFactory,
    ipv6PrefixLength: 64,       // 1 to 128; RateLimitMiddleware::DEFAULT_IPV6_PREFIX_LENGTH
    logger: $secureLogger,      // each 429/503 is logged on this (SECURITY) channel
    metrics: $metricsRegistry,  // counted as waffle_ratelimit_denials_total{mode}
);
```

Without a logger and a registry, a refusal leaves no trace beyond the response itself.

The bucket keys are `sub:<subject>` for an authenticated request, otherwise the client IP: `ip:<address>`
for an IPv4 client, and `ip:<network>/<prefix>` for an IPv6 client (for example `ip:2001:db8:1:2::/64`),
since one holder usually controls a whole `/64`. Lower `ipv6PrefixLength` (say `56` or `48`) when your
clients' providers hand out larger blocks. A request that carries no address at all is keyed `anonymous`.
In Redis the keys live under `waffle:ratelimit:`.

## 4. Count refused credentials before authentication

A refused credential throws before the limiter of step 3 runs, so guesses need their own bucket, in front of the
bridge. The template apps mount `App\Middleware\RefusedCredentialsMiddleware` there, built by
`RateLimitFactory::preAuthentication()` from the bridge's own authenticators:

- a request without a credential, or with an accepted one, costs nothing, so many users behind one address do not
  throttle each other;
- a refused credential costs one token of the client's bucket;
- the refusal that empties the bucket stops the address for one period: any credential it presents gets a `429`
  with `Retry-After`, before it is checked. Requests without a credential still pass.

```yaml
# config/app.yaml
waffle:
  security:
    rate_limit:
      pre_auth:
        enabled: true
        capacity: 10          # refused credentials per period
        period_seconds: 60
```

Know its limits before you tune it:

- While an address is stopped, valid credentials behind it wait too: nothing tells them from a guess before they are
  checked. Raise `capacity` when many clients share one address.
- An expired token counts as a refusal. Clients that renew their token only after a `401` need a higher `capacity`
  than clients that renew it ahead of time.
- The requests the workers are already checking when the bucket empties run to their end, so a burst can exceed
  `capacity` by the number of busy workers.

## 5. Behind a proxy or an ingress, list the proxies

Behind a load balancer `REMOTE_ADDR` is the proxy's address, and every client would share its bucket.
List the proxies:

```yaml
      trusted_proxies: ['10.0.0.0/8', 'fd00::/8']
```

`TrustedProxyClientIpResolver` then reads `X-Forwarded-For` **only** when `REMOTE_ADDR` is one of them,
and walks it from the right: each hop a trusted proxy appended is skipped, and the first address that is
not a trusted proxy is the client. A client can prepend whatever it likes to the header; it cannot make
your proxy append a false hop. Never trust `X-Forwarded-For` without this list: the client would choose
its own bucket.

Give the same resolver to `AuthenticationMiddleware`, `CsrfMiddleware`, `SecurityMiddleware`, `ProbeMiddleware` and
`MetricsMiddleware` (their `clientIp` argument): each denial they log then names the client as `ip` and the proxy as
`peer`. The template apps pass `RateLimitFactory::clientIp($config)` to all five.

## 6. Decide what a Redis outage does

`on_storage_failure` is the limiter's answer when Redis is unreachable:

- **`open`** (default): the request goes through, a warning is logged on the `SECURITY` channel, and no
  `RateLimit-*` header is sent — the counts are unknown. The limiter protects capacity, and a Redis outage
  must not take the whole API down.
- **`closed`**: the request is refused with `503`. Use it where the limiter is the brute-force defence.

Either way the outage increments `waffle_ratelimit_storage_errors_total{mode}` on `/waffle-metrics`, so an alert
can catch a limiter that has silently stopped limiting. Authentication and authorization stay fail-closed
whatever this setting says.

## 7. Protect a login endpoint with its own limiter

A global per-IP bucket does little against credential stuffing spread over many addresses. Give the
login route a stricter limiter, keyed by the account under attack and closed on outage:

```php
$loginLimiter = new RateLimiter(
    new RedisLimiterStateStorage(RedisPoolFactory::create($dsn)),
    new TokenBucket(5, 300),            // 5 attempts per account every 5 minutes
    StorageFailureMode::Closed,
    $logger,
);

$decision = $loginLimiter->consume('login:' . $username);
if (!$decision->allowed) {
    // 429 when the bucket is empty; 503 when the storage was unreachable ($decision->enforced === false)
}
```

## 8. Check it

```bash
curl -sk -D - -o /dev/null https://localhost/ | grep -i -e '^ratelimit' -e '^retry-after'
# RateLimit-Limit: 120
# RateLimit-Remaining: 119
# RateLimit-Reset: <seconds until the bucket is full again>
```

Every enforced response carries `RateLimit-Limit`, `RateLimit-Remaining` and `RateLimit-Reset`. An empty
bucket answers `429` with `Retry-After` and an RFC 7807 body:

```json
{"type":"about:blank","title":"Too Many Requests","status":429,"detail":"Too Many Requests","instance":"/"}
```

On the skeleton's own dev stack, the 122nd request of a minute got that `429` with `Retry-After: 1` (the
bucket refills while the requests arrive), and `/healthz` still answered `200`.

## Related

- [Reference: Security — rate limiting](../reference/security.md#rate-limiting-net-01)
- [Reference: HTTP — client IP behind trusted proxies](../reference/http.md#client-ip-behind-trusted-proxies-net-01)
- [Reference: Data — shared state for limiters and breakers](../reference/data.md#shared-state-for-limiters-and-breakers-net-0103)
- [How to: Make Outbound Calls Resilient](make-outbound-calls-resilient.md) — the breaker shares this storage family.
