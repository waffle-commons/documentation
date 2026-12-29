# Connection Pool Reference (`waffle-commons/data`)

> **Release:** `0.1.0-beta8` &nbsp;|&nbsp; *Memory-resident DB pooling — DBAL-01/DBAL-02 (AXE4), an RFC-022 extension*
> **Requires:** PHP 8.5.14+, `ext-pdo`. The Redis pool additionally suggests `ext-redis` (injected, never hard-required). Depends only on `waffle-commons/contracts` and `waffle-commons/utils`.

The authoritative API listing for memory-resident connection pooling: the backend-neutral pool contracts, the two shipped pools (`PDOConnectionPool`, `RedisConnectionPool`), the lease handles they dispense, and the failsafe `TransactionIsolationMiddleware`. For the design reasoning (heal-on-lease, reset-rolls-back, connection affinity) see [Explanation: Memory-Resident Connection Pooling](../explanation/connection-pooling.md); the pool also appears in the broader [data reference](data.md).

## Contracts (`Waffle\Commons\Contracts\Data\Connection`)

### `ConnectionPoolInterface`

Backend-neutral pool. Leases a `ConnectionInterface` and reclaims it on release.

```php
public function acquire(): ConnectionInterface;            // ping-before-dispense; reconnects transparently
public function release(ConnectionInterface $connection): void; // return to idle (fail-soft on a foreign lease)
public function reset(): void;                             // from ResettableInterface: borrowed leases back to idle, open transaction rolled back, request scope ended
```

`ConnectionPoolInterface extends Waffle\Commons\Contracts\Service\ResettableInterface`, so every pool carries `reset()` and the kernel recycles handles between worker requests. `acquire()` throws a `Waffle\Commons\Contracts\Data\Exception\DatabaseExceptionInterface` when no healthy connection can be established.

### `RelationalConnectionPoolInterface extends ConnectionPoolInterface`

Narrows the lease to a typed `PdoConnectionInterface` (covariant return, legal in PHP 8.5) and adds request-scoped affinity for the transaction middleware:

```php
#[\Override]
public function acquire(): PdoConnectionInterface;         // SAME pinned lease while a scope is open
public function beginRequestScope(): PdoConnectionInterface; // pin one connection; idempotent within a scope
public function endRequestScope(): void;                   // unpin + return to idle (no-op when no scope open)
```

### `RedisConnectionPoolInterface extends ConnectionPoolInterface`

Narrows the lease to a typed `RedisConnectionInterface`:

```php
#[\Override]
public function acquire(): RedisConnectionInterface;
```

### Lease handles

A lease is a thin, immutable view over an underlying driver handle. `ConnectionInterface`:

```php
public function isAlive(): bool;         // liveness probe; false ⇒ pool culls + re-establishes; MUST NOT throw
```

`ConnectionInterface` has a single method: a lease no longer exposes `kind()` or `id()`. The pools key their handles by the underlying handle's `spl_object_id()` internally.

- `PdoConnectionInterface extends ConnectionInterface` adds `public function pdo(): PDO;` — the single typed escape hatch to the live, exception-error-mode handle. The `PDO` import is confined to this one file so the contracts perimeter is preserved.
- `RedisConnectionInterface extends ConnectionInterface` adds `public function client(): object;` — typed `object` so `ext-redis` (`\Redis`/`\Relay`) stays out of the contracts perimeter.

### Enums & diagnostics

- `ConnectionKind: string` — `Pdo 'pdo'`, `Redis 'redis'`, `Stream 'stream'`. Labels a handle for the orphaned-connection tracer (the pools pass it to `trackOpen()`; it is not a method of the lease).
- `ConnectionTrackerInterface extends ResettableInterface` — the optional DIAG-03 dev-only ledger. `trackOpen(string $id, ConnectionKind $kind): void`, `trackClose(string $id): void`, `openConnections(): array` (`list<array{id: string, kind: ConnectionKind}>`). Production omits the tracker entirely (zero overhead).

## Relational pool — `Waffle\Commons\Data\Connection\PDOConnectionPool`

`final` implementation of `RelationalConnectionPoolInterface` and `ResettableInterface`.

```php
public function __construct(
    Closure $factory,                              // (): PDO — produces a freshly connected handle
    int $maxConnections = 8,                        // hard ceiling on simultaneously borrowed connections
    string $pingQuery = 'SELECT 1',                 // non-empty liveness probe run before dispensing
    ?ConnectionTrackerInterface $tracker = null,    // DIAG-03 tracer; null ⇒ no tracing, zero overhead
    int $pingFreshnessMs = 0,                       // CARRY-01: no probe within this many ms of a proof of life
);

public function acquire(): PdoConnectionInterface;             // ping-before-dispense; reconnects transparently
public function beginRequestScope(): PdoConnectionInterface;   // pin one lease for the request (DBAL-01)
public function endRequestScope(): void;                       // unpin + release the pinned lease
public function release(ConnectionInterface $connection): void; // return to idle (idempotent, fail-soft)
public function prepare(PdoConnectionInterface $connection, string $sql): PDOStatement; // cached prepared statement
public function reset(): void;                                  // worker reset: rollback stragglers, recycle, clear cache
public function idleCount(): int;
public function activeCount(): int;
```

- **Ping-before-dispense** — every idle handle is probed with `pingQuery` before it leaves the pool (`PDO::query()` then `closeCursor()`); a dropped socket is discarded and a fresh handle is created via `$factory`. The pool forces `PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION` on every connection it creates, so the probe and every query throw `PDOException` rather than failing silently.
- **Ping freshness window** — *added in `0.1.0-beta7` (CARRY-01).* With `pingFreshnessMs` above `0`, a connection proven alive less than that many milliseconds ago — it connected, or it answered the probe — leaves without the probe; an older one is probed, and replaced if dead, as above. Only a proof counts: a handle coming back from a lease is not re-stamped, because the pool never sees the caller's errors. The cost: when the database drops its connections, a connection proven alive just before can fail leases for up to the window, until its proof is old enough for the probe to catch it. A connection left inside a transaction never leaves, inside the window or not, and the pool opens a new one: `reset()` already tried the rollback, so it failed, as it does on a connection dropped mid-transaction (*`0.1.0-beta8`*). Under PostgreSQL the probe is two round trips (pdo_pgsql prepares `PDO::query()`), half of a pooled read's database work. `0`, the default, probes every dispense; the skeleton passes 500 ms. The measurement behind it: `data/benchmarks/CARRY-01-GATE-RESULT.md` in the data repository.
- **`beginRequestScope()` / `endRequestScope()`** — pin one connection so every `acquire()` during the request returns the *same* lease (and `release()` of it is a no-op until `endRequestScope()`); idempotent within a scope. This is what makes `TransactionIsolationMiddleware`'s single transaction enclose all downstream repository writes.
- **`reset()`** — the FrankenPHP worker hook: drops the pinned affinity, returns borrowed handles to the idle set, **rolls back any open transaction** (`inTransaction()` → `rollBack()`), and clears the per-connection prepared-statement cache. Sockets stay open so the next request reuses warm connections.
- **`release()`** is fail-soft and idempotent: a lease minted by another pool/kind, or whose handle this pool never issued (DBAL-03), is silently ignored; re-keying on `spl_object_id()` means releasing the same handle twice is a no-op rather than a duplicate idle entry.
- **`prepare()`** caches the compiled `PDOStatement` per `(connection, SQL)`; repeated calls return the same handle, and the cache is wiped on `reset()` so it never crosses a request boundary.
- **Engine note:** Oracle has no table-less `SELECT`, so pass `pingQuery: 'SELECT 1 FROM DUAL'` when pooling `oci` connections (the skeleton/workspace `AppKernelFactory::buildConnectionPool()` does this automatically).

A pool exhaustion (`activeCount() == maxConnections` with no idle handle), a `maxConnections` below `1`, a negative `pingFreshnessMs`, or a failed connection/prepare raises a `Waffle\Commons\Data\Exception\DatabaseException` (`DatabaseExceptionInterface`).

## Redis pool — `Waffle\Commons\Data\Connection\RedisConnectionPool`

`final` implementation of `RedisConnectionPoolInterface` and `ResettableInterface`. The key-value counterpart to `PDOConnectionPool`; the client is typed `object` throughout so the component never assumes `ext-redis` — the concrete client, its `PING`, and its reset are injected as closures.

```php
public function __construct(
    Closure $factory,                              // (): object — produces a freshly connected client
    Closure $healthCheck,                           // (object): bool — liveness probe (PING); true ⇒ live
    int $maxConnections = 8,                        // hard ceiling on borrowed clients
    ?Closure $onReset = null,                        // (object): void — per-handle reset on reset() (e.g. DISCARD/UNWATCH)
    ?ConnectionTrackerInterface $tracker = null,    // DIAG-03 tracer
);

public function acquire(): RedisConnectionInterface; // heal-on-lease
public function release(ConnectionInterface $connection): void;
public function reset(): void;                        // recycle handles + run onReset hook per idle client
public function idleCount(): int;
public function activeCount(): int;
```

- **Heal-on-lease** — an idle client is probed via `$healthCheck` (a `PING`) before dispensing; a dropped client is discarded, and this lease opens a new one. One lease runs one probe at most, since the probe of a dead client can last a whole socket timeout.
- **`reset()`** returns borrowed handles to the idle set and, when `onReset` is wired, runs it on each idle client (a `DISCARD`/`UNWATCH`) so an open `MULTI`/`WATCH` never bleeds into the next request. A throwing `onReset` is swallowed (it runs inside `Container::reset()` and must never escape); the broken client is reaped by the next heal-on-lease probe.
- `release()`, `idleCount()`, `activeCount()`, exhaustion, and the `maxConnections < 1` guard behave exactly as on `PDOConnectionPool`.

## Lease implementations (`Waffle\Commons\Data\Connection`)

`final readonly` views minted by the pools; the pools identify them by the underlying handle's `spl_object_id()`.

- **`PdoConnection`** — `__construct(PDO $pdo, string $pingQuery = 'SELECT 1')`. `pdo(): PDO`, `isAlive(): bool` (runs `pingQuery`, then `closeCursor()`; any failure reads as dead, it never throws).
- **`RedisConnection`** — `__construct(object $client, Closure $healthCheck)`. `client(): object`, `isAlive(): bool` (only `true` from `$healthCheck` proves the client alive; a check that throws reads as dead).

## Failsafe transaction middleware — `Waffle\Commons\Data\Middleware\TransactionIsolationMiddleware`

`final readonly` PSR-15 `MiddlewareInterface` (DBAL-02). Wraps every write request in one transaction borrowed from the relational pool.

```php
public function __construct(
    RelationalConnectionPoolInterface $pool,
    ?array $writeMethods = null,   // list<string>; defaults to ['POST', 'PUT', 'PATCH', 'DELETE']
);

#[\Override]
public function process(ServerRequestInterface $request, RequestHandlerInterface $handler): ResponseInterface;
```

- Non-write verbs pass straight through to `$handler->handle()`.
- For a write verb: `beginRequestScope()` pins one connection (DBAL-01), `beginTransaction()`, run the handler, then `commit()` when the handler returns a response, whatever its status.
- On **any** uncaught `Throwable`: roll back quietly (`inTransaction()` → `rollBack()`, swallowing a `PDOException` from an already-severed connection) and **rethrow the original error** unchanged.
- A `finally` calls `endRequestScope()`, unpinning and returning the handle every time.
- **Pipeline ordering:** place this INSIDE the error handler (after Security, before the Dispatcher) so a thrown exception unwinds through the middleware — which rolls back and rethrows — before the error handler renders it. Only an exception rolls back: a controller that catches its own failure and returns a response, a `4xx` or a `5xx` included, commits what it had written, by design.
- **Default write methods:** the `DEFAULT_WRITE_METHODS` constant is `['POST', 'PUT', 'PATCH', 'DELETE']`; pass a custom `$writeMethods` list to widen or narrow it. Methods are compared case-insensitively (`strtoupper`).

## Worker-safety contract

`PDOConnectionPool` and `RedisConnectionPool` are the only stateful objects in the relational/key-value path, and their state is explicitly recyclable via `reset()`. The lease handles and the middleware are stateless/immutable (`final readonly`) — the only transactional state lives on the pooled connection, which `reset()` rolls back if the middleware's `finally` was ever skipped. The kernel calls `reset()` between worker iterations, so no per-request state (pinned lease, open transaction, prepared-statement cache, `MULTI`/`WATCH`) leaks across the FrankenPHP worker boundary, and the `igor-php` worker-mode audit reports no dangerous state (0 KO).

## Wiring (skeleton / workspace)

The template `AppKernelFactory` builds the pool from `waffle.database.*` and registers it under all three relational pool ids, then adds the middleware:

```php
$pool = AppKernelFactory::buildConnectionPool($config); // PDOConnectionPool, pingQuery adapted per engine
$container->set(ConnectionPoolInterface::class, $pool);
$container->set(RelationalConnectionPoolInterface::class, $pool);
$container->set(PDOConnectionPool::class, $pool);

// inside the error handler, before the dispatcher:
$stack->add(new TransactionIsolationMiddleware($pool));
```

The size comes from `waffle.database.pool_size` (`DB_POOL_SIZE`, `8` by default) and the freshness window from `waffle.database.ping_freshness_ms` (`500`); the timeouts of the same block are in [Every configuration key](configuration-keys.md). See [How to: Configure Connection Pooling](../how-to/configure-connection-pooling.md) for the end-to-end recipe.

***

> *Verified for Waffle Framework 0.1.0-beta8 running on PHP 8.5.14+.*
