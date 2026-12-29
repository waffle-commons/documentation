# Console Reference (`waffle-commons/console`)

> **Release:** `0.1.0-beta8` &nbsp;|&nbsp; *Usage errors exit 64; the makers throw the component's own exceptions*

A minimalist, zero-magic CLI runtime (RFC-012). Commands are registered **explicitly** at boot — no auto-discovery — and resolve their dependencies through constructor injection.

## `ConsoleApplication` — exact signature

```php
namespace Waffle\Commons\Console;

final class ConsoleApplication implements ConsoleApplicationInterface
{
    public function __construct(
        private readonly string $name = Constant::DEFAULT_APP_NAME,
        private readonly string $version = '0.0.0',
        private readonly OutputInterface $output = new StreamOutput(),
        ?array $argv = null, // null → reads $_SERVER['argv']
    ) { /* … */ }

    public function getName(): string;
    public function getVersion(): string;
    public function add(CommandInterface $command): void;
    public function has(string $name): bool;
    public function find(string $name): CommandInterface; // throws CommandNotFoundException
    public function all(): array;
    public function run(): int; // returns ExitCode::*->value
}
```

## Built-in commands

| Class | Command name | Purpose |
| :--- | :--- | :--- |
| `Waffle\Commons\Console\Command\CacheClearCommand` | `cache:clear` | Flushes the configured `CacheInterface` backend. |
| `Waffle\Commons\Console\Command\RouteListCommand` | `route:list` | Renders the compiled route table. |
| `Waffle\Commons\Console\Command\SecurityAuditCommand` | `security:audit` | Walks every registered route and prints its `#[Voter]` / CSRF coverage; exits `1` when a route is not covered. |
| `Waffle\Commons\Console\Command\SensitiveComparisonAuditCommand` | `security:compare-audit` | *Added in Beta-4 (SEC-03).* Scans source (via `SensitiveComparisonScanner`, a `token_get_all` pass that returns one `Audit\SensitiveComparison` per hit: file, line, operator, snippet) for naive `===`/`!==` on secret/token/HMAC/signature operands that must use `hash_equals()`; exits `1` on findings. Also exposed monorepo-wide as `wfl compare-audit`. |
| `Waffle\Commons\Console\Command\MigrateCommand` | `db:migrate` | Applies pending SQL migrations through `waffle-commons/data`'s `MigrationRunnerInterface`, prints applied versions, then resets the connection pool. See [data.md](data.md) and [How to: Database Migrations](../how-to/database-migrations.md). |
| `Waffle\Commons\Console\Command\MigrationStatusCommand` | `db:status` | *Added in `0.1.0-beta7` (OPS-03).* Lists every version found on disk or in the migration log — `applied`, `pending` or `missing` — with its application time and whether it has a down script, then a count per status. Never runs a migration script. See [§ Migration commands](#migration-commands). |
| `Waffle\Commons\Console\Command\MigrationRollbackCommand` | `db:rollback` | *Added in `0.1.0-beta7` (OPS-03).* `db:rollback [--steps=N]` reverts the N most recent versions (1 by default), highest first, through their `.down.sql` scripts; the runner checks every target before it reverts any. See [§ Migration commands](#migration-commands). |
| `Waffle\Commons\Console\Command\MemoryAuditCommand` | `igor:audit` | Streams the monorepo-wide Igor memory-leak & state-mutation audit (`igor.sh`). Thin command depending only on `Waffle\Commons\Contracts\Runtime\AuditRunnerInterface`; the `proc_open` engine lives in `waffle-commons/runtime`. Distinct from `security:audit` (which audits ABAC/CSRF). See [§ `igor:audit`](#igoraudit) below. |
| `Waffle\Commons\Console\Command\ContainerCompileCommand` | `container:compile` | *Added in Beta-5 (AOT-01, RFC-019); **deprecated since `0.1.0-beta8`, removed in `1.0.0-RC1`**.* Writes a compiled container that saved nothing under the kernel. See [§ below](#containercompile-and-routecompile-deprecated). |
| `Waffle\Commons\Console\Command\RouteCompileCommand` | `route:compile` | *Added in Beta-5 (AOT-02, RFC-019); **deprecated since `0.1.0-beta8`, removed in `1.0.0-RC1`**.* Exports the routes to a PHP file that no framework code loads. See [§ below](#containercompile-and-routecompile-deprecated). |
| `Waffle\Commons\Console\Command\DataWarmupCommand` | `data:warmup` | *Added in Beta-3.* Invokes every registered `Waffle\Commons\Contracts\Data\Warmup\DataWarmerInterface`: compiled artifacts (parameterised SQL from SQR trees, routing tables, …) are serialised into PHP cache files and primed into OPcache shared memory, removing compilation and disk I/O from the first live request. Idempotent and strictly CLI-side; applications wire their warmers (e.g. `data`'s `QueryWarmer`) in `bin/waffle`. See [data.md → Warmup](data.md#warmup--wafflecommonsdatawarmupquerywarmer). |

All commands extend `Waffle\Commons\Console\Command\AbstractCommand` which provides shared helpers. `MigrateCommand`, `MigrationStatusCommand`, `MigrationRollbackCommand` and `DataWarmupCommand` depend only on contracts interfaces (`MigrationRunnerInterface` + `ResettableInterface`, `DataWarmerInterface`); the concrete services from `waffle-commons/data` are injected by the application's `bin/waffle`.

## Migration commands

*`db:status`, `db:rollback` and `make:migration` added in `0.1.0-beta7` (OPS-03).* The three `db:` commands share one constructor shape — the runner and the pool, both as contracts — and reset the pool in a `finally` block, so the borrowed connection returns to the idle set whatever the outcome:

```php
final readonly class MigrationRollbackCommand extends AbstractCommand // MigrateCommand, MigrationStatusCommand alike
{
    public function __construct(
        private MigrationRunnerInterface $runner, // waffle-commons/contracts
        private ResettableInterface $pool,        // the connection pool, reset on the way out
    ) {}
}
```

`final readonly class` makes every promoted property immutable, so the command holds no state between invocations; each one carries the class-level `#[WorkerSafe(scope: 'cli')]` marker of the one-shot CLI commands.

| Command | Exit `0` | Exit `1` (`FAILURE`) | Exit `64` (`USAGE`) |
| :--- | :--- | :--- | :--- |
| `db:migrate` | applied, or already up to date | a migration failed (rolled back, run aborted) | — |
| `db:status` | listed, including an empty project | the migration log cannot be read | — |
| `db:rollback [--steps=N]` | reverted, or nothing applied | a targeted version cannot be reverted, or its down script failed | `--steps` is not a whole number of at least 1 |

`make:migration` is a maker (see below); the end-to-end workflow is in [How to: Database Migrations](../how-to/database-migrations.md).

## Waffle Maker commands (RFC-020)

Scaffolding generators under `Waffle\Commons\Console\Maker\Command\…`, one class per command: `MakeControllerCommand`, `MakeDtoCommand`, `MakeEntityCommand`, `MakeRepositoryCommand`, `MakeMiddlewareCommand`, `MakeVoterCommand`, `MakeCommandCommand`, `MakeHttpClientCommand`, `MakeEventPairCommand` and `MakeMigrationCommand`. They share three helpers: `Maker\TemplateRenderer` fills a template and keeps its indentation, `Maker\Generator\PropertyHookGenerator` turns `field:type` arguments into validated properties, and `Maker\Psr4Roots` finds the namespace of a directory in `composer.json`. Every maker extends `AbstractMakerCommand` (PSR-4 namespace discovery from the nearest `composer.json`, atomic file writes, refuses to overwrite without `--force`/`-f`, `--target=DIR` to override the destination — otherwise `src/<Subfolder>` of the current package). Inputs are hardened: every CLI-derived class name / field name is validated as a PHP identifier (`assertValidIdentifier()` — an invalid name throws the component's own `Waffle\Commons\Console\Exception\InvalidArgumentException`, so the run exits `64`; any other maker failure throws `ConsoleException`, *since `0.1.0-beta8`*), and every generated PHP file is linted with `php -l` before it is placed at its final path:

| Command | Generates |
| :--- | :--- |
| `make:controller` | An immutable controller extending `BaseController`, with `#[Route]` on the class and on its `index()` action (`--route=`, `--priority=`). `BlogPostController` names its routes `blog_post_…`. The action answers 403 until it declares who may call it, with `#[Voter]` or `#[PublicAccess]`. |
| `make:dto` | A `final` DTO with promoted properties + PHP 8.5 validation `set` hooks (`field:type` positionals; a field given without a type is a `string`, and `mixed` is refused as a usage error — the same rules apply to `make:entity`). |
| `make:entity` | *Added in Beta-3.* An immutable RFC-022 persistence entity with property-hook validation — the shape `PropertyHookHydrator` hydrates into (`field:type` positionals). |
| `make:repository` | *Added in Beta-3.* A stateless repository composing the worker-safe `SQLRepository` **plus** its `DataMapperInterface` mapper pair. It takes the relational pool, and compiles for the dialect its `DIALECT` constant names: MySQL as written, so set it to your database's (`--table=`, `--identity=`, `field:type` positionals; entity expected in the sibling `Entity` namespace — scaffold it first with `make:entity`). |
| `make:middleware` | A PSR-15 middleware. |
| `make:voter` | An ABAC security voter (fail-closed: `decide()` returns `false` by default). |
| `make:command` | A console command class (`--command-name=`). |
| `make:http-client` | A wrapper around the injected PSR-18 client, which holds the SSRF guard, the timeouts and the retries (`--base-uri=`). |
| `make:event-pair` | A coordinated PSR-14 event (`…Event extends AbstractStoppableEvent`) + `#[AsEventListener]` listener pair. |
| `make:migration` | *Added in `0.1.0-beta7` (OPS-03).* `make:migration <Name> [--target=<migrations directory>]` writes `Version<YYYYMMDD><NN>_<Name>.sql` and its `.down.sql`, both comments only (the runner refuses a script without a statement, so an unedited file is never logged). The date comes from the injected PSR-20 clock; `NN` is the day's next free number, `01` to `99`. Unlike the other makers it writes into the migrations directory, not `src/`: `public function __construct(private ClockInterface $clock, private string $migrationsPath = 'migrations')`, a relative path resolving against the working directory as the runner resolves it. SQL is not PHP, so it is written through `writeTextFile()` — the same atomic write, without the `php -l` check. |

`AbstractMakerCommand::bindArgumentNames(InputInterface $input, array $names): InputInterface` returns the bound copy (it calls `withArgumentNames()`) and binds any input, not only an `ArgvInput`. A maker reads its arguments from the input it returns: a custom maker that ignored the result now reads `null` for each argument (or the default it passes to `getArgument()`).

## `container:compile` and `route:compile` (deprecated)

Both are deprecated since `0.1.0-beta8` and removed in `1.0.0-RC1`, with `Compiler\ContainerCompiler` and `Exception\CompilerException`. They still work: each run writes a deprecation line on the error output, then its file. Take them out of your build ([How to: Enable AOT](../how-to/enable-aot.md#4-leave-the-compiled-container)); [aot.md](aot.md#deprecated-the-compiled-container-and-the-route-export) lists what goes with them and what they do until then.

## `igor:audit`

`MemoryAuditCommand` streams the monorepo-wide Igor audit (`igor.sh`). It is **thin by design**: it depends only on `Waffle\Commons\Contracts\Runtime\AuditRunnerInterface` (plus Input/Output), so `console` gains no dependency edge — the `proc_open` engine (`ProcessAuditRunner`) and its hooked-DTO config (`IgorAuditConfig`) live in `waffle-commons/runtime`, injected by the application's `bin/waffle`. This mirrors how `db:migrate` consumes `MigrationRunnerInterface`.

```php
final readonly class MemoryAuditCommand extends AbstractCommand
{
    public const string NAME = 'igor:audit'; // typed class constant

    public function __construct(
        private AuditRunnerInterface $runner,   // waffle-commons/contracts
        private string $projectRoot,            // directory holding igor.sh
        private bool $localByDefault = false,   // set by bin/waffle when inside the container
    ) {}

    // execute(): SUCCESS (0) audit passed · FAILURE (1) dangerous state · NO_INPUT (66) script missing
}
```

The concrete adapter, its typed constants, and the PHP 8.5 hooked `IgorAuditConfig` are documented with the engine in [runtime.md → `igor:audit` execution engine](runtime.md#igoraudit-execution-engine).

## I/O

| Class | Role |
| :--- | :--- |
| `Waffle\Commons\Console\Input\ArgvInput` | `InputInterface` implementation parsing `argv` (positional + named options). `getOptions()` is typed `array<string, string\|true>`: a bare flag is `true`, never `false`. |
| `Waffle\Commons\Console\Output\StreamOutput` | Default `OutputInterface` writing to `STDOUT` / `STDERR`. |
| `Waffle\Commons\Console\Output\NullOutput` | Silent `OutputInterface` for tests and quiet runs. |

### `withArgumentNames()`

`InputInterface::withArgumentNames(array $names): static` (`list<non-empty-string> $names`, added in 0.1.0-beta8) returns a copy whose positional values are bound, in order, to `$names`; the input itself never changes. A new call replaces any earlier binding, and positional values beyond `$names` stay unbound, reachable through `getRawArguments()` only. A class that implements `InputInterface` itself must add the method; `ArgvInput` does. `ArgvInput::bindArgumentNames()`, which mutates the input in place, is deprecated since 0.1.0-beta8, removed in 1.0.0-RC1: use `withArgumentNames()`.

## Verbosity flags

`run()` interprets the following before dispatching to a command, via `OutputInterface::setVerbosity(Verbosity)`:

- `--quiet` → `Verbosity::QUIET`
- (default) → `Verbosity::NORMAL`
- `-v` / `--verbose` → `Verbosity::VERBOSE`
- `-vv` / `--very-verbose` → `Verbosity::VERY_VERBOSE`
- `-vvv` / `--debug` → `Verbosity::DEBUG`

## Exit codes

From `Waffle\Commons\Contracts\Console\Enum\ExitCode` (`enum ExitCode: int`, mirroring BSD `sysexits(3)`):

- `SUCCESS = 0`
- `FAILURE = 1`
- `USAGE = 64`
- `DATA_ERR = 65`
- `NO_INPUT = 66`
- `NO_PERM = 77`
- `CONFIG = 78`

`SUCCESS` (0) is the one success status; the enum has no `isSuccess()` / `isFailure()` (removed in 0.1.0-beta8). `run()` returns `USAGE` when invoked with no command name (and prints the help listing), `SUCCESS` on a successful command, `USAGE` for an unknown command name at dispatch (`help <command>` included; the message is written to stderr as `[error] <message>`), `USAGE` when a command throws a `Waffle\Commons\Contracts\Console\Exception\InvalidArgumentExceptionInterface` (a bad argument or option, such as the console's own `InvalidArgumentException`), and `FAILURE` on any other thrown `Throwable`; a `CommandNotFoundExceptionInterface` thrown from a command's own `execute()` stays that command's failure (`FAILURE`). In every thrown case the message is written to stderr as `[error] <message>`, its control characters as C escapes (`\n`, `\033`; *since `0.1.0-beta8`*), as every command prints a failure it did not write itself. Individual commands may return the more specific codes — e.g. `igor:audit` returns `NO_INPUT` when `igor.sh` is missing.

## Exceptions

- `Waffle\Commons\Console\Exception\ConsoleException` (base) — implements `Waffle\Commons\Contracts\Console\Exception\ConsoleExceptionInterface`.
- `Waffle\Commons\Console\Exception\CommandNotFoundException`.
- `Waffle\Commons\Console\Exception\InvalidArgumentException` — implements `InvalidArgumentExceptionInterface`; `run()` maps it to exit `64` (`USAGE`). Carries the offending argument's name in `private(set) ?string $argumentName`.

## Quick example

```php
use Waffle\Commons\Console\ConsoleApplication;
use Waffle\Commons\Console\Command\CacheClearCommand;
use Waffle\Commons\Console\Command\RouteListCommand;

$app = new ConsoleApplication(name: 'My App', version: '1.0.0'); // your app's name/version

$app->add(new CacheClearCommand($cache));
$app->add(new RouteListCommand($router));

exit($app->run());
```

The built-in `list` command name (no registration required) prints the same usage banner that `run()` shows when no command is provided.

### The `help` built-in

`help` needs no registration either. `help` alone lists the commands, as `list` does, and exits `0`. `help <command>` prints the command's synopsis, then its help when it has any, and exits `0`; an unknown `<command>` exits `64` (`USAGE`).
