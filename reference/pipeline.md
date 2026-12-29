# Pipeline Reference (`waffle-commons/pipeline`)

> **Release:** `0.1.0-beta8`
> **PSR Compliance:** PSR-15 (`Psr\Http\Server\MiddlewareInterface`, `RequestHandlerInterface`)

The PSR-15 middleware stack that runs every request through the kernel. The stack locks itself the moment it is converted to a handler, so middleware order cannot be tampered with mid-request.

## `MiddlewareStack`

```php
namespace Waffle\Commons\Pipeline;

final class MiddlewareStack implements MiddlewareStackInterface
{
    /** @var list<MiddlewareInterface> */
    public private(set) array $middlewares = [];   // PHP 8.5 asymmetric visibility

    public function add(MiddlewareInterface $middleware): static;       // fluent
    public function prepend(MiddlewareInterface $middleware): static;   // fluent
    /** @return list<MiddlewareInterface> */
    public function getMiddlewares(): array;
    public function createHandler(RequestHandlerInterface $fallbackHandler): RequestHandlerInterface;
}
```

`public private(set)` on `$middlewares` exposes the list for read-only inspection (tests, debug pages) while restricting mutation to the `add()` / `prepend()` methods.

### Locking semantics

`createHandler()` flips the internal `$locked = true` flag and returns a `Waffle\Commons\Pipeline\RequestHandler`. Any subsequent `add()` / `prepend()` raises:

```
RuntimeException("MiddlewareStack is locked and cannot be modified during request processing.")
```

This guarantees that middleware order cannot change while a request is in flight (important under FrankenPHP worker mode where the stack is shared across requests).

## Built-in middleware

### `Waffle\Commons\Pipeline\CoreRoutingMiddleware`

```php
final readonly class CoreRoutingMiddleware implements MiddlewareInterface
{
    public function __construct(
        private RouterInterface $router,
        private ?ResponseFactoryInterface $responseFactory = null,  // PSR-17; enables auto-OPTIONS
    );
}
```

Routes the request by calling `RouterInterface::matchRequest()` (which returns the immutable `MatchedRoute` DTO since Beta-1 — see [`reference/routing`](routing.md#matchedroute-dto)), then exposes the result on the request attributes:

- `_classname` — FQCN of the resolved controller class (`Constant::ATTR_CLASSNAME`).
- `_method` — method name to invoke (`Constant::ATTR_METHOD`).
- `_arguments` — `array<string, string>`, parameter name to declared type name, read from the method signature (`Constant::ATTR_ARGUMENTS`, added in 0.1.0-beta8).
- `_path` — original route path pattern (`Constant::ATTR_PATH`, added in 0.1.0-beta8).
- `_name` — the composed route name, `<class-level name or 'default'>_<method-level name or 'default'>` (`Constant::ATTR_NAME`, added in 0.1.0-beta8).
- `_params` — `array<string, string>`, placeholder name to path segment (`Constant::ATTR_PARAMS`, added in 0.1.0-beta7).

When no route matches, raises `Waffle\Commons\Contracts\Routing\Exception\RouteNotFoundException` (the concrete `final` class added in Beta-1, which implements `RouteNotFoundExceptionInterface` and is rendered as RFC 7807 `404` by `JsonErrorRenderer`). Beta-0 raised a generic `RuntimeException` here and produced a `500`; that mapping has been fixed.

**OPTIONS preflight.** When constructed with a PSR-17 `$responseFactory` (the default app wiring passes one), an `OPTIONS` request to a known path that declares no explicit `OPTIONS` handler is answered with `204 No Content` + the `Allow` header the router computed — intercepting the `MethodNotAllowedException` here so a routine preflight never reaches the logger. A real method mismatch (any non-OPTIONS verb), or OPTIONS when no factory is wired, re-throws the `405` for `ErrorHandlerMiddleware` to render. See [routing → HTTP Method Filtering](routing.md#http-method-filtering--route-overloading).

### `Waffle\Commons\Pipeline\Middleware\TrustedHostMiddleware`

```php
final readonly class TrustedHostMiddleware implements MiddlewareInterface
{
    /**
     * @param list<string> $trustedHosts Exact host strings; matched case-insensitively.
     * @param bool         $allowEmpty   True accepts a list that holds no host, which disables the check.
     *
     * @throws InvalidTrustedHostsException When no entry names a host and `$allowEmpty` is false.
     */
    public function __construct(array $trustedHosts, bool $allowEmpty = false);
}
```

Compares `$request->getUri()->getHost()` (PSR-7 returns it lowercased, without the port) against the configured
allowlist (lowercased at construction). An empty allowlist, or one holding only blank entries, would disable the
check, so it stops the boot with `Waffle\Commons\Pipeline\Exception\InvalidTrustedHostsException`. Pass
`allowEmpty: true`, in development and tests only, to run without the check (*since `0.1.0-beta8`; an empty list was
accepted before*).

A missing or untrusted Host raises `Waffle\Commons\Pipeline\Exception\UntrustedHostException`, which the error
handler renders as an RFC 7807 `400`:

```php
final class UntrustedHostException extends InvalidArgumentException implements WaffleExceptionInterface
{
    public const int STATUS = 400;

    private function __construct(
        string $message,
        public private(set) string $host,   // the rejected value, for a log context only
    );

    public static function missing(): self;            // message: "Missing Host header."
    public static function untrusted(string $host): self; // message: "Untrusted Host."
}
```

The status travels as the exception code (`STATUS`), which the renderer uses. The message is fixed: it names neither
the allowlist nor the client's Host; the rejected value is on the `host` property (asymmetric visibility: readable
everywhere, written only inside the class). It still extends `\InvalidArgumentException`, so an existing
`catch (\InvalidArgumentException)` keeps working.

### `Waffle\Commons\Pipeline\Middleware\SecureHeadersMiddleware`

```php
final readonly class SecureHeadersMiddleware implements MiddlewareInterface
{
    public const string DEFAULT_CONTENT_SECURITY_POLICY = "default-src 'self'; form-action 'self'; base-uri 'self'";

    public function __construct(
        private string $contentSecurityPolicy = self::DEFAULT_CONTENT_SECURITY_POLICY,
    );
}
```

Enforces a floor of security headers on every response, whoever set them first (a controller or a proxied upstream):

- `X-Content-Type-Options` is always `nosniff`; any other value is replaced.
- `X-Frame-Options` keeps a single `DENY` or `SAMEORIGIN` (case-insensitive, trimmed, written upper case); anything
  else (`ALLOWALL`, `ALLOW-FROM`, an empty value, several values) becomes `DENY`.
- `Content-Security-Policy`: a non-empty policy already on the response is kept as the application's own choice (such
  as the stricter one `ControllerResponseConverter` sets on bare-string responses, see [core.md](core.md)). Empty values
  are dropped; when none is left, the constructor's policy applies. The middleware does not judge whether a kept policy
  is stricter than its default.

The default policy names `form-action` and `base-uri` because neither falls back to `default-src`.

## Orchestrator probes (OPS-01/02)

*Added in `0.1.0-beta7` (OPS-01/02, RFC-023).* Guide:
[How to: Run on Kubernetes](../how-to/run-on-kubernetes.md).

### `Waffle\Commons\Pipeline\Middleware\ProbeMiddleware`

```php
final readonly class ProbeMiddleware implements MiddlewareInterface
{
    public const string LIVENESS_PATH = '/healthz';
    public const string READINESS_PATH = '/readyz';

    /** Bearer tokens presented on `/readyz` and refused. */
    public const string DENIALS_METRIC = 'waffle_probe_auth_denials_total';

    /** The fewest bytes of key material a bearer token must carry. */
    public const int MIN_TOKEN_BYTES = 32;

    /**
     * @param list<string> $allowedIps Exact `REMOTE_ADDR` values that get the per-probe report.
     * @param LoggerInterface|null $logger The SECURITY channel: told of each refused bearer token.
     * @param ClientIpResolverInterface|null $clientIp Names the client in that log behind trusted proxies.
     * @param MetricsRegistryInterface|null $metrics Counts them, as DENIALS_METRIC.
     *
     * @throws InvalidProbeTokenException A token the key-material rule refuses, the empty token included.
     */
    public function __construct(
        private ReadinessProbe $readiness,
        private ResponseFactoryInterface $responseFactory,
        private StreamFactoryInterface $streamFactory,
        #[\SensitiveParameter]
        private ?string $bearerToken = null,
        private array $allowedIps = [],
        private ?LoggerInterface $logger = null,
        private ?ClientIpResolverInterface $clientIp = null,
        private ?MetricsRegistryInterface $metrics = null,
    ) {}
}
```

- `/healthz` → `200 {"status":"ok"}`, always: liveness never checks a dependency.
- `/readyz` → runs the `ReadinessProbe`; `200 {"status":"ok"}` when ready, `503 {"status":"unavailable"}`
  otherwise. A request carrying the bearer token, or from an allow-listed `REMOTE_ADDR`, gets the detailed
  report instead: `status`, `draining`, `checks` (each with `status`, `critical`, `duration_ms`, `detail`)
  and `missing`.
- **Token strength.** The bearer token must pass utils' key-material rule (`KeyMaterial::isStrong()` with
  `MIN_TOKEN_BYTES`, see [utils.md](utils.md#keymaterial--the-rule-for-a-configured-secret)): at least 32 bytes of key
  material once a hex or base64 token is decoded, at least 10 distinct bytes, no repeated 8-byte sequence, no
  `changeme` placeholder. Any other token, the empty string included, is refused at construction with
  `Waffle\Commons\Pipeline\Exception\InvalidProbeTokenException` (an `\InvalidArgumentException` implementing
  `WaffleExceptionInterface`; its message states the rule and never repeats the token), so a weak token fails at
  boot: `openssl rand -hex 32` passes, 32 hex characters (16 bytes) do not. `null` (the default) disables token
  access and is still accepted.
- **The IP allow-list trusts the TCP peer alone.** A request carrying a proxy-forwarding header (`Forwarded`,
  `X-Forwarded-For`, `X-Real-IP`, `X-Forwarded-Host`, `X-Forwarded-Proto`) never gets the detailed report by its
  `REMOTE_ADDR`; it needs the token. A proxy that adds no forwarding header still makes every client look like the
  proxy: there, configure the token and leave `allowedIps` empty.
- **A refused token is reported.** Given a `logger` and a `metrics` registry, a `/readyz` request whose bearer token is
  refused is logged as a warning with the path, the client (`ip`) and the TCP peer (`peer`), never the header, and
  counted as `waffle_probe_auth_denials_total`. A probe that presents no token is not (*since `0.1.0-beta8`*).
- **The template apps check first.** They apply the same rule to `METRICS_TOKEN` before they build the middleware,
  to refuse a weak token in French in production and to ignore it with a warning outside production (see
  [Configuration Keys](configuration-keys.md#telemetry-access--metrics-and-the-readiness-report)).
- Responses are `application/json` with `Cache-Control: no-store`. Every other path passes through.
- Mount it before `TrustedHostMiddleware` (kubelet probes carry the pod IP as `Host`). The template apps mount a
  rate-limit bucket for `/readyz` directly ahead of it, one per instance and source address
  (`waffle.security.rate_limit.probes.*`): each readiness call queries the database, and RFC-023 forbids caching the
  answer. That bucket always fails open, so a Redis outage
  never makes the pod unready, and `/healthz` never counts against it. Their full order is
  `SecureHeaders → ErrorHandler → Metrics → RateLimit (probe) → Probe → Tracing → ErrorHandler → TrustedHost → Cors →
  AnonymousSession → RefusedCredentials (pre-auth) → Authentication → RateLimit → Routing → Csrf → Security →
  Transaction → Dispatcher`: the same error handler twice, so that the tracing middleware counts the status the
  client receives.

### `Waffle\Commons\Pipeline\Health\ReadinessProbe`

```php
final readonly class ReadinessProbe
{
    public const string DURATION_METRIC = 'waffle_health_check_duration_seconds';
    public const string UP_METRIC = 'waffle_health_check_up';

    /**
     * @param list<HealthCheckInterface> $checks      The registered probes; their names must be unique.
     * @param list<string>               $required    The names in `waffle.health.required`.
     * @param string|null                $drainMarker The file whose presence means "draining"
     *                                                (`waffle.health.drain_marker`); null disables it.
     *
     * @param float|null                 $deadlineSeconds The time budget of one evaluation, below the
     *                                                    orchestrator's probe `timeoutSeconds`; null: unbounded.
     *
     * @throws InvalidReadinessProbeException When two probes share a name, or the deadline is not a positive,
     *                                        finite number of seconds.
     */
    public function __construct(
        private array $checks = [],
        private array $required = [],
        private ?MetricsRegistryInterface $metrics = null,
        private ?string $drainMarker = null,
        private ?float $deadlineSeconds = null,
    );

    public function run(): ReadinessReport;
}
```

- `Waffle\Commons\Pipeline\Exception\InvalidReadinessProbeException` is an `\InvalidArgumentException`
  implementing `WaffleExceptionInterface` (*since `0.1.0-beta8`*).
- The report holds one `Health\CheckOutcome` per probe: `$name`, `$critical`, `$result` (the `HealthResult`), `$durationSeconds`, and `isUp(): bool`.
- While the drain marker exists, `run()` reports not ready (`draining: true`) without running any probe
  (OPS-02): the pod's `preStop` hook creates the file before SIGTERM.
- Otherwise every probe runs, timed here: `waffle_health_check_duration_seconds{check}` and
  `waffle_health_check_up{check}`. A probe that throws counts as down.
- A probe is critical when it says so (`isCritical()`) or when `$required` names it; a required name with no
  registered probe is reported in `missing` and makes the instance not ready. Nothing is cached between two
  calls.
- With a `$deadlineSeconds` budget, the probes still run one after the other: a probe that answers after the
  deadline counts as down, and once the budget is spent the probes left are reported down without being run. PHP
  cannot interrupt a blocking call, so each probe stays bounded by its own connection's timeout (a read or
  statement timeout, not only a connect timeout); the deadline keeps several slow probes from adding up. Set it
  below the orchestrator's `timeoutSeconds`.

The probes shipped by components are `Data\Health\ConnectionPoolHealthCheck` (`db.pool`, critical),
`Cache\Health\CacheHealthCheck` (`cache`, not critical) and `Queue\Health\StreamsHealthCheck` (`queue`,
critical). Each takes a `critical` argument: the template apps register them all as not critical, so that
`waffle.health.required` alone decides. The contract is in [contracts.md](contracts.md#health-checks-ops-01).

## Conventional ordering

```php
$stack = (new MiddlewareStack())
    ->add(new SecureHeadersMiddleware())                                // 1. outermost: error responses carry its headers too
    ->add(new ErrorHandlerMiddleware($renderer, $logger))               // 2. catches everything below it
    ->add(new TrustedHostMiddleware(                                    // 3. rejects an unknown Host
        $config->getArray('waffle.trusted_hosts', []) ?? [],
    ))
    ->add(new AnonymousSessionMiddleware())                             // 4. issues WAFFLE_SID cookie + _anon_sid attr
    ->add(new CoreRoutingMiddleware($router, $responseFactory))         // 5. resolves _classname / _method; auto-answers OPTIONS
    ->add(new CsrfMiddleware($csrfTokenManager))                        // 6. validates #[RequiresCsrfToken] using _anon_sid
    ->add(new SecurityMiddleware($secureContainer, $logger))            // 7. fail-closed ABAC analysis
                                                                        //    optional 3rd arg: a ClientIpResolverInterface that names the client
                                                                        //    behind trusted proxies in the denial log
;

$handler = $stack->createHandler($controllerDispatcher);
$response = $handler->handle($request);
```

`AnonymousSessionMiddleware` must run before `CsrfMiddleware` — the CSRF HMAC binds to the SID it publishes. `CoreRoutingMiddleware` must run before `CsrfMiddleware` and `SecurityMiddleware` — both read the `_classname`/`_method` attributes it sets. After `createHandler()`, the stack is locked. The terminal `$controllerDispatcher` is invoked only if no middleware short-circuits with its own response.

This is the minimal order. The template apps mount more around it, the metrics, probe-bucket and probe middleware
ahead of `TrustedHostMiddleware` among them: see [the probe ordering](#wafflecommonspipelinemiddlewareprobemiddleware).
They pass `allowEmpty: true` to `TrustedHostMiddleware` in `dev` and `test` only.
