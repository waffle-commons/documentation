# Contracts Reference (`waffle-commons/contracts`)

> **Release:** `0.1.0-beta8`

`waffle-commons/contracts` is the root package of the Waffle ecosystem. Every other component depends only on the contracts package plus its own declared PSR dependencies. The package contains interfaces, marker attributes, enums, exception interfaces, and ecosystem-wide typed constants — **no business logic**.

What is stable and what is `@internal` is stated in `contracts/BC-POLICY.md`. Symbols marked `@internal` fall outside the BC promise.

## Beta-1 changelog (one breaking change, multiple additions)

- **BREAKING** — `Waffle\Commons\Contracts\Security\Csrf\CsrfTokenManagerInterface::issue()`, `validate()`, and `refresh()` now take a binding argument (named `$sessionId` in beta1, renamed `$binding` in `0.1.0-beta8`), folded into the HMAC payload so tokens bind to a single principal. The binding is `auth:<subject>` for an authenticated request, else `anon:<session id>`. See [security.md](security.md) and the [CSRF explanation](../explanation/security-csrf-double-submit.md).
- **NEW** — `Waffle\Commons\Contracts\Security\Attribute\PublicAccess`, the explicit opt-out for the new fail-closed ABAC default. See [attributes-public-access.md](attributes-public-access.md).
- **NEW** — `Waffle\Commons\Contracts\Routing\Exception\RouteNotFoundException` (concrete, `final`, implements the existing `RouteNotFoundExceptionInterface`). Thrown by `CoreRoutingMiddleware` so missing routes render as `404`, not `500`.
- **NEW** — CSRF binding constants on `Waffle\Commons\Contracts\Security\Csrf\Constant`: `SESSION_COOKIE_NAME = 'WAFFLE_SID'`, `SESSION_ID_BYTES = 32`, `SESSION_REQUEST_ATTRIBUTE = '_anon_sid'`, `SESSION_COOKIE_MAX_AGE = 2_592_000`, plus `MIN_SECRET_BYTES = 32` and `SECRET_ENV_KEY = 'WAFFLE_CSRF_SECRET'`.
- **NEW** — `Waffle\Commons\Contracts\Exception\WaffleExceptionInterface` base framework exception interface.
- **NEW** — `Waffle\Commons\Contracts\Routing\Exception\MethodNotAllowedExceptionInterface` and `MethodNotAllowedException` supporting HTTP 405 Method Not Allowed exceptions.
- **NEW** — `Waffle\Commons\Contracts\Routing\Attribute\Route` attribute migrated from the routing component to `contracts` with multi-method array support (`public array $methods = ['GET']`).
- **NEW** — HTTP method routing constants on `Waffle\Commons\Contracts\Routing\Constant`: `METHOD_GET = 'GET'`, `METHOD_POST = 'POST'`, etc.

## Core

### `Waffle\Commons\Contracts\Core\KernelInterface`

```php
namespace Waffle\Commons\Contracts\Core;

interface KernelInterface
{
    public ContainerInterface $container { get; }

    public function boot(): static;
    public function configure(): void;
    public function handle(ServerRequestInterface $request): ResponseInterface;
    public function reset(): void;
}
```

`reset()` is called between FrankenPHP worker requests to clear request-scoped state without re-booting. The lifecycle is `boot()` -> `configure()` -> `handle()` per request, then `reset()` after each; a throwing `reset()` ends the worker.

*`$container` added in `0.1.0-beta7` (CARRY-04).* It is an interface property (PHP 8.4+): `{ get; }` requires every kernel to expose a publicly readable `$container`, and `waffle`'s `AbstractKernel` satisfies it with its promoted `public protected(set) ContainerInterface $container`. A test bridge such as `waffle-commons/testing` reads it to swap in test doubles between `boot()` and `configure()`, before the container locks. Application code keeps receiving its dependencies through constructors.

### `Waffle\Commons\Contracts\Core\TerminableInterface`

*Added in Beta-3.* A kernel capable of running work **after** the response has been emitted:

```php
public function terminate(ServerRequestInterface $request, ResponseInterface $response): void;
```

The Runtime invokes `terminate()` exactly once per request — after `emit()`, before `reset()` — so heavy post-response tasks (async dispatch, buffer flushing) never delay delivery. Support is optional: the Runtime guards the call with `instanceof`, so a kernel that does not implement the interface simply skips the post-response phase. `terminate()` must not throw; the runtime catches a throw and keeps serving. Implemented by `waffle`'s `AbstractKernel`.

## Configuration

### `Waffle\Commons\Contracts\Config\ConfigInterface`

```php
namespace Waffle\Commons\Contracts\Config;

interface ConfigInterface
{
    public function getInt(string $key, ?int $default = null): ?int;
    public function getString(string $key, ?string $default = null): ?string;
    public function getArray(string $key, ?array $default = null): ?array;
    public function getBool(string $key, ?bool $default = null): ?bool;
}
```

Keys are dot-paths (e.g. `waffle.trusted_hosts`). The configuration is read-only, loaded at boot, never request-scoped. A missing path or a `null` value returns the default (`null` when none is given). A value of another type throws `Waffle\Commons\Contracts\Config\Exception\InvalidConfigurationExceptionInterface` (declared on all four getters since `0.1.0-beta8`). Floats have no getter in v1. `getArray()` types its default and its result as the YAML value set `array<array-key, string|int|float|bool|array|null>|null`.

## Container

### `Waffle\Commons\Contracts\Container\ContainerInterface`

```php
namespace Waffle\Commons\Contracts\Container;

use Psr\Container\ContainerInterface as PsrContainerInterface;
use Waffle\Commons\Contracts\Service\ResettableInterface;

interface ContainerInterface extends PsrContainerInterface, ResettableInterface
{
    #[\Override]
    public function get(string $id): object;

    #[\Override]
    public function has(string $id): bool;

    /** @param object|class-string $concrete The factory, the shared instance, or the class to autowire. */
    public function set(string $id, object|string $concrete): void;

    #[\Override]
    public function reset(): void;
}
```

- `get()` returns `object` since `0.1.0-beta8`: PSR-11 types an entry as any value, but a Waffle container holds services, so every entry is an object and callers narrow it with `instanceof`. A factory result that is not an object throws a `ContainerExceptionInterface`. It throws `NotFoundExceptionInterface` when no entry is registered and the id names no autowirable class, and `ContainerExceptionInterface` when the entry cannot be built. An implementation declares `get(string $id): object`.
- `has()` is true when an entry is registered under the id, or the id names a class the container can autowire. True does not promise that `get()` succeeds.
- `set()` takes `object|string` since `0.1.0-beta8`: a `Closure` is a factory (called once with the container, then memoised), any other object is the shared instance, a string is a class name to autowire. The `callable` arm is gone. It throws a `ContainerExceptionInterface` when registration is closed (the container is locked) or the id is a protected core service. An implementation may accept a wider type.
- `reset()` resets every built service that implements `ResettableInterface`, each in isolation: a throwing `reset()` never skips the services after it, and the first failure is rethrown once every service was reset. Registrations and the lock are left as they are. The kernel calls it after every request.

The interface is closed for growth in v1: a new container capability arrives as a separate interface checked with `instanceof`, as locking does.

### `Waffle\Commons\Contracts\Container\LockableContainerInterface`

*Added in `0.1.0-beta8`.*

```php
interface LockableContainerInterface extends ContainerInterface
{
    /** @throws ContainerExceptionInterface */
    public function lock(): void;
}
```

`lock()` runs once, at the end of the kernel's `configure()`. Afterwards `set()` throws a `ContainerExceptionInterface` while `get()`, `has()` and `reset()` keep working; `reset()` never unlocks. `lock()` is idempotent, and throws when the container cannot close its registrations (a decorator whose inner container cannot lock, or a check run at lock time failed). The kernel refuses a container that does not implement this interface.

### `Waffle\Commons\Contracts\Container\CompilableContainerInterface`

*Added in `0.1.0-beta8`; `@internal`, outside the BC promise (`contracts/BC-POLICY.md`). **Deprecated since `0.1.0-beta8`, removed in `1.0.0-RC1`**, with the compiled container it serves ([aot.md](aot.md#deprecated-the-compiled-container-and-the-route-export)).*

```php
interface CompilableContainerInterface extends ContainerInterface
{
    /** @return array<string, string> */
    public function classDefinitions(): array;
}
```

The build-time seam the AOT compiler reads instead of reflecting a container's private definitions. It returns the registered ids whose definition is a class name, mapped to that class name; `Closure` factories and pre-built instances are left out. Reading has no side effect, before or after the container locks.

### `Waffle\Commons\Contracts\Container\CompiledContainerInterface`

*Added in Beta-5 (RFC-019 / AOT); `@internal` since `0.1.0-beta8`. **Deprecated since `0.1.0-beta8`, removed in `1.0.0-RC1`.*** Marker contract — `extends ContainerInterface` with no extra methods — identifying an ahead-of-time compiled container so the boot path can distinguish it from the reflection-based one. See [aot.md](aot.md).

### Container exceptions

`Waffle\Commons\Contracts\Container\Exception\ContainerExceptionInterface` is the domain root (it extends `WaffleExceptionInterface`). `NotFoundExceptionInterface` extends both `ContainerExceptionInterface` and PSR-11's not-found marker, so one catch on `ContainerExceptionInterface` takes every container failure. Catch the contract interface, never a component's concrete class.

## Routing

### `Waffle\Commons\Contracts\Routing\RouterInterface`

```php
namespace Waffle\Commons\Contracts\Routing;

interface RouterInterface
{
    public function boot(ContainerInterface $container): static;

    public function matchRequest(ServerRequestInterface $request): ?MatchedRoute;

    /** @return list<MatchedRoute> */
    public function getRoutes(): array;
}

final readonly class MatchedRoute
{
    public function __construct(
        public string $className,
        public string $method,
        public array  $arguments,
        public string $path,
        public string $name,
        public array  $params   = [],
        public int    $priority = 0,
        public array  $methods  = [],
    ) {}

    public function withParams(array $params): self;
}
```

`MatchedRoute` replaces the previous nested-array return shape — consumers now access typed properties (`$match->className`, `$match->params['id']`) instead of array keys. The interface still uses `?MatchedRoute` (null on miss) so `CoreRoutingMiddleware` can throw the typed `RouteNotFoundException`. Beta-1 Phase 3 adds `priority` — see [`reference/routing` → Priority & catch-all routes](routing.md#priority--catch-all-routes).

## Pipeline (PSR-15)

### `Waffle\Commons\Contracts\Pipeline\MiddlewareStackInterface`

The middleware-stack contract the kernel consumes. Implementations expose `add()` / `prepend()` builders, `getMiddlewares(): list<MiddlewareInterface>` (in execution order) and a `createHandler(RequestHandlerInterface $fallbackHandler)` factory that returns the terminal PSR-15 `RequestHandlerInterface`. The stack is assembled at boot and may refuse later changes with a `\RuntimeException`.

## Cache (PSR-6 + PSR-16)

### `Waffle\Commons\Contracts\Cache\CacheInterface`

Extends `Psr\SimpleCache\CacheInterface` (PSR-16) so any PSR-16 method (`get`, `set`, `delete`, `has`, etc.) works against a Waffle cache adapter.

### `Waffle\Commons\Contracts\Cache\CacheItemPoolInterface`

Extends `Psr\Cache\CacheItemPoolInterface` (PSR-6) for clients that need the item-object API.

### `Waffle\Commons\Contracts\Cache\StampedeProtectionInterface`

An optional capability, not a marker: a cache adapter that protects against cache stampedes implements it in addition to `CacheInterface`. The reference algorithm is XFetch (Vattani et al., 2015): when an entry is close to expiry, a worker may recompute it early, with a probability that grows as expiry nears, while the others keep reading the still-valid value.

```php
/**
 * @template T of string|int|float|bool|array<array-key, string|int|float|bool|array|null>|null
 *
 * @param callable(): T $callback
 *
 * @return T
 *
 * @throws InvalidCacheKeyExceptionInterface         When `$key` breaks the PSR-16 key rules.
 * @throws CacheBackendUnavailableExceptionInterface When the backend cannot be reached.
 */
public function compute(
    string $key,
    callable $callback,
    int $ttl,
    float $beta = Constant::DEFAULT_BETA,
): string|int|float|bool|array|null;
```

- **No lock.** XFetch spreads recomputation over time; it does not lock. On a miss, or when the early-recompute draw fires, each worker that sees it runs `$callback`, so it may run more than once at a time across workers: keep it free of side effects. An implementation MAY lock.
- `$beta` defaults to `Constant::DEFAULT_BETA` (`1.0`, canonical XFetch). `0.0` or less disables early recomputation; a higher value recomputes earlier.
- A `$ttl` of 0 or less returns the value and deletes the entry. Values follow the cache's JSON rule: a value JSON cannot encode is returned and its entry deleted.
- An exception thrown by `$callback` propagates, and the entry stays as it was.
- **Value types.** The native return is `string|int|float|bool|array|null` (BC for implementers since `0.1.0-beta8`): a callback returning an object fails the return type.

`Cache\CacheItemPoolInterface` never gains a method in v1.x; a Waffle capability over PSR-6 comes as a separate optional interface like this one. `Cache\Constant::DEFAULT_TTL` is deprecated since `0.1.0-beta8`, removed in `1.0.0-RC1`: nothing applies it, an omitted TTL means the adapter's configured `default_ttl`, else no expiry.

## Data (persistence, RFC-022)

Added in Beta-3; consumed by the `waffle-commons/data` component.

| Interface | Purpose |
| :--- | :--- |
| `Waffle\Commons\Contracts\Data\Connection\ConnectionPoolInterface` | Worker-safe pool of reusable connections, generalised in Beta-5: `acquire(): ConnectionInterface` (ping-before-dispense, transparent reconnect) and `release(ConnectionInterface): void`. Backend-typed specialisations narrow the surface — `RelationalConnectionPoolInterface` (`acquire(): PdoConnectionInterface`, plus `beginRequestScope()`/`endRequestScope()`) and `RedisConnectionPoolInterface`. `ConnectionPoolInterface` `extends ResettableInterface` (BC for direct implementers since `0.1.0-beta8`): `reset()` returns every borrowed lease to the idle set, rolls back any open transaction and ends any request scope. `acquire()` throws `DatabaseExceptionInterface` when the pool is saturated. |
| `Waffle\Commons\Contracts\Data\Connection\ConnectionInterface` | A leased connection handle: `isAlive(): bool` performs one round-trip and never throws. `kind()` and `id()` were removed in `0.1.0-beta8`: narrow a lease with `instanceof PdoConnectionInterface` or `RedisConnectionInterface`. An implementation deletes both methods, as their `#[\Override]` is now a fatal error. `ConnectionKind` stays, as the label `ConnectionTrackerInterface` takes. |
| `Waffle\Commons\Contracts\Data\Migration\MigrationRunnerInterface` | SQL migration runner: `run(?Closure $onApplied = null): list<string>` — applies pending migrations in version order, idempotently. *Added in `0.1.0-beta7` (OPS-03):* `rollback(int $steps = 1, ?Closure $onReverted = null): list<string>` reverts the most recent versions through their `V.down.sql` scripts, checking every target first; `status(): list<MigrationState>` reports each version. |
| `Waffle\Commons\Contracts\Data\Migration\MigrationState` | *Added in `0.1.0-beta7` (OPS-03).* `final readonly class` — one status row: `public string $version`, `public MigrationStatus $status`, `public bool $reversible`, `public ?string $appliedAt = null` (the ledger value as the driver returns it). |
| `Waffle\Commons\Contracts\Data\Migration\Enum\MigrationStatus` | *Added in `0.1.0-beta7` (OPS-03).* Backed enum: `Applied = 'applied'`, `Pending = 'pending'`, `Missing = 'missing'` (logged, but its script is no longer on disk). |
| `Waffle\Commons\Contracts\Data\Exception\DatabaseExceptionInterface` | Base contract for data-layer failures (`extends Throwable`); `getSqlState(): ?string` exposes the ANSI SQLSTATE when the backend provides one. |
| `Waffle\Commons\Contracts\Data\Exception\SecurityPathViolationExceptionInterface` | `extends DatabaseExceptionInterface` — a Firestore operation would target a non-isolated path (guardrail Rule 1). |
| `Waffle\Commons\Contracts\Data\Exception\UnauthenticatedAccessExceptionInterface` | `extends DatabaseExceptionInterface` — a guarded Firestore read/write was attempted without an authenticated identity (guardrail Rule 3). |
| `Waffle\Commons\Contracts\Data\Repository\RepositoryInterface` | The Stateless Repository Layer (RFC-022 §3), `@template T of object`: `find(QueryInterface): list<T>`, `findOne(QueryInterface): T|null`, `stream(QueryInterface): Generator<int, T>` (the §4.1 buffer-streaming path). No Active Record, no Unit of Work, no Identity Map. |
| `Waffle\Commons\Contracts\Data\Repository\WritableRepositoryInterface` | `extends RepositoryInterface` — the CRUD write surface: `save(object $entity): void` — an **upsert**: a null identity (see `DataMapperInterface::identify()`) inserts a new record; a non-null identity persists the entity whether or not a record with that identity exists. `save()` never returns without persisting: an implementation that cannot upsert throws `DatabaseExceptionInterface` when nothing was written. A backend-assigned identity (null-identity insert) is not reported: give the entity a client-generated identity when the caller needs it. The surface also holds `delete(object): void`, `findById(int\|string): ?T`. Implemented by all seven `waffle-commons/data` repositories. |
| `Waffle\Commons\Contracts\Data\Mapper\DataMapperInterface` | Pure Data Mapper (`@template T of object`) between an immutable entity and its flat storage row: `target()`, `identityField()`, `fields(): list<string>`, `identify(T): int\|string\|null`, `toRow(T): array<string, scalar\|null>`. Keeps entities free of persistence logic (no Active Record). |
| `Waffle\Commons\Contracts\Data\Warmup\DataWarmerInterface` | *Added in Beta-3.* CLI-side artifact warmer behind `bin/waffle data:warmup`: `warmUp(): list<string>` pre-compiles expensive artifacts (SQR trees, routing tables) into PHP cache files primed into OPcache shared memory. Implementations must be stateless and idempotent — warming never runs during an HTTP request. |

### The SQR vocabulary (`Contracts\Data\Query` + `Contracts\Data\Enum`)

The Semantic Query Representation (RFC-022 §3.1) is the shared language between repositories and every driver compiler. The read-side contracts are **PHP 8.4+ interface properties** (`public string $field { get; }`) — satisfied by `readonly` / `private(set)` implementations, no legacy getters:

| Contract | Surface |
| :--- | :--- |
| `Waffle\Commons\Contracts\Data\Query\QueryInterface` | `array $fields { get; }`, `?string $from { get; }`, `array $criteria { get; }`, `array $orderings { get; }`, `?int $limit { get; }`, `?int $offset { get; }` — immutable, compiler-agnostic, I/O-free. |
| `Waffle\Commons\Contracts\Data\Query\ComparisonInterface` | `string $field { get; }`, `Operator $operator { get; }`, `array $values { get; }` (always a list — set and scalar operators share one shape; values are bound, never interpolated). |
| `Waffle\Commons\Contracts\Data\Query\OrderInterface` | `string $field { get; }`, `Direction $direction { get; }`. |
| `Waffle\Commons\Contracts\Data\Enum\Operator: string` | `Equal '='` … `Like 'LIKE'` (nine cases); `isSetOperator(): bool`. |
| `Waffle\Commons\Contracts\Data\Enum\Direction: string` | `Ascending 'ASC'`, `Descending 'DESC'`. |

See [data.md](data.md) for the concrete implementations.

## Event dispatching (PSR-14)

### `Waffle\Commons\Contracts\EventDispatcher\EventDispatcherInterface`

Extends `Psr\EventDispatcher\EventDispatcherInterface`.

`dispatch()` carries `#[\Override]` and the PSR-14 rules: listeners are called in order, the same event is returned, a stoppable event is checked before each listener, and a listener's exception propagates.

A listener provider implements PSR-14's `Psr\EventDispatcher\ListenerProviderInterface`: contracts has none of its own since `0.1.0-beta8`.

### `Waffle\Commons\Contracts\EventDispatcher\EventListenerInterface`

```php
interface EventListenerInterface {}
```

A marker that declares no method. Discovery instantiates only classes implementing it, and registers their `#[AsEventListener]` handlers (event-dispatcher component) with the listener provider: each method that carries the attribute and, when the class itself carries it, the method the attribute names, else `__invoke()`. A handler's event type is its parameter type, unless the attribute names the event.

## Logging (PSR-3)

The framework uses `Psr\Log\LoggerInterface` directly. The reference implementation `Waffle\Commons\Log\StreamLogger` shows the framework's PHP 8.5 style:

```php
public function __construct(
    private(set) readonly string $streamPath = 'php://stderr',
    private(set) readonly string $channel = LogChannel::APP,
    private(set) readonly int $permissions = 0o644,
)
```

## HTTP

The framework relies on PSR-7 (`Psr\Http\Message\*`) and PSR-17 (`Psr\Http\Message\*FactoryInterface`). Beyond those, contracts adds:

### `Waffle\Commons\Contracts\Http\ResponseEmitterInterface`

```php
interface ResponseEmitterInterface
{
    public function emit(ResponseInterface $response): void;
}
```

### `Waffle\Commons\Contracts\Http\GlobalsFactoryInterface`

```php
interface GlobalsFactoryInterface
{
    public function createFromGlobals(): ServerRequestInterface;
}
```

Builds a PSR-7 `ServerRequestInterface` from the ambient SAPI/superglobals. `WaffleRuntime` depends on this port — **not** `http`'s concrete `GlobalsFactory` — so the runtime stays within the contracts-only perimeter; the app injects the concrete.

### `Waffle\Commons\Contracts\Http\ServerRequestFactoryInterface`

**Deprecated since `0.1.0-beta8`, removed in `1.0.0-RC1`.** An empty extension of PSR-17's factory that nothing types against. Type against `\Psr\Http\Message\ServerRequestFactoryInterface` instead; it stays distinct from the from-globals `GlobalsFactoryInterface` above.

### `Waffle\Commons\Contracts\Http\ClientIpResolverInterface`

*Added in `0.1.0-beta7` (NET-01).*

```php
interface ClientIpResolverInterface
{
    /** The client's IP address, or null when the request carries none (a request built outside a server). */
    public function resolve(ServerRequestInterface $request): ?string;
}
```

Behind a proxy `REMOTE_ADDR` is the proxy's address, and `X-Forwarded-For` holds whatever the client wrote
unless a trusted proxy appended to it. An implementation trusts the forwarded chain only from an explicit
allow-list of proxies and returns the right-most address that is not one, so a client cannot choose its own
key. Every IP-bound check goes through it. Implementation: `http`'s `TrustedProxyClientIpResolver`
([http.md](http.md#client-ip-behind-trusted-proxies-net-01)).

## Rate limiting (NET-01)

*Added in `0.1.0-beta7` (NET-01, RFC-017 §3.1, RFC-024 §5.1).* Implementations: `security`'s `RateLimiter`
and `RateLimitMiddleware` ([security.md](security.md#rate-limiting-net-01)), `data`'s
`RedisLimiterStateStorage` ([data.md](data.md#shared-state-for-limiters-and-breakers-net-0103)).

The value objects in this section and the next validate every write with a **property hook**. `TokenBucket`
and `TimeoutPolicy` are shown in full; elsewhere a hook body written `{ /* ≥ 1 */ }` is elided, and every
elided hook has the same shape — `if (<outside the bound>) { throw new InvalidArgumentException('…'); }`
then `$this->property = $value;`.

### `Waffle\Commons\Contracts\RateLimit\RateLimiterInterface`

```php
interface RateLimiterInterface
{
    /**
     * @param string $key  The bucket's key, e.g. "ip:203.0.113.7" or "login:alice"; never empty.
     * @param int    $cost Between 1 and the bucket capacity.
     *
     * @throws InvalidArgumentException When the key is empty or the cost does not fit the bucket.
     */
    public function consume(string $key, int $cost = 1): RateLimitDecision;
}
```

A storage outage never surfaces as an exception: the limiter applies its failure mode and says so in the
decision (`$enforced`).

### `Waffle\Commons\Contracts\RateLimit\LimiterStateStorageInterface`

```php
interface LimiterStateStorageInterface
{
    /**
     * @throws InvalidArgumentException       When the key is empty or the cost does not fit the bucket.
     * @throws StateStorageExceptionInterface When the storage is unreachable or refuses the operation.
     */
    public function consume(string $key, TokenBucket $bucket, int $cost): RateLimitDecision;
}
```

Atomically refills the bucket of `$key` for the time elapsed since its last use, then takes `$cost` tokens
if it holds that many; a new bucket starts full. Each operation is atomic, and the storage keeps the time
itself, so concurrent workers — and hosts whose clocks drift — agree on every bucket. An in-memory
implementation is correct for a single worker only.

### `Waffle\Commons\Contracts\RateLimit\TokenBucket`

```php
final class TokenBucket
{
    /** The longest refill period: one day. */
    public const int MAX_PERIOD_SECONDS = 86_400;

    public function __construct(
        public private(set) int $capacity {
            set(int $value) {
                if ($value < 1) {
                    throw new InvalidArgumentException('A token bucket holds at least one token.');
                }
                $this->capacity = $value;
            }
        },
        public private(set) int $periodSeconds {
            set(int $value) {
                if ($value < 1 || $value > self::MAX_PERIOD_SECONDS) {
                    throw new InvalidArgumentException('A token bucket refills in 1 to 86400 seconds.');
                }
                $this->periodSeconds = $value;
            }
        },
    ) {}
}
```

Holds at most `$capacity` tokens and refills completely in `$periodSeconds`: "100 requests a minute" is
`new TokenBucket(100, 60)`, and the capacity is also the largest burst. The constructor-promoted properties
combine **asymmetric visibility** (`public private(set)`: readable everywhere, writable only inside the
class) with **property hooks** (`set(int $value) { … }`) that validate every write, so an invalid bucket
cannot exist.

### `Waffle\Commons\Contracts\RateLimit\RateLimitDecision`

```php
final class RateLimitDecision
{
    public function __construct(
        public private(set) bool $allowed,
        public private(set) int $limit { set(int $value) { /* ≥ 1 */ } },
        public private(set) int $remaining { set(int $value) { /* ≥ 0 */ } },
        public private(set) int $resetSeconds { set(int $value) { /* ≥ 0 */ } },
        public private(set) int $retryAfterSeconds = 0 { set(int $value) { /* ≥ 0 */ } },
        public private(set) bool $enforced = true,
    );
}
```

What the response headers need: `$limit` → `RateLimit-Limit`, `$remaining` → `RateLimit-Remaining`,
`$resetSeconds` → `RateLimit-Reset`, `$retryAfterSeconds` → `Retry-After` on a `429`. Each hook throws an
`InvalidArgumentException` on a value below its bound; the constructor also refuses `$remaining > $limit`,
and requires a denied decision to carry a `Retry-After` of at least 1 second and an allowed one none.
`$enforced` is false when the limiter could not reach its storage and applied its failure mode: the counts
are unknown, so the `RateLimit-*` headers are omitted.

### `Waffle\Commons\Contracts\RateLimit\Exception\StateStorageExceptionInterface`

`interface StateStorageExceptionInterface extends Throwable {}` — the shared state is unavailable. The
limiter and the breaker catch it to apply their failure mode without coupling to the storage.

## Outbound resilience (NET-02/03)

*Added in `0.1.0-beta7` (NET-02/03, RFC-024).* Implementations: `http-client`'s `Client`,
`RetryingClient` and `CircuitBreakerClient` ([http-client.md](http-client.md#resilience-net-0203)),
`data`'s `RedisCircuitStateStorage` ([data.md](data.md#shared-state-for-limiters-and-breakers-net-0103)).

### `Waffle\Commons\Contracts\HttpClient\TimeoutPolicy`

```php
final class TimeoutPolicy
{
    public const int DEFAULT_CONNECT_MS = 1000;
    public const int DEFAULT_TOTAL_MS = 10_000;
    public const int MAX_CONNECT_MS = 30_000;
    public const int MAX_TOTAL_MS = 120_000;

    public function __construct(
        public private(set) int $connectMs = self::DEFAULT_CONNECT_MS {
            set(int $value) {
                if ($value < 1 || $value > self::MAX_CONNECT_MS) {
                    throw new InvalidArgumentException('A connect timeout lies between 1 and 30000 ms.');
                }
                $this->connectMs = $value;
            }
        },
        public private(set) int $totalMs = self::DEFAULT_TOTAL_MS {
            set(int $value) {
                if ($value < 1 || $value > self::MAX_TOTAL_MS) {
                    throw new InvalidArgumentException('A total timeout lies between 1 and 120000 ms.');
                }
                $this->totalMs = $value;
            }
        },
    ) {}
}
```

No infinite timeout can be built: cURL reads `0` as "no timeout", so the hooks refuse `≤ 0` and anything
above the ceilings.

### `Waffle\Commons\Contracts\HttpClient\RetryPolicy`

```php
final class RetryPolicy
{
    /** @var list<int> */
    public const array RETRYABLE_STATUSES = [429, 502, 503, 504];

    public const int MAX_ATTEMPTS = 10;
    public const int MAX_DELAY_MS = 60_000;
    public const int MAX_BUDGET_MS = 120_000;

    public function __construct(
        public private(set) int $maxAttempts = 3 { set(int $value) { /* 1 to MAX_ATTEMPTS */ } },
        public private(set) int $baseDelayMs = 100 { set(int $value) { /* 1 to MAX_DELAY_MS */ } },
        public private(set) int $maxDelayMs = 2000 { set(int $value) { /* 1 to MAX_DELAY_MS */ } },
        public private(set) int $budgetMs = 15_000 { set(int $value) { /* 1 to MAX_BUDGET_MS */ } },
        public private(set) bool $retryNonIdempotent = false,
    ) {}
}
```

A transport failure or a retryable status is retried with exponential backoff and full jitter, up to
`$maxAttempts` attempts in all, and no wait starts once `$budgetMs` would be exceeded. Only idempotent
methods (RFC 9110: `GET`, `HEAD`, `OPTIONS`, `PUT`, `DELETE`) are retried unless `$retryNonIdempotent` is
set. A `Retry-After` may exceed `$maxDelayMs` when it fits the remaining budget (RFC-024 §5.4). Each hook
throws an `InvalidArgumentException` outside its bounds.

Since `0.1.0-beta8` the three ceilings are public constants (`MAX_ATTEMPTS` 10, `MAX_DELAY_MS` 60 000,
`MAX_BUDGET_MS` 120 000), and the constructor also enforces the order **base delay ≤ max delay ≤ budget**: a base delay above the cap, or a cap above the budget, throws an `\InvalidArgumentException`, so a configuration asking for one fails at boot. The shipped defaults (100, 2 000 and 15 000 ms) fit.

### `Waffle\Commons\Contracts\HttpClient\SettlingClientInterface`

```php
interface SettlingClientInterface extends ConcurrentClientInterface
{
    /**
     * @param array<array-key, RequestInterface> $requests
     *
     * @return array<array-key, ResponseInterface|ClientExceptionInterface> One outcome per request, in the
     *         batch's key order.
     */
    public function settleRequests(array $requests): array;
}
```

A concurrent client that settles a whole batch: every request ends with its response or the exception its
transfer failed with, and none is thrown. The resilience decorators need every outcome — the breaker counts
each, the retry policy resends only what failed — so a decorator below them implements this to keep a batch
concurrent (`auth`'s `AuthenticatedSettlingClient`, for one); a client that does not is sent one request at
a time.

### `Waffle\Commons\Contracts\CircuitBreaker\CircuitBreakerPolicy`

```php
final class CircuitBreakerPolicy
{
    public const int MAX_WINDOW_SECONDS = 3600;
    public const int MAX_COOL_DOWN_SECONDS = 3600;
    public const int MAX_HALF_OPEN_TRIALS = 10;

    public function __construct(
        public private(set) int $failureRatePercent = 50 { set(int $value) { /* 1 to 100 */ } },
        public private(set) int $minimumCalls = 10 { set(int $value) { /* ≥ 1, no ceiling */ } },
        public private(set) int $windowSeconds = 60 { set(int $value) { /* 1 to MAX_WINDOW_SECONDS */ } },
        public private(set) int $coolDownSeconds = 30 { set(int $value) { /* 1 to MAX_COOL_DOWN_SECONDS */ } },
        public private(set) int $halfOpenTrials = 1 { set(int $value) { /* 1 to MAX_HALF_OPEN_TRIALS */ } },
    ) {}
}
```

Closed → open when, within `$windowSeconds`, at least `$minimumCalls` calls were recorded and
`$failureRatePercent` % or more failed. Open → half-open after `$coolDownSeconds`. Half-open admits
`$halfOpenTrials` trial calls: a success closes the circuit, a failure opens it again. Each hook throws an
`InvalidArgumentException` outside its bounds. `data`'s Redis storage also opens a circuit on a run of failures
([data.md](data.md#shared-state-for-limiters-and-breakers-net-0103)).

Since `0.1.0-beta8` the ceilings are public constants: `MAX_WINDOW_SECONDS` and `MAX_COOL_DOWN_SECONDS` (3600, the hooks' former literals) and `MAX_HALF_OPEN_TRIALS` (10), so a breaker configured with more than 10 half-open trials fails at boot. `$minimumCalls` keeps a floor of 1 and no ceiling.

### `Waffle\Commons\Contracts\CircuitBreaker\CircuitStateStorageInterface`

```php
interface CircuitStateStorageInterface
{
    /** @throws StateStorageExceptionInterface When the storage is unreachable. */
    public function acquire(string $circuit, CircuitBreakerPolicy $policy): CircuitDecision;

    /** @throws StateStorageExceptionInterface When the storage is unreachable. */
    public function record(string $circuit, CircuitBreakerPolicy $policy, bool $success): CircuitDecision;
}
```

`acquire()` answers whether a call may go now — always when closed, never while open before the cool-down,
for at most `$halfOpenTrials` calls when half-open — and turns an open circuit whose cool-down elapsed
half-open. `record()` reports the outcome and opens or closes the circuit as the policy says. Every
operation is atomic, in the same storage family as the limiter's.

### `CircuitDecision`, `CircuitState`, `CircuitStateChanged`, `CircuitOpenExceptionInterface`

```php
final readonly class CircuitDecision
{
    public function __construct(
        public bool $allowed,
        public CircuitState $state,
        public ?CircuitState $previous = null,
    ) {}

    /** True when this operation moved the circuit from `$previous` to `$state`. */
    public function isTransition(): bool;
}

enum CircuitState: string
{
    case Closed = 'closed';
    case HalfOpen = 'half_open';
    case Open = 'open';
}

final readonly class CircuitStateChanged   // Contracts\CircuitBreaker\Event
{
    /**
     * @param string $circuit The circuit's name: the upstream origin it protects, e.g. "https://api.example.com:443",
     *                        followed by a space and a group when the breaker splits that origin into several
     *                        circuits, e.g. "https://api.example.com:443 reports".
     */
    public function __construct(
        public string $circuit,
        public CircuitState $from,
        public CircuitState $to,
    ) {}
}

interface CircuitOpenExceptionInterface extends Throwable {}   // Contracts\CircuitBreaker\Exception
```

`CircuitStateChanged` is dispatched through PSR-14, so listeners in any component react without importing
the client that owns the breaker. A `CircuitOpenExceptionInterface` means the call failed fast before any
connection; its code is the HTTP status the error handler renders (`503`), and it is never retried.

## Health checks (OPS-01)

*Added in `0.1.0-beta7` (OPS-01, RFC-023 §3.1).* Runner: `pipeline`'s `ReadinessProbe`
([pipeline.md](pipeline.md#orchestrator-probes-ops-0102)).

### `Waffle\Commons\Contracts\Health\HealthCheckInterface`

```php
interface HealthCheckInterface
{
    /** Stable identifier, used in the detailed report and in `waffle.health.required`: "db.pool", "redis". */
    public function name(): string;

    /** Whether a failure of this probe makes the instance not ready. */
    public function isCritical(): bool;

    /** Probes the dependency within the probe's own timeout. Never throws: a failure is a down result. */
    public function check(): HealthResult;
}
```

Components ship their own probes; the application registers them and declares the required ones by name.
A probe stays cheap — it leases a pooled connection rather than opening one — because it runs on every
`/readyz` call.

### `Waffle\Commons\Contracts\Health\HealthResult` and `Enum\HealthStatus`

```php
final readonly class HealthResult
{
    private function __construct(
        public HealthStatus $status,
        public string $detail,
    ) {}

    public static function up(string $detail = ''): self;

    public static function down(string $detail): self;
}

enum HealthStatus: string
{
    case Up = 'up';
    case Down = 'down';
}
```

Binary on purpose (RFC-023 §5.4). `$detail` is meant for the private report only: the public body never
shows it, because dependency topology is reconnaissance data. The probe runner measures each duration
itself; a probe does not report it.

## Security

### `Waffle\Commons\Contracts\Security\SecurityInterface`

```php
namespace Waffle\Commons\Contracts\Security;

interface SecurityInterface
{
    /**
     * @param list<class-string> $expectations
     * @throws SecurityExceptionInterface When $object fails an expectation or a rule.
     */
    public function analyze(object $object, array $expectations = []): void;
}
```

`SecurityExceptionInterface` is the only documented exception; the `ReflectionException` that beta7 documented could not occur.

### `Waffle\Commons\Contracts\Security\SecurityRuleInterface` / `VoterInterface`

Building blocks for the ABAC ladder (`Level1Rule`…`Level10Rule`) and attribute-based voters. `SecurityRuleInterface` is `@internal` since `0.1.0-beta8` and outside the BC promise (`contracts/BC-POLICY.md`): only the security component's level rules implement it.

A voter implements:

```php
public function decide(SecurityContextInterface $ctx, ?object $subject = null): bool;
```

It receives the request-scoped security context (the authenticated identity, if any, with its `roles`, and the client IP) and the subject under decision: the domain object the subject resolver returned or the caller supplied, else the PSR-7 request, else `null`. Ownership/IDOR rules are therefore expressible. Access is granted only when every voter that applies returns `true` (consensus); deny by returning `false`, since an exception thrown from a voter is not a denial, it propagates and fails the request. `?object $subject` replaces `mixed` since `0.1.0-beta8`; an implementation that still declares `mixed $subject` remains valid.

### `Waffle\Commons\Contracts\Security\Csrf\CsrfTokenManagerInterface`

```php
public function issue(string $id, string $binding, ?int $ttlSeconds = null): CsrfTokenInterface;
public function validate(string $id, string $binding, string $candidate): bool;
```

The second parameter is `$binding` since `0.1.0-beta8` (it was `$sessionId`; a named-argument caller using `sessionId:` must rename). A token is bound to the pair (`$id`, `$binding`) and validates only against that pair. The binding names the principal the token belongs to:

- `auth:<subject>` when the request carries an authenticated identity (the subject of the `UserIdentityInterface` published on the `Auth\Constant::REQUEST_ATTRIBUTE` request attribute);
- else `anon:<session id>`, the anonymous session id published on the `Csrf\Constant::SESSION_REQUEST_ATTRIBUTE` request attribute (the `Csrf\Constant::SESSION_COOKIE_NAME` cookie).

A token issued while anonymous stops validating once the session authenticates: issue a token with the binding the validating middleware derives from the same request. The manager is stateless; `validate()` runs in constant time and never throws (a malformed value, an expired token, another id or binding, an empty binding and a bad signature all return `false`); `issue()` throws `InvalidArgumentException` for an empty binding or a negative TTL. `$ttlSeconds` is `null` (the implementation's default), `0` (no expiry) or a positive number of seconds. `refresh()`, `revoke()` and `hasValid()` are deprecated since `0.1.0-beta8`, removed in `1.0.0-RC1`: use `issue()`, and rotate the signing secret to invalidate every token.

### `Waffle\Commons\Contracts\Security\SubjectResolverInterface`

*Added in Beta-6 (SEC-05).* Resolves the domain subject under decision for the current request:

```php
public function resolve(ServerRequestInterface $request): ?object;
```

The security middleware invokes it post-routing / pre-dispatch (route parameters are already request attributes) and threads the returned value into every voter as `$subject`, taking precedence over the bare request. Fail-closed: a resolution failure MUST throw (the caller denies the request); `null` is reserved for routes that genuinely carry no resource. Implementations must be stateless. The return is `?object` since `0.1.0-beta8` (BC for implementers): an implementation that declares `mixed`, an array or a scalar no longer loads; return the domain object, or a value object of your own that holds the route parameters.

### Attributes

- `Waffle\Commons\Contracts\Security\Attribute\PublicAccess` — method-only opt-out from fail-closed ABAC (see [attributes-public-access.md](attributes-public-access.md)).
- `Waffle\Commons\Contracts\Security\Attribute\Voter` — declares a required ABAC voter (by FQCN) on a controller class or method.
- `Waffle\Commons\Contracts\Security\Csrf\Attribute\RequiresCsrfToken` — marks a route as requiring CSRF validation.

## Handlers

### `Waffle\Commons\Contracts\Handler\ArgumentResolverInterface`

Resolves controller method arguments — including `#[Dto]`-marked DTOs hydrated from the parsed request body.

```php
/**
 * @param array<string, string> $routeParams The path values of the matched route, by parameter name.
 *
 * @return list<string|int|float|bool|array<array-key, string|int|float|bool|array|object|null>|object|null>
 *
 * @throws \Waffle\Commons\Contracts\Exception\Validation\ValidationExceptionInterface When a route value or a `#[Dto]` body cannot be coerced or hydrated (422).
 * @throws \RuntimeException When a parameter has no source.
 */
public function resolve(
    object $controller,
    string $method,
    ServerRequestInterface $request,
    array $routeParams,
): array;
```

`$controller` is the resolved instance, never a class-string. The dispatcher spreads the result into the call, so the list is positional: one entry per parameter of the action, in declaration order, default values included. No `mixed` since `0.1.0-beta8`.

### `Waffle\Commons\Contracts\Handler\ResponseFactoryAwareInterface`

```php
public function setResponseFactory(ResponseFactoryInterface $responseFactory): void;
```

A controller that implements it receives the PSR-17 response factory before its action runs: the dispatcher tests the interface, never the method's name. `AbstractController` implements it, which is what `jsonResponse()` builds on.

### `Waffle\Commons\Contracts\Handler\ResponseConverterInterface`

Converts what a controller action returned into a PSR-7 `ResponseInterface`.

```php
/**
 * @param int|float|string|bool|array<array-key, string|int|float|bool|array|object|null>|object|null $result
 *
 * @throws \RuntimeException When no conversion strategy accepts the value.
 * @throws \JsonException When the value is converted to JSON and cannot be encoded.
 */
public function convert(int|float|string|bool|array|object|null $result): ResponseInterface;
```

The union replaces `mixed` since `0.1.0-beta8`, so a resource is no longer a controller result (the dispatcher refuses it before conversion). The default dispatcher returns a `ResponseInterface` result as it is and never passes one here; an implementation that receives one anyway passes it through unchanged.

## Validation

### `Waffle\Commons\Contracts\Validation\ValidatorInterface`

```php
interface ValidatorInterface
{
    /** @param list<string> $groups */
    public function validate(object $value, array $groups = []): ValidationResultInterface;
}
```

### `ValidationResultInterface`

```php
interface ValidationResultInterface
{
    public function isValid(): bool;

    /** @return list<ViolationInterface> */
    public function getViolations(): array;
}
```

### `ViolationInterface`

```php
interface ViolationInterface
{
    public function getMessage(): string;
    public function getPropertyPath(): string;
    public function getInvalidValue(): object;
}
```

`getInvalidValue()` returns `object` instead of `mixed` since `0.1.0-beta8` (BC for implementers): it is the validated object, and the failing value is at `getPropertyPath()` when that is not empty. `getPropertyPath()` is an empty string when the failure concerns the whole object.

Beta-1 strongly favors **Property Hooks on `readonly` DTOs** over external validators — the validator interfaces are reserved for cases where validation must happen outside the DTO's own constructor.

## Marker attributes

### `Waffle\Commons\Contracts\Attribute\Dto`

```php
#[Attribute(Attribute::TARGET_CLASS)]
final readonly class Dto {}
```

`ControllerArgumentResolver` detects this attribute on a controller parameter's type, decodes the PSR-7 parsed body, and instantiates the DTO. Validation happens inside the DTO's PHP 8.5 Property Hooks.

## Console

| Interface | Purpose |
| :--- | :--- |
| `Waffle\Commons\Contracts\Console\ConsoleApplicationInterface` | `@internal` since `0.1.0-beta8`, outside the BC promise (`contracts/BC-POLICY.md`): the console component's application shape (`getName`, `getVersion`, `add`, `has`, `find`, `all`, `run`). |
| `Waffle\Commons\Contracts\Console\CommandInterface` | A single command (`getName`, `getDescription`, `execute(InputInterface, OutputInterface)`). |
| `Waffle\Commons\Contracts\Console\InputInterface` | CLI input abstraction (positional + named options). `withArgumentNames(array $names): static` (added in `0.1.0-beta8`) returns a copy whose positional values are bound, in order, to `$names`. `getOptions()` returns `array<string, string|true>`: a flag given without a value maps to `true`, and `getOption()` returns the default for it, so test flags with `hasOption()`. |
| `Waffle\Commons\Contracts\Console\OutputInterface` | CLI output abstraction (`writeLine`, `writeError`, `setVerbosity`). |
| `Waffle\Commons\Contracts\Console\Constant` | `@internal` since `0.1.0-beta8`, outside the BC promise (`contracts/BC-POLICY.md`): console's parsing and naming constants (`DEFAULT_APP_NAME`, `COMMAND_LIST`, `COMMAND_HELP`, `OPTION_PREFIX_LONG`, `OPTION_PREFIX_SHORT`). |

Plus enums:

- `Waffle\Commons\Contracts\Console\Enum\ExitCode` — `SUCCESS = 0`, `FAILURE = 1`, `USAGE = 64`, `DATA_ERR = 65`, `NO_INPUT = 66`, `NO_PERM = 77`, `CONFIG = 78` (BSD `sysexits(3)`). An open enum: keep a default arm when matching. `isSuccess()` and `isFailure()` were removed in `0.1.0-beta8`; the rule stays `0` = success.
- `Waffle\Commons\Contracts\Console\Enum\Verbosity` — `QUIET`, `NORMAL`, `VERBOSE`, `VERY_VERBOSE`, `DEBUG`.

## Runtime

### `Waffle\Commons\Contracts\Runtime\RuntimeInterface`

The contract `WaffleRuntime` implements. Its single non-constructor method is:

```php
public function loop(KernelInterface $kernel, int $maxRequests = 500): void;
```

### `Waffle\Commons\Contracts\Runtime\AuditRunnerInterface`

Contract for running an external audit script and streaming its output (consumed by the `igor:audit` console command; concrete `ProcessAuditRunner` lives in `waffle-commons/runtime`). Executes the script without a shell and reports each line to a `Closure`:

```php
public function run(string $scriptPath, string $workingDirectory, array $arguments, Closure $onLine): int;
```

## Service

### `Waffle\Commons\Contracts\Service\ReflectionServiceInterface`

```php
public function hasAttribute(string $className, string $attributeName): bool;
public function getMethodParameters(string|object $target, string $method): array;
public function getConstructorParameters(string $className): ?array;
public function newInstance(string $className, array $namedArgs = []): object;
```

The framework's one access to the reflection of controllers and DTOs. An implementation is stateless and has no side effect beyond the constructor `newInstance()` is asked to run.

### `Waffle\Commons\Contracts\Service\ResettableInterface`

```php
interface ResettableInterface
{
    public function reset(): void;
}
```

Implemented by anything that needs per-request reset under FrankenPHP worker mode (Container, internal Kernel state, the data layer's `PDOConnectionPool`, custom services). The reset rules:

- `reset()` runs after every request: the container's `reset()` cascade, driven by `KernelInterface::reset()`, calls it on every resettable service.
- It restores the state the service had after boot, and must be idempotent and cheap.
- It should not throw; a throw does not stop the other services' resets, and is rethrown once they all ran.
- Declare `implements ResettableInterface` on the class itself: the worker-safety gate (igor) does not follow inherited interfaces.

## Constants

### `Waffle\Commons\Contracts\Constant\Constant`

`final class Constant` is the canonical typed-constant store used across the ecosystem:

```php
public const string APP_ENV          = 'APP_ENV';
public const string APP_DEBUG        = 'APP_DEBUG';
public const string ENV_DEV          = 'dev';
public const string ENV_TEST         = 'test';
public const string ENV_STAGING      = 'staging';
public const string ENV_PROD         = 'prod';
public const string ENABLED          = 'enabled';
public const string DISABLED         = 'disabled';
public const string ATTR_CLASSNAME   = '_classname';
public const string ATTR_METHOD      = '_method';
public const string ATTR_PARAMS      = '_params';      // added in 0.1.0-beta7
public const string ATTR_ARGUMENTS   = '_arguments';   // added in 0.1.0-beta8
public const string ATTR_PATH        = '_path';        // added in 0.1.0-beta8
public const string ATTR_NAME        = '_name';        // added in 0.1.0-beta8
```

`ATTR_ARGUMENTS`, `ATTR_PATH` and `ATTR_NAME` are the request attributes under which the routing middleware publishes the matched route's argument table, path pattern and name. Members marked `@internal` (`CURRENT_DIR`, `PREVIOUS_DIR`, `PHPEXT`, `EMPTY_STRING`, `ARRAY_SEPARATOR_ALL`, `TYPE_MIXED`, `TYPE_VOID`) are framework literals outside the BC promise (`contracts/BC-POLICY.md`).

**Deprecated since `0.1.0-beta8`, removed in `1.0.0-RC1`** (nothing reads them; each carries the native `#[\Deprecated]`): `SECURITY_LEVEL0` to `SECURITY_LEVEL10` (the level is the int key `waffle.security.level`), `ENV_DEFAULT`, `ENV_EXCEPTION`, `FAILSAFE_DEFAULT`, `QUESTIONMARK`, `DEFAULT`, `DEFAULT_DATA`, `WEB`, `REQUEST_URI`, `TYPE_STRING`, `TYPE_INT`, `DS_STORE`, `METHOD_GET` and `METHOD_POST` (use `Routing\Constant`), `ATTR_CONTROLLER` and `CONTROLLER` (use `ATTR_CLASSNAME`).

Component-specific constant classes live alongside their interfaces: `Waffle\Commons\Contracts\Cache\Constant` (backend identifiers `BACKEND_ARRAY`, `BACKEND_FILE`, `BACKEND_REDIS`), `Waffle\Commons\Contracts\Console\Constant`, `Waffle\Commons\Contracts\Security\Csrf\Constant`, etc.

## Enums

- `Waffle\Commons\Contracts\Enum\Failsafe` — backed-string enum (`ENABLED`/`DISABLED`) governing the Config component's failsafe boot path.
- `Waffle\Commons\Contracts\Console\Enum\ExitCode` — typed CLI exit codes.
- `Waffle\Commons\Contracts\Console\Enum\Verbosity` — verbosity ladder.

## Exception interfaces

The contracts package declares interfaces (never concrete exceptions). Implementations live in each consuming component.

- `Waffle\Commons\Contracts\Exception\WaffleExceptionInterface` — the root of the exception hierarchy (since `0.1.0-beta8`). It `extends Throwable` and declares nothing more. Every contracts exception interface extends it, directly or through the root marker of its domain, so `catch (WaffleExceptionInterface)` catches every failure a contracts marker describes. The PHP and PSR built-ins a component throws for a caller error are not caught by it.
- `Waffle\Commons\Contracts\Exception\Validation\ValidationExceptionInterface` — exposes `getField(): ?string` for RFC 7807 enrichment.
- `Waffle\Commons\Contracts\Routing\Exception\RouteNotFoundExceptionInterface` — and, since Beta-1, the concrete `RouteNotFoundException` (also in contracts) that the pipeline throws on a missed route.
- `Waffle\Commons\Contracts\Routing\Exception\MethodNotAllowedExceptionInterface` — and the concrete `MethodNotAllowedException` thrown on 405 Method Not Allowed errors, exposing `getAllowedMethods()`.
- `Waffle\Commons\Contracts\Cache\Exception\CacheExceptionInterface` and friends.
- `Waffle\Commons\Contracts\Security\Exception\SecurityExceptionInterface` and friends.
- `Waffle\Commons\Contracts\Security\Csrf\Exception\CsrfExceptionInterface` — extends `SecurityExceptionInterface`, so a CSRF refusal is a `403` like the others. Its two children tell a dropped token from a forged one: `MissingCsrfTokenExceptionInterface` and `InvalidCsrfTokenExceptionInterface`.
- `Waffle\Commons\Contracts\HttpClient\Exception\HttpClientExceptionInterface` — any failure of the HTTP client, also a PSR-18 `ClientExceptionInterface`; `RequestExceptionInterface`, `NetworkExceptionInterface` and `CircuitOpenExceptionInterface` extend it.
- `Waffle\Commons\Contracts\Config\Exception\InvalidConfigurationExceptionInterface`.
- `Waffle\Commons\Contracts\Console\Exception\ConsoleExceptionInterface` (parent of `CommandNotFoundExceptionInterface`, `InvalidArgumentExceptionInterface`).

This interface-only approach lets the `ErrorHandlerMiddleware`'s status-code resolver match by interface and pick the right HTTP status without coupling to a specific implementation class.
