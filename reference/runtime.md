# Runtime Reference (`waffle-commons/runtime`)

> **Release:** `0.1.0-beta8` &nbsp;|&nbsp; *Adds the dev-only orphaned-connection tracer (DIAG-03); `openProcess()` deprecated*

The application runner. `WaffleRuntime` owns the request loop under FrankenPHP worker mode and falls back to a single-shot execution outside it — under another SAPI, or FrankenPHP in classic mode.

## `WaffleRuntime` — exact signature

```php
namespace Waffle\Commons\Runtime;

use Waffle\Commons\Contracts\Core\KernelInterface;
use Waffle\Commons\Contracts\Http\GlobalsFactoryInterface;
use Waffle\Commons\Contracts\Http\ResponseEmitterInterface;
use Waffle\Commons\Contracts\Runtime\RuntimeInterface;
use Psr\Log\LoggerInterface;

final class WaffleRuntime implements RuntimeInterface
{
    public function __construct(
        GlobalsFactoryInterface $globalsFactory,   // required — wired by the app bootstrap
        ResponseEmitterInterface $emitter,         // required — wired by the app bootstrap
        ?LoggerInterface $logger = null,           // optional PSR-3 logger: reports every failure the runtime contains
    );

    public function loop(KernelInterface $kernel, int $maxRequests = 500): void;
}
```

The runtime contains **no concrete framework dependencies at all** — it depends only on `contracts` interfaces (`GlobalsFactoryInterface`, `ResponseEmitterInterface`, `KernelInterface`), so `runtime` requires only `waffle-commons/contracts`. The concrete `GlobalsFactory` / `ResponseEmitter` (from `http`) are injected by the application bootstrap.

> **STAB-01 (Beta-1):** the application-side `AppKernelFactory` no longer holds a `public static GlobalsFactory $globalsFactory` — that static persisted across worker requests and made cross-request contamination possible. The factory and emitter are instead **injected per process** at the bootstrap; the canonical call from `public/index.php` is `new WaffleRuntime(new GlobalsFactory(), new ResponseEmitter(), $logger)`.

## `loop()` semantics

1. **Boot once** — `$kernel->boot()->configure()` runs exactly once when the FrankenPHP worker starts.
2. **Iterate** — in worker mode, up to `$maxRequests` times (the loop serves one request before it reads the cap, so a cap below 1 still serves one), calls `frankenphp_handle_request($handler)` where `$handler`:
   - rebuilds a PSR-7 `ServerRequestInterface` from the (FrankenPHP-repopulated) superglobals via the injected `GlobalsFactoryInterface::createFromGlobals()`,
   - calls `$kernel->handle($request)`,
   - emits the response via the injected `ResponseEmitterInterface::emit()`,
   - under FrankenPHP, hands the response to the client with `frankenphp_finish_request()`, after a failed emit too
     (*`0.1.0-beta8`*): FrankenPHP otherwise sends a response only when the handler returns, so the client would wait
     for the post-response work,
   - runs `terminate()` when the kernel implements `TerminableInterface`: the deferred tasks of `waffle-commons/async`
     run here, after the client holds the response. Under another SAPI the response is complete only when the script
     ends, after `terminate()`.

   A malformed request is answered with a last-resort `400`; any other failure to build the request, and a kernel that throws, with a last-resort `500`. Neither propagates: see [Failure rules](#failure-rules).

   Outside worker mode (another SAPI, or FrankenPHP classic mode) it invokes `$handler` once and returns — see [Worker-mode detection](#worker-mode-detection).
3. **GC** — every 50 requests, `gc_collect_cycles()` is called to keep long-running worker memory bounded.
4. **Reset after every request** — the handler's `finally` calls `$kernel->reset()` and closes the request and response bodies, even when the request throws. Nothing request-scoped is deferred to worker shutdown (ΔM = 0).

### Failure rules

Pass the application's logger as the constructor's third argument: without one (`null`, the default), the failures below that the runtime contains leave no trace.

- **Boot.** A boot failure propagates and no request is served.
- **A malformed request.** When the factory throws `\InvalidArgumentException` (a method that is not a token, for example), the runtime answers `400` and logs a `notice` with the exception's class, file and line. The exception's message stays out of it: it can repeat what the client sent.
- **A server fault before or outside the error handler.** When the request cannot be built for any other reason, or when `$kernel->handle()` throws (a listener, a middleware outside the error handler), the runtime answers `500` and logs a `critical` entry with the exception.
- **Emit and `terminate()`.** Each has its own guard. A throw from `emit()` or from `terminate()` is caught and logged at `error`, and the worker keeps serving. `terminate()` therefore still runs after a failed emit.
- **`reset()`.** A failed `reset()` is not caught: it propagates and ends the worker, because state that could not be released must not reach the next request.

The contract is `RuntimeInterface::loop()` in `contracts`.

## Standard `public/index.php`

```php
<?php
declare(strict_types=1);

use Waffle\Commons\Http\Emitter\ResponseEmitter;
use Waffle\Commons\Http\Factory\GlobalsFactory;
use Waffle\Commons\Log\Channel\LogChannel;
use Waffle\Commons\Runtime\WaffleRuntime;
use App\Factory\AppKernelFactory;
use App\Factory\LoggerFactory;

require __DIR__ . '/../vendor/autoload.php';

define('APP_ROOT', dirname(__DIR__));

$kernel = AppKernelFactory::create(
    env: getenv('APP_ENV') ?: 'prod',
    debug: getenv('APP_DEBUG') === 'true',
);

// The app wires the concrete http factory + emitter into the agnostic runtime, and its logger: the
// only trace of a failure outside the error handler.
$runtime = new WaffleRuntime(new GlobalsFactory(), new ResponseEmitter(), LoggerFactory::create(LogChannel::CORE));
$runtime->loop($kernel, maxRequests: 500);
```

## Worker-mode detection

| Situation | What the runtime sees | Behaviour |
| :--- | :--- | :--- |
| Not FrankenPHP (CLI, tests) | `frankenphp_handle_request()` is undefined | the handler runs once |
| FrankenPHP worker, versions that export the flag (1.12.7) | `FRANKENPHP_WORKER=1` in the process environment (`getenv()`) | worker loop |
| FrankenPHP worker, versions that do not (measured: 1.12.2) | no flag | the first `frankenphp_handle_request()` call serves a request, which confirms worker mode; the loop carries on |
| FrankenPHP classic mode | no flag | the first call throws a `RuntimeException` ("called while not in worker mode") **before** touching the handler; the runtime then serves the current request once |

Without the flag, FrankenPHP itself settles the mode, so no superglobal is read to decide it. A `RuntimeException` thrown by the handler during that first call propagates instead of being mistaken for classic mode, and a `false` from the first call is a worker shutdown: nothing is served.

The runtime intentionally uses **unqualified** `function_exists`, `getenv` and `frankenphp_handle_request` calls so namespace-level test shims can override them. The relevant test (`tests/src/WaffleRuntimeWorkerModeTest.php`) is listed in `mago.toml [guard].excludes` for that reason.

## Worker-mode safety contract

A kernel passed to `WaffleRuntime::loop()` must:

- Be **idempotently bootable** (`boot()` and `configure()` short-circuit on subsequent calls).
- Implement `reset()` to clear request-scoped state without re-booting.
- Hold **no per-request mutable state** on the kernel object itself (use the container or request attributes for that).

The framework's `Waffle\Abstract\AbstractKernel` satisfies all three.

## Orphaned-connection tracer — `ConnectionTracker` (DIAG-03)

A **dev-only** diagnostic that flags connections opened during a request but never released by the time the middleware stack unwinds. It implements `Waffle\Commons\Contracts\Data\Connection\ConnectionTrackerInterface` (which `extends ResettableInterface`) and is request-scoped — `reset()` clears its registry on every worker loop.

```php
namespace Waffle\Commons\Runtime\Trace; // runtime/src/Trace/ConnectionTracker.php

final class ConnectionTracker implements ConnectionTrackerInterface, ResettableInterface
{
    public function trackOpen(string $id, ConnectionKind $kind): void;
    public function trackClose(string $id): void;
    /** @return list<array{id: string, kind: ConnectionKind}> */
    public function openConnections(): array;
    public function reset(): void; // clears the registry between requests
}
```

The tracker is wired **only in development** (the app factory passes `null` in prod, so every `?->` hook is a no-op at zero cost). Connection owners report into it — `data`'s `PDOConnectionPool` (`ConnectionKind::Pdo`), `cache`'s `RedisCache` (`ConnectionKind::Redis`), and `http`'s `Stream` (`ConnectionKind::Stream`). `waffle`'s `OrphanedConnectionListener` reads `openConnections()` on `TerminateEvent`, emitting a PSR-3 `warning` for a still-open pooled PDO connection (a real leak) and an `info` for the persistent Redis client / in-memory streams.

> The class lists `implements ConnectionTrackerInterface, ResettableInterface` **directly** — `wfl igor` does a shallow scan, so inheriting `ResettableInterface` only transitively through the tracker interface would not satisfy the worker-safety gate.

## Memory-neutrality gate — Igor-PHP (`ΔM = 0`)

The worker-mode safety contract above is enforced **statically** by **Igor-PHP**, an
ultra-fast Go linter purpose-built for FrankenPHP worker mode. It is Waffle's primary
memory-neutrality gate: it parses the AST (it never executes the code) and rejects the
patterns that break the `ΔM = 0` invariant before they reach a resident worker.

**What it catches**

- **Persistent state mutation** — `static::$prop`, `$this->items[] = …` and similar
  writes that accumulate in RAM across requests.
- **Incomplete reset** — a service that implements
  `Waffle\Commons\Contracts\Service\ResettableInterface` but leaves a mutable property
  unset in `reset()`, leaking state from request *N* into request *N+1*.
- **Dangerous global access** — superglobals (`$_GET`, `$_SERVER`, …), `exit`/`die`,
  and ambient mutations such as `date_default_timezone_set()` that poison the process
  (forbidden by the statelessness mandate).

> **Symfony note:** Igor's automatic container-service audit targets Symfony projects.
> Waffle is not Symfony, so that auto-discovery does not apply; Igor still performs its
> framework-agnostic static mutation / reset / global-access analysis on our source.

**Install.** `composer install` is enough: `igor-php/igor-php` is a development dependency. That package only
downloads the linter's binary on first use, without checking it, so `composer igor` runs
`scripts/igor-pinned.sh` instead: it fetches the pinned release once, checks its archive against the SHA-256 the
script holds, and runs the archive's own binary.

**Run before pushing** — mandatory for any change to memory-sensitive components
(`runtime`, `container`, `pipeline`):

```bash
docker exec -it -w /waffle-commons/runtime waffle-dev composer igor
# or, from the component root inside the container, with explicit pass/fail messages:
./bin/run-igor.sh
```

**Zero baselines.** Per the Mago Purge Protocol, Igor findings are fixed, not
suppressed — do **not** commit an Igor baseline. Configuration lives in
`runtime/igor.json`; the full set-up and violation-resolution guide is
`runtime/igor_local_setup.md`.

## `igor:audit` execution engine

The audit is also exposed from the application console as **`igor:audit`** (the thin
`Waffle\Commons\Console\Command\MemoryAuditCommand`). Per the "every component depends
only on `waffle-commons/contracts`" rule, the command depends on the contract
`Waffle\Commons\Contracts\Runtime\AuditRunnerInterface`, while the OS-level execution
lives here in `runtime` — exactly as `db:migrate` consumes `MigrationRunnerInterface`
with the concrete in `data`.

```php
namespace Waffle\Commons\Contracts\Runtime; // contracts/src/Runtime/AuditRunnerInterface.php

interface AuditRunnerInterface
{
    /**
     * @param list<string> $arguments               flags forwarded to the script (e.g. ['--local'])
     * @param Closure(string $line, bool $isError): void $onLine
     */
    public function run(string $scriptPath, string $workingDirectory, array $arguments, Closure $onLine): int;
}
```

The concrete adapter runs the script with `proc_open` (no shell — argv array form, so
none of the lint-banned `exec`/`system`/`shell_exec`/`passthru` helpers are touched) and
streams stdout/stderr line-by-line as the audit runs:

```php
namespace Waffle\Commons\Runtime\Audit; // runtime/src/Audit/ProcessAuditRunner.php

readonly class ProcessAuditRunner implements AuditRunnerInterface
{
    public const int READ_CHUNK = 8192;          // typed class constants
    public const int SELECT_TIMEOUT_US = 200_000;
    public const int EXIT_CANNOT_EXECUTE = 127;
    public const int EXIT_TIMED_OUT = 124;
    public const int DEFAULT_TIMEOUT_SECONDS = 900;

    /** @throws ValidationException When $timeoutSeconds is below 1. */
    public function __construct(
        private int $timeoutSeconds = self::DEFAULT_TIMEOUT_SECONDS,
    ) {}

    // run(): startProcess() (proc_open) + non-blocking stream_select line streaming, stopped at the deadline

    /** Spawns the child; null, with every opened resource released, when it or a pipe cannot be opened. */
    protected function startProcess(array $command, string $workingDirectory): ?AuditProcess;

    /** @return array<int, array{0: string, 1: string}> The child's stdio descriptors. */
    protected function descriptors(): array;

    /** @deprecated since 0.1.0-beta8, removed in 1.0.0-RC1: override startProcess() instead. */
    protected function openProcess(array $command, array $descriptors, array &$pipes, string $workingDirectory);
}
```

The class is not `final` only so tests can override its two seams, `startProcess()` and `descriptors()`.
`openProcess()` is **deprecated since `0.1.0-beta8`** and removed in `1.0.0-RC1`: PHP cannot declare its
`resource|false` return type, and the runner no longer calls it — `startProcess()` calls `proc_open()` itself
and returns a typed `AuditProcess`. A subclass that overrides `openProcess()` is therefore no longer consulted;
override `startProcess()` instead. A run that outlives `$timeoutSeconds` is stopped and reports
`EXIT_TIMED_OUT` (`124`).

The argv is modelled by a hooked value object showcasing the PHP 8.5 baseline — a typed
class constant, a validating `set` property hook (throws a domain `ValidationException`),
and asymmetric visibility (`public private(set)`). A class with a writable hook cannot be
`readonly`, so it is a `final class`:

```php
namespace Waffle\Commons\Runtime\Audit; // runtime/src/Audit/IgorAuditConfig.php

final class IgorAuditConfig
{
    public const string SHELL = 'bash';

    public string $scriptPath {
        set(string $value) {
            $trimmed = mb_trim($value);
            if ($trimmed === '') {
                throw new ValidationException('The audit script path must not be empty.', 'scriptPath');
            }
            $this->scriptPath = $trimmed;
        }
    }

    public private(set) array $arguments; // list<string>, publicly read-only

    /** @return list<string> [SHELL, scriptPath, ...arguments] */
    public function toCommand(): array;
}
```

The application wires it in `bin/waffle`:
`$app->add(new MemoryAuditCommand(new ProcessAuditRunner(), $repoRoot, $insideContainer));`.
The monorepo-wide script itself is the root `igor.sh`, also runnable as `wfl igor` — see
the devops how-to [Run checks across components](https://github.com/waffle-commons/monorepo/blob/main/docs/how-to/run-checks-across-components.md#the-memory-neutrality-gate-igor-php).
