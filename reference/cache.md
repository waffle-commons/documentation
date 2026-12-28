# Cache Reference (`waffle-commons/cache`)

> **Release:** `0.1.0-beta8` &nbsp;|&nbsp; *One value codec for every adapter, PSR-16 TTL rules on Redis, a DSN-safe factory*
> **PSR Compliance:** PSR-6 (`Psr\Cache\CacheItemPoolInterface`), PSR-16 (`Psr\SimpleCache\CacheInterface`)

PSR-6 + PSR-16 cache implementation tuned for FrankenPHP worker mode. Every adapter is stateless across requests, fail-secure, and zero-baseline under Mago.

## Adapters

| Class | Backend | Worker scope | Notes |
| :--- | :--- | :--- | :--- |
| `Waffle\Commons\Cache\Adapter\ArrayCache` | In-memory PHP array | Single worker request cycle | Ultra-fast; lifetime = worker request. |
| `Waffle\Commons\Cache\Adapter\FileCache` | Filesystem | Per host | Strict permission handling, no `/tmp` foot-guns. |
| `Waffle\Commons\Cache\Adapter\RedisCache` | Redis (via `predis/predis`) | Cluster-wide | Shared across multiple workers / hosts. |

All adapters implement `Waffle\Commons\Contracts\Cache\CacheInterface` (which extends PSR-16's `Psr\SimpleCache\CacheInterface`).

## Pool (PSR-6 view)

`Waffle\Commons\Cache\Pool\CachePool` wraps any `CacheInterface` adapter and exposes the PSR-6 `CacheItemPoolInterface` API on top of it. Items are represented by `Waffle\Commons\Cache\Pool\CacheItem`.

## Factory — `Waffle\Commons\Cache\Factory\CacheFactory`

Builds a concrete adapter from a backend identifier and a flat options array. Kept parameter-driven (no `ConfigInterface` dependency) so the `cache` component stays agnostic of how the host application stores configuration.

```php
final readonly class CacheFactory
{
    public const float REDIS_TIMEOUT = 1.0;

    public function __construct(
        private ?ConnectionTrackerInterface $tracker = null,
    ) {}

    public function create(string $adapter, #[\SensitiveParameter] array $options = []): CacheInterface
}
```

`$options` is marked `#[\SensitiveParameter]`: the Redis DSN usually carries a password, so a stack trace never
shows the argument.

Backend identifiers — exact constants from `Waffle\Commons\Contracts\Cache\Constant`:

| Identifier | Adapter | Required options | Optional options |
| :--- | :--- | :--- | :--- |
| `Constant::BACKEND_ARRAY` | `ArrayCache` | — | `default_ttl: int` |
| `Constant::BACKEND_FILE` | `FileCache` | `directory: string` | `default_ttl: int` |
| `Constant::BACKEND_REDIS` | `RedisCache` | — | `dsn: string` (default `redis://localhost:6379`), `prefix: string`, `default_ttl: int` |

Unknown identifier → `Waffle\Commons\Cache\Exception\InvalidCacheConfigurationException`, an
`\InvalidArgumentException`. Backend construction failure (a missing `directory` option, for example) →
`Waffle\Commons\Cache\Exception\CacheBackendUnavailableException`. A Redis DSN that Predis cannot parse →
`InvalidCacheConfigurationException` too, whose message names no part of the DSN; Predis's own exception is not
chained. The DSN's nested options (TLS: `ssl[cafile]`, `ssl[verify_peer]`) still reach the client.

On its own, Predis waits 5 s to connect and PHP's `default_socket_timeout` (60 s) to read, so the cache's `/readyz` check could outlast the readiness probe. `CacheFactory` sets both to `REDIS_TIMEOUT` seconds; a DSN that sets its own (`?timeout=…&read_write_timeout=…`) keeps them (*since `0.1.0-beta7`*, RFC-023 §3.2).

## Connection tracing (DIAG-03)

`CacheFactory` accepts an optional dev-only `?Waffle\Commons\Contracts\Data\Connection\ConnectionTrackerInterface`; when present it is threaded into `RedisCache`, which marks its connection open (`ConnectionKind::Redis`) when each command starts and closes that tracker entry when the command returns. The socket itself stays open and shared across requests, so the runtime's orphaned-connection tracer does not report it at the end of a request. In production the tracker is `null` and the hook is a zero-cost no-op. See [runtime.md → Orphaned-connection tracer](runtime.md#orphaned-connection-tracer--connectiontracker-diag-03).

## Values and TTL

The three adapters share these rules (*since `0.1.0-beta8`*):

- **One JSON codec.** Every adapter stores a value as JSON, never as a serialized PHP object. A value comes back
  as `json_decode(..., associative: true)` returns it: an object comes back as an associative array, a float
  keeps its type (`1.0` stays a float). A value JSON cannot encode is refused: `set()` returns `false`.
- **A TTL of zero or less deletes the entry** (PSR-16): a negative `int`, a `DateInterval` in the past, an
  expired PSR-6 item and `compute(..., ttl: 0)` all remove the key. A positive TTL becomes the entry's expiry; on
  Redis, the key's own expiry (`SETEX`).
- **Keys are checked before any write.** `setMultiple()` validates every key first; one invalid key throws
  `InvalidCacheKeyException` and nothing is written.

### `RedisCache`

```php
final readonly class RedisCache implements CacheInterface, StampedeProtectionInterface
{
    public function __construct(
        PredisClient $client,
        string $prefix = 'waffle:cache:',
        private ?int $defaultTtl = null,
        ?ConnectionTrackerInterface $tracker = null,
        ?ClockInterface $clock = null,
    ) {}
}
```

- Redis's TTL is the only expiry an entry has: `get()`, `getMultiple()`, `has()` and `compute()` all follow it,
  so an `EXPIRE` set by another writer is honoured and no host clock decides when an entry ends. The optional
  PSR-20 `$clock` (default: utils' `SystemClock`) only turns a `DateInterval` TTL into seconds.
- `compute()` reads the entry and its remaining TTL (`PTTL`) in one Lua script sent with `EVAL`. The Redis ACL
  must allow scripting for the cache's user: when it denies `EVAL`, every `compute()` throws
  `CacheBackendUnavailableException`, while `get()`, `set()` and `has()` keep working.
- `compute()` reuses an entry stored without an expiry, as `FileCache` does: an entry another writer made
  permanent (`PERSIST`) is reused until it is deleted.

## Key validation

`Waffle\Commons\Cache\KeyValidator` enforces the PSR-16 key character set. Invalid keys throw `Waffle\Commons\Cache\Exception\InvalidCacheKeyException`.

## Stampede protection

`Waffle\Commons\Cache\Trait\StampedeAwareTrait` implements probabilistic early-expiration ("XFetch") to prevent thundering-herd misses under high concurrent load. Adapters that wish to opt in declare `implements StampedeProtectionInterface` and `use StampedeAwareTrait;`.

`StampedeProtectionInterface` (`contracts/src/Cache/StampedeProtectionInterface.php`) has one method, which `RedisCache` and `FileCache` implement with exactly this signature:

```php
/**
 * @template T of string|int|float|bool|array<array-key, string|int|float|bool|array|null>|null
 *
 * @param callable(): T $callback
 *
 * @return T
 */
public function compute(
    string $key,
    callable $callback,
    int $ttl,
    float $beta = Constant::DEFAULT_BETA,
): string|int|float|bool|array|null;
```

- **No lock.** XFetch spreads recomputation over time; it does not serialize it. On a miss, or when the early-recompute draw fires, every worker that sees it runs `$callback`, so it may run more than once at a time across workers: keep it free of side effects. The contract allows an implementation to lock (`An implementation MAY lock`); neither shipped adapter does.
- **Value types.** `$callback` returns a `string`, `int`, `float`, `bool`, `array` (of the same scalar types, nested arrays and `null`) or `null`; `compute()` returns the same type (`T`). Values follow the cache's JSON rule: a value JSON cannot encode is returned, and its entry is deleted.
- **`$ttl`** is in seconds. A `$ttl` of `0` or less returns the value and deletes the entry.
- **`$beta`** tunes early recomputation: `0.0` or less disables it, `1.0` (`Constant::DEFAULT_BETA`) is canonical XFetch, higher values recompute earlier.
- An exception thrown by `$callback` propagates and the entry stays as it was. `compute()` throws `InvalidCacheKeyExceptionInterface` for a key that breaks the PSR-16 rules and `CacheBackendUnavailableExceptionInterface` when the backend cannot be reached.

## Exceptions

All implement `Waffle\Commons\Contracts\Cache\Exception\CacheExceptionInterface`. The first two inherit from `Waffle\Commons\Cache\Exception\CacheException`:

- `CacheBackendUnavailableException` — implements `CacheBackendUnavailableExceptionInterface`. Raised when an adapter's backing store cannot be reached.
- `InvalidCacheKeyException` — implements `InvalidCacheKeyExceptionInterface` + PSR-16's `Psr\SimpleCache\InvalidArgumentException`. Raised by `KeyValidator`.
- `InvalidCacheConfigurationException` (*since `0.1.0-beta8`*) — extends PHP's `\InvalidArgumentException`, which `CacheFactory` threw before. Raised for an unknown adapter and for a Redis DSN that cannot be parsed.

## Readiness probe — `Waffle\Commons\Cache\Health\CacheHealthCheck`

*Added in `0.1.0-beta7` (OPS-01).* A `HealthCheckInterface` for `/readyz`: one `has()` on a fixed key
(`PROBE_KEY = 'waffle.health.probe'`) — a single read round trip, never a write. A Redis-backed cache that
cannot reach Redis throws, and the probe reports it down.

```php
final readonly class CacheHealthCheck implements HealthCheckInterface
{
    public const string PROBE_KEY = 'waffle.health.probe';

    public function __construct(
        private CacheInterface $cache,
        private string $name = 'cache',
        private bool $critical = false,
    ) {}
}
```

Not critical by default: an application that cannot serve without its cache says so (pass
`critical: true`, or list `cache` under `waffle.health.required`). The skeleton registers it only when
`waffle.cache.adapter` is `redis` — an in-memory cache would always answer "up". Give it the raw cache, not
the `MeteredCache` decorator, or every probe skews the hit ratio. See
[pipeline.md](pipeline.md#orchestrator-probes-ops-0102).

## Quick example

```php
use Waffle\Commons\Cache\Adapter\ArrayCache;
use Waffle\Commons\Cache\Pool\CachePool;
use Waffle\Commons\Cache\Factory\CacheFactory;
use Waffle\Commons\Contracts\Cache\Constant;

// PSR-16 directly
$psr16 = new ArrayCache(defaultTtl: 60);
$psr16->set('user:42', ['name' => 'Ada']);

// PSR-6 view over the same adapter
$pool = new CachePool($psr16);
$item = $pool->getItem('user:42');

// Factory wiring (the framework's preferred path)
$factory = new CacheFactory();
$redis = $factory->create(Constant::BACKEND_REDIS, [
    'dsn'         => 'redis://cache.internal:6379',
    'prefix'      => 'app',
    'default_ttl' => 3600,
]);
```
