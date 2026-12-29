# Security Reference (`waffle-commons/security`)

> **Release:** `0.1.0-beta8` &nbsp;|&nbsp; SEC-01 CSRF subject-binding + `WAFFLE_SID` rotation · SEC-04 fail-closed CORS · length-prefixed CSRF MAC input · IPv6 rate-limit prefixes

Hierarchical Attribute-Based Access Control (ABAC) for the Waffle Framework, plus a fully stateless CSRF protection layer (signed double-submit with per-browser binding) and a container decorator (`SecureContainer`) that hardens service retrieval. Enforcement is wired through PSR-15 middleware that sits after routing in the pipeline.

## Canonical middleware order

The order the template apps mount (this component's own middleware: `Cors`, `AnonymousSession`, `RateLimit`, `Csrf` and `Security`):

```
SecureHeaders → ErrorHandler → Metrics → RateLimit (probe) → Probe → Tracing → ErrorHandler → TrustedHost → Cors → AnonymousSession → RefusedCredentials (pre-auth) → Authentication → RateLimit → Routing → Csrf → Security → Transaction → Dispatcher
```

Since `0.1.0-beta7`, `RateLimitMiddleware` sits right after `Authentication` when it is mounted
([Rate limiting](#rate-limiting-net-01)). `CorsMiddleware` runs early (before routing) so a pre-flight is answered before the router's OPTIONS short-circuit. `AnonymousSessionMiddleware` issues a per-browser `WAFFLE_SID` cookie (32 random bytes, base64url, 30-day Max-Age, HttpOnly, SameSite=Lax, Secure on HTTPS) and **rotates** it on authentication (SEC-01 session fixation). The SID is the per-browser handle the CSRF HMAC binds to while anonymous; once authenticated the HMAC binds to the user's subject instead.

## Required configuration

```yaml
# config/app.yaml
waffle:
  # Root secret (32+ bytes). The skeleton derives the CSRF key from it when
  # security.csrf.secret is empty (HKDF-SHA256, SecretFactory::csrf()).
  secret: '%env(APP_SECRET)%'
  security:
    level: 5
    csrf:
      # Optional signing key (the key-material rule), resolved from env WAFFLE_CSRF_SECRET.
      # In prod, a weak value, or neither it nor a valid APP_SECRET, aborts boot.
      secret: '%env(WAFFLE_CSRF_SECRET)%'
```

`CsrfTokenManager` takes the key as given and checks it against utils' key-material rule,
`KeyMaterial::isStrong($secret, CsrfConstant::MIN_SECRET_BYTES)` (*since `0.1.0-beta8`*; see
[utils.md](utils.md#keymaterial--the-rule-for-a-configured-secret)): at least 32 bytes once a hex or base64 key is
decoded, at least 10 distinct bytes, no repeated 8-byte sequence, no `changeme`. A weaker key throws
`InvalidArgumentException` at construction, its message stating the rule, never the key. The rule applies to the key
the manager receives, an HKDF-derived one included (32 random-looking bytes always pass). Where the key comes
from is the application's choice. Since `0.1.0-beta7`, the skeleton and the workspace resolve it in
`SecretFactory::csrf()`: `WAFFLE_CSRF_SECRET` when it is set, otherwise
`hash_hkdf('sha256', APP_SECRET, 32, 'waffle-commons/csrf/v1')`, so every worker, and every replica that shares
`APP_SECRET`, signs with the same key.

## `Security` — exact signature

```php
namespace Waffle\Commons\Security;

use Waffle\Commons\Contracts\Config\ConfigInterface;
use Waffle\Commons\Security\Abstract\AbstractSecurity;

class Security extends AbstractSecurity
{
    public function __construct(ConfigInterface $cfg)
    {
        $this->level = $cfg->getInt(key: 'waffle.security.level', default: 1) ?? 1;
    }
}
```

`AbstractSecurity` implements `SecurityInterface::analyze($object, $expectations)`. The single public action is to walk the rule ladder up to `$this->level` and throw a `SecurityExceptionInterface` if any rule fails.

## The security ladder

Concrete rule classes live in `src/Rule/`, one per level. A level applies its own rule and all those below it (`Trait\SecurityTrait::isSecure(object $object, int $level = 10): void`). The first rule an object breaks throws a `SecurityException` with code `500`: the fault is in the application's wiring, not in the request.

| Level | Class | Refuses |
| :--- | :--- | :--- |
| 1 | `Level1Rule` | Nothing in practice: the object must be an instance of its own class. |
| 2 | `Level2Rule` | A public property without a type. |
| 3 | `Level3Rule` | A public method of the class itself that returns `void`; the constructor and the magic methods are exempt. |
| 4 | `Level4Rule` | A public method of the class itself without a return type, with the same exemptions. |
| 5 | `Level5Rule` | A private property of the class itself without a type. |
| 6 | `Level6Rule` | A property of the class itself that is not initialised. |
| 7 | `Level7Rule` | A public method of the class itself with a parameter typed `mixed` and no default value. |
| 8 | `Level8Rule` | A class whose name contains `Controller` and that is not `final`. |
| 9 | `Level9Rule` | A class of the framework (`Waffle\…`) whose name contains `Service` and that is not `readonly`. |
| 10 | `Level10Rule` | Any class that is not `final`. |

The kernel reads `waffle.security.level` from `app.yaml` and constructs `Security` with that level:

```yaml
# config/app.yaml
waffle:
  security:
    level: 5
```

## Middleware

### `Waffle\Commons\Security\Middleware\SecurityMiddleware`

```php
public function __construct(
    SecureContainer $secureContainer,
    ?LoggerInterface $logger = null,              // null → NullLogger
    ?ClientIpResolverInterface $clientIp = null,  // names the client in the log behind trusted proxies
);
```

The middleware keeps the logger in `private(set) readonly LoggerInterface $logger`, a `NullLogger` when none is given (readonly since `0.1.0-beta8`).

PSR-15 middleware that:

1. Reads `_classname` and `_method` from the request attributes (set by `CoreRoutingMiddleware`).
2. When the `SecureContainer` was given a `Waffle\Commons\Contracts\Security\SubjectResolverInterface` and the action carries a voter, `resolve(ServerRequestInterface $request): ?object` hydrates the domain subject under decision (e.g. the entity a route's `{id}` identifies) — **fail-closed**: a throwing resolver becomes a logged `403` denial, never a silent `null` fallback.
3. Calls `SecureContainer::analyze($controller, $method, $request)` — the fail-closed, context-aware `#[Voter]` (Layer-2) authorization path. Each voter is resolved from the PSR-11 container and asked `decide(SecurityContextInterface $ctx, ?object $subject = null): bool`; the resolved subject takes precedence over the request as `$subject`, so voters can express true object-level (IDOR) rules; with no voter **and** no `#[PublicAccess]`, the request is denied. (Object-integrity — the `Level1Rule`…`Level10Rule` ladder via `Security::analyze()` — is the separate Layer-1 check that runs at container resolution; see [The Two Authorization Layers](../explanation/security-two-layer-authorization.md).)
4. Lets the request pass on success; raises `SecurityExceptionInterface` on failure (rendered as `403` by the error handler).
5. Logs access denials via the injected PSR-3 logger: the target, the reason, the path, the client (`ip`) and the TCP
   peer (`peer`). With a `ClientIpResolverInterface`, `ip` is the client behind the trusted proxies, the address the
   rate limiter counts; without one, both are `REMOTE_ADDR` (*since `0.1.0-beta8`*).

### `Waffle\Commons\Security\Middleware\AnonymousSessionMiddleware`

PSR-15 middleware that ensures every request carries an anonymous-session identifier (`WAFFLE_SID` cookie). On first hit it mints a 32-byte random value, publishes it as the `_anon_sid` request attribute for downstream middleware, and emits a `Set-Cookie` header on the response. Subsequent requests reuse the existing cookie. **No `$_SESSION`, no server-side store** — the cookie carries the identifier. Required for `CsrfMiddleware` to bind tokens to a single browser.

```php
public function __construct(
    private ?SecurityContextInterface $securityContext = null,
    private bool $forceSecureCookie = false,
) {}
```

- **SID rotation (SEC-01 session fixation):** when the injected `SecurityContextInterface` reports the request authenticated **and** a pre-existing `WAFFLE_SID` was presented, the cookie is re-issued with a fresh value — a SID an attacker fixed before login can never ride the now-privileged session. (The middleware sits above `AuthenticationMiddleware`, so the context is populated as the response unwinds.)
- **`$forceSecureCookie`:** emit `Secure` unconditionally (for deployments behind a TLS-terminating proxy forwarding plain HTTP); otherwise `Secure` is set only on HTTPS.

### `Waffle\Commons\Security\Middleware\CsrfMiddleware`

```php
public function __construct(
    CsrfTokenManagerInterface $tokenManager,
    ?LoggerInterface $logger = null,
    ?ClientIpResolverInterface $clientIp = null,  // as for SecurityMiddleware
);
```

Stateless CSRF protection using **signed double-submit cookies with principal binding** (SEC-01). Tokens are self-validating signed payloads:

```
nonce (16 bytes) || expiresAt (8 bytes BE uint64) || HMAC-SHA256(nonce || expiresAt || len(id) || id || principal, secret)
```

`len(id)` is the id's byte length as a 4-byte big-endian `uint32` (`pack('N', strlen($id))`), so the boundary between the id and the binding principal is unambiguous (*since `0.1.0-beta8`*). A token issued by an earlier release no longer validates: clients fetch a new one, as after a secret rotation.

The logical `id` prevents cross-form replay; the **binding principal** prevents cross-session replay. `CsrfBindingResolver::resolve()` derives that principal from the request, highest precedence first:

1. `auth:<subject>` — the authenticated identity's subject (from the `_auth_identity` attribute set by `AuthenticationMiddleware`);
2. `anon:<sid>` — the per-browser anonymous SID (from `_anon_sid`).

Folding the **subject** into the HMAC means a token minted while anonymous (`anon:…`) is mathematically invalid the instant the session authenticates (`auth:…`) — defeating **session tossing**. `CsrfTokenManager::issue()` returns a `CsrfToken`, an immutable value with the id, the token to send, and when it was issued and expires (`CsrfTokenInterface` in [contracts.md](contracts.md)). A null binding (no SID published) fails closed. **No PHP sessions, no cache, no server-side storage.** Validation uses `hash_equals()` for constant-time comparison (SEC-03).

### `Waffle\Commons\Security\Middleware\CorsMiddleware`

Fail-closed Cross-Origin Resource Sharing (SEC-04). A cross-origin request is permitted **only** when its `Origin` exactly matches the configured allow-list; an empty allow-list rejects every cross-origin request. Same-origin and `Origin`-less (server-to-server, curl) requests pass through untouched. Wire it before routing (see the middleware order above), constructed with a `CorsPolicy` and a PSR-17 `ResponseFactoryInterface`:

```php
use Waffle\Commons\Security\Cors\CorsPolicy;
use Waffle\Commons\Security\Middleware\CorsMiddleware;

new CorsMiddleware(
    new CorsPolicy(
        allowedOrigins: ['https://app.example.com'], // exact scheme://host[:port]; '*' only without credentials
        allowedMethods: ['GET', 'POST', 'PUT', 'PATCH', 'DELETE', 'OPTIONS'],
        allowedHeaders: ['Content-Type', 'Authorization', 'X-CSRF-Token'],
        allowCredentials: false,
        maxAge: 600,
    ),
    $responseFactory,
);
```

- **Pre-flight** (`OPTIONS` + `Access-Control-Request-Method`) → `204` with the negotiated `Access-Control-*` headers when allowed, `403` when not — the handler never runs.
- **Disallowed cross-origin actual request** → `403` *before* the handler runs (a forged cross-site write never executes).
- **Allowed response** → decorated with `Access-Control-Allow-Origin` (the exact origin, never a blanket `*` for credentialed policies) + `Vary: Origin`.
- `CorsPolicy` throws if a wildcard `*` origin is combined with `allowCredentials` (Fetch-standard rule).

## Rate limiting (NET-01)

*Added in `0.1.0-beta7` (NET-01, RFC-017 §3.1).* A token bucket per key, in shared storage, enforced at the
edge. Mount the middleware **after** `AuthenticationMiddleware` (so it counts per subject) and after the
probes and `/waffle-metrics` (so they are never throttled): `… → Authentication → RateLimit → Routing → …`.
Guide: [How to: Rate-Limit Requests](../how-to/rate-limit-requests.md).

### `Waffle\Commons\Security\Middleware\RateLimitMiddleware`

```php
final readonly class RateLimitMiddleware implements MiddlewareInterface
{
    public function __construct(
        private RateLimiterInterface $limiter,
        private ClientIpResolverInterface $clientIp,
        private SecurityContextInterface $securityContext,
        private ResponseFactoryInterface $responseFactory,
        private int $ipv6PrefixLength = self::DEFAULT_IPV6_PREFIX_LENGTH,
        private LoggerInterface $logger = new NullLogger(),
        private ?MetricsRegistryInterface $metrics = null,
    ) {} // throws \InvalidArgumentException when $ipv6PrefixLength is outside 1..128

    public const int DEFAULT_IPV6_PREFIX_LENGTH = 64;
    public const string DENIALS_METRIC = 'waffle_ratelimit_denials_total';
    public const string DENIAL_MODE_LIMIT = 'limit';                  // the bucket was empty: 429
    public const string DENIAL_MODE_STORAGE_CLOSED = 'storage_closed'; // storage down under `closed`: 503

    /** @throws \InvalidArgumentException From the PSR-17 factory on an invalid status code. */
    #[\Override]
    public function process(ServerRequestInterface $request, RequestHandlerInterface $handler): ResponseInterface;
}
```

- **Key:** `sub:<subject>` when the `SecurityContext` holds an identity, otherwise the client IP from the
  `ClientIpResolverInterface`: `ip:<address>` for an IPv4 client (an IPv4-mapped IPv6 address counts as its
  IPv4 address), `ip:<network>/<prefix>` for an IPv6 client, keyed by its network prefix (`/64` by default,
  `$ipv6PrefixLength`, e.g. `ip:2001:db8:1:2::/64`) because one holder controls every address in it;
  `anonymous` when the request carries no address (*since `0.1.0-beta8`*).
- **Refusals are recorded** when a `logger` (the SECURITY channel) and a `metrics` registry are passed: each
  `429`/`503` is logged as a warning with the key class (`sub`, `ip` or `anonymous`, never the subject), the
  client IP, the TCP peer and the path with only the query's parameter names, and counted as
  `waffle_ratelimit_denials_total{mode}` (`limit` or `storage_closed`; labelled by mode only).
- **Allowed:** the handler runs, and an enforced decision adds `RateLimit-Limit`, `RateLimit-Remaining` and
  `RateLimit-Reset`.
- **Empty bucket:** `429`, `Content-Type: application/problem+json`, `Retry-After` — the handler never runs.
- **Storage outage under `StorageFailureMode::Closed`:** `503`, the same type. Under `Open` the handler runs and no
  `RateLimit-*` header is sent (the counts are unknown).
- **Both bodies are complete problem documents**, member for member what the error renderer writes (*since
  `0.1.0-beta8`*): `{"type":"about:blank","title":"Too Many Requests","status":429,"detail":"Too Many
  Requests","instance":"/the/path"}`.

### `Waffle\Commons\Security\RateLimit\RateLimiter`

```php
final readonly class RateLimiter implements RateLimiterInterface
{
    public const string STORAGE_ERRORS_METRIC = 'waffle_ratelimit_storage_errors_total';

    public function __construct(
        private LimiterStateStorageInterface $storage,
        private TokenBucket $bucket,
        private StorageFailureMode $onStorageFailure = StorageFailureMode::Open,
        private LoggerInterface $logger = new NullLogger(),
        private ?MetricsRegistryInterface $metrics = null,
    ) {}

    /** @throws InvalidArgumentException When the key is empty or the cost does not fit the bucket. */
    #[\Override]
    public function consume(string $key, int $cost = 1): RateLimitDecision;
}
```

One bucket, one storage, one failure mode; its state lives in the storage, never in worker memory. A
`StateStorageExceptionInterface` from the storage never escapes: the limiter logs a warning, increments
`waffle_ratelimit_storage_errors_total{mode}` (labelled by mode only — a key would be unbounded cardinality),
and returns the failure mode's decision — allowed with `enforced: false` under `Open`, denied with `enforced: false` and
`retryAfterSeconds: 1` under `Closed`.

### `Waffle\Commons\Security\RateLimit\StorageFailureMode`

```php
enum StorageFailureMode: string
{
    case Open = 'open';
    case Closed = 'closed';
}
```

`Open` protects capacity without letting a Redis outage take the API down; `Closed` is for limiters that are
a brute-force defence (authentication endpoints). The shared storage is
`Waffle\Commons\Data\RateLimit\RedisLimiterStateStorage` ([data.md](data.md#shared-state-for-limiters-and-breakers-net-0103));
the contracts are in [contracts.md](contracts.md#rate-limiting-net-01).

## `SecureContainer`

`Waffle\Commons\Security\Container\SecureContainer` wraps any `Waffle\Commons\Contracts\Container\ContainerInterface` and runs the security check before `get($id)` returns the service — preventing low-privilege code paths from pulling sensitive services out of the container. A service the check rejects is not returned: `get()` throws `Exception\RefusedServiceException` (*since `0.1.0-beta8`*), a container failure that is also a `SecurityExceptionInterface`, with the message and the code of the rule that failed and that failure as its previous exception.

## Attributes

All security attributes live in `Waffle\Commons\Contracts\Security\*` (the contracts package — implementations don't redeclare them):

### `Waffle\Commons\Contracts\Security\Attribute\PublicAccess`

Marks a controller **method** as intentionally publicly accessible (`Attribute::TARGET_METHOD` — method-only, SEC-05: a class-level placement is inert). It is the explicit opt-out from the fail-closed ABAC default: an action with no `#[Voter]` and no method-level `#[PublicAccess]` is denied `403`. Full specification: [`#[PublicAccess]` reference](attributes-public-access.md).

### `Waffle\Commons\Contracts\Security\Attribute\Voter`

Declares a required voter on a controller class or method; `$name` is the FQCN of a class implementing `VoterInterface`.

```php
#[Attribute(Attribute::TARGET_CLASS | Attribute::TARGET_METHOD | Attribute::IS_REPEATABLE)]
final readonly class Voter
{
    public function __construct(public string $name) {}
}
```

`$name` is the FQCN of the voter class. Multiple `#[Voter]` attributes can be stacked on a single method (`IS_REPEATABLE`).

### `Waffle\Commons\Contracts\Security\Csrf\Attribute\RequiresCsrfToken`

Marks a controller method as requiring CSRF token validation. The `CsrfMiddleware` reads this attribute to decide whether to validate the request's token.

## Security exceptions

- `SecurityExceptionInterface` (in contracts) — root interface. The error handler maps this to HTTP `403`.
- `Csrf\Exception\CsrfException` — the base of the two CSRF refusals, `MissingCsrfTokenException` (no token was sent) and `InvalidCsrfTokenException` (malformed, expired, or issued for another id or binding). All three are `403`.
- `Exception\RefusedServiceException` — see [`SecureContainer`](#securecontainer).

## PHP 8.5 features used

- **Typed integer security levels** declared as typed constants (`Constant::SECURITY_LEVEL1 = 1` … `SECURITY_LEVEL10 = 10`).
- **`final readonly`** value-object attributes (`#[Voter]`, `#[RequiresCsrfToken]`).
- **Constructor property promotion** with explicit access on every rule class.
- **`#[Override]`** on every `analyze()` override.
