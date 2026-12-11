# AOT Compilation Reference (Beta-5)

> **Release:** `0.1.0-beta8` &nbsp;|&nbsp; *Ahead-of-Time container + route compilation (AOT-01 / AOT-02, RFC-019); write-protected artefacts, trie format 2*
> **Spans:** `waffle-commons/contracts`, `waffle-commons/console`, `waffle-commons/routing`, `waffle-commons/waffle`.

Build-time Ahead-of-Time compilation for FrankenPHP's resident worker. Two independent artifacts — a reflection-free **compiled container** and a serialised **route trie** — are produced by explicit CLI commands and consumed only when `WAFFLE_AOT=1`, with a transparent reflection fallback on any miss. The compiled container is proven structurally identical to the runtime container by a snapshot test (deep-equal, FQCN-normalised — not instance identity).

For the architectural reasoning (why a build step, why no fingerprinting), see [Explanation: Ahead-of-Time Compilation](../explanation/aot-compilation.md). To switch it on, see [How to: Enable AOT](../how-to/enable-aot.md).

## Contract — `Waffle\Commons\Contracts\Container\CompiledContainerInterface`

A marker interface that extends `Waffle\Commons\Contracts\Container\ContainerInterface` (and therefore PSR-11 `Psr\Container\ContainerInterface` + `Waffle\Commons\Contracts\Service\ResettableInterface`):

```php
namespace Waffle\Commons\Contracts\Container;

interface CompiledContainerInterface extends ContainerInterface {}
```

It adds no methods — a compiled container is a drop-in `ContainerInterface`. The marker lets the kernel's loader recognise an artifact as a valid compiled container before swapping it in. The inherited surface (`get()`, `has()`, `set()`, `reset()`) is implemented by the generated class. The marker is `@internal` since `0.1.0-beta8`, outside the BC promise (`contracts/BC-POLICY.md`): `container:compile` generates its only implementation, and the kernel's loader is its only reader.

## Container compiler — `Waffle\Commons\Console\Compiler\ContainerCompiler`

`final class`. Given a fully-booted, locked runtime container, emits PHP source for a generated class implementing `CompiledContainerInterface`.

```php
public const string DEFAULT_RUNTIME_CONTAINER = 'Waffle\\Commons\\Container\\Container';

public function compile(
    ContainerInterface $container,                  // a booted, locked runtime container
    string $namespace = 'Waffle\\Generated',
    string $className = 'CompiledContainer',
    string $runtimeContainer = self::DEFAULT_RUNTIME_CONTAINER,
): string;                                          // generated source, including the <?php tag
```

- Reads the class definitions through `Waffle\Commons\Contracts\Container\CompilableContainerInterface::classDefinitions()` (`array<string, string>`: the ids whose definition is a class name, mapped to that class name) — so the compiler depends only on the container **contract**, never the concrete `Waffle\Commons\Container` package. A container that does not implement `CompilableContainerInterface` is refused with a `Waffle\Commons\Console\Exception\CompilerException`.
- **Inlinable** definitions (class-string concretes for an *instantiable* class whose every constructor parameter is statically resolvable) are wired with a literal `new \FQCN(...)` expression. **Closures** (lazy factories), **pre-built objects**, and non-instantiable/abstract classes are *passthroughs* — the generated `get()` delegates them to the composed runtime container.
- Argument emission mirrors `Waffle\Commons\Container\Autowire::resolveDependencies()` exactly: a nullable, unregistered dependency emits `$this->has($id) ? $this->get($id) : null`; a non-nullable one emits a bare `$this->get($id)` (so it throws identically for an unknown id); a union-typed parameter emits a `has()`-guarded ternary chain that picks the first *registered* member left-to-right, falling back to the declared default. Variadics are skipped; primitive parameters use their default literal.

> Source is assembled as hand-rolled strings (no `nikic/php-parser` / codegen dependency), keeping `console` inside its contracts-only dependency perimeter.

### Generated class shape

The emitted class (default FQCN `Waffle\Generated\CompiledContainer`) composes the concrete runtime container and is reset-safe:

```php
final class CompiledContainer implements \Waffle\Commons\Contracts\Container\CompiledContainerInterface
{
    private const array INLINED = [ /* id => true membership map */ ];
    private array $instances = [];                  // fast path over the runtime memo, for the INLINED singletons ONLY

    public function __construct(
        private readonly \Waffle\Commons\Contracts\Container\ContainerInterface $runtime,
    ) {}

    public function get(string $id): object;         // non-INLINED ids delegate to $this->runtime BEFORE the memo check; inlined ids are built (a match($id) of literal `new …`) through $this->runtime->memoise()
    public function has(string $id): bool;           // → $this->runtime->has($id)
    public function set(string $id, object|string $concrete): void; // → $this->runtime->set(...)
    public function reset(): void;                   // → $this->runtime->reset(), whose cascade covers the inlined instances too
}
```

The memo holds **only the inlined services** — `get()` guards on the `self::INLINED` membership map and delegates every non-inlined id (closures, pre-built objects, passthroughs) to the runtime container *without* memoising it locally, so a resettable passthrough resets exactly once per request (the runtime memo stays its single owner). An inlined id is built through the runtime container's `memoise()`, so the runtime memo holds it too, and `reset()` simply delegates: the runtime's cascade resets each service implementing `Waffle\Commons\Contracts\Service\ResettableInterface` exactly once. Nothing ever **evicts** the memo: identity persists for the worker's lifetime, exactly like the runtime container's own `reset()`. When no definition is inlinable the memo is omitted entirely. No new cross-request state is introduced (`igor-php` clean).

The constructor is typed on the contracts' `ContainerInterface` (*since `0.1.0-beta8`*), so it accepts the container the kernel actually hands it, the `SecureContainer` decorator over the runtime container. Over a container other than the `$runtimeContainer` class it was compiled against, the generated `get()` delegates every id to that container, so the decorator's own checks still run. An artefact compiled before `0.1.0-beta8` was typed on the concrete container and never loaded under the kernel (the loader fell back to reflection): run `container:compile` again.

The generated `get()` is declared `get(string $id): object`, as the container contract does (*since `0.1.0-beta8`*). An artefact compiled before `0.1.0-beta8` declares `get(): mixed`, which is a fatal error to load against the beta8 contract, not a fallback: regenerate both artefacts (`container:compile` and `route:compile`) after every framework upgrade.

One instance per id (since 0.1.0-beta7): because the compiled `get()` memoises an inlined id in the runtime container, a closure factory or runtime-autowired passthrough that resolves the same id gets the same instance, whichever side resolved it first. In Beta-6 such an id existed once per memo, an accepted constraint that is now lifted. The runtime container class must therefore provide `memoise(string $id, Closure $build)` (see [`reference/container`](container.md#beyond-the-interface--memoise)), and the compiler refuses one without it when any definition is inlinable. An artefact compiled before 0.1.0-beta7 keeps the old behaviour until `container:compile` runs again. Graph parity is structural (FQCN-normalised deep-equality).

## Container compile command — `Waffle\Commons\Console\Command\ContainerCompileCommand`

`final readonly`. Console name **`container:compile`**. Synopsis: `container:compile [<artifact-path>]`.

```php
public function __construct(
    ContainerInterface $container,                  // booted, locked runtime container
    ContainerCompiler $compiler = new ContainerCompiler(),
    string $namespace = 'Waffle\\Generated',
    string $className = 'CompiledContainer',
    string $runtimeContainer = ContainerCompiler::DEFAULT_RUNTIME_CONTAINER,
);
```

Runs the compiler over the wired container and writes the generated class to disk, atomically (utils' `AtomicFile`: a worker booting during the write reads the previous artefact). Default artifact path **`var/cache/CompiledContainer.php`**, overridable with the positional `artifact-path` argument, which `bin/waffle` honours (*since `0.1.0-beta8`*); the target directory is created (`0775`) if absent. Point it at the path `waffle.paths.compiled_container` names (see the loader below). Returns `ExitCode::SUCCESS` (`0`) on success, `ExitCode::CONFIG` (`78`) when the directory or file cannot be written, and `ExitCode::FAILURE` (`1`) when compilation throws (the error goes to stderr).

## Kernel fast-path loader — `Waffle\Factory\CompiledContainerLoader`

`final readonly`. The AOT-01 hook inside `Waffle\Abstract\AbstractKernel::configure()`: after the runtime container is built and **locked**, the kernel calls `->load()` to (conditionally) swap in the compiled container.

```php
public const string ENV_FLAG = 'WAFFLE_AOT';                         // opt-in flag
public const string DEFAULT_ARTIFACT = 'var/cache/CompiledContainer.php';
public const string DEFAULT_CLASS = 'Waffle\\Generated\\CompiledContainer';
public const string REBUILD_COMMAND = 'bin/waffle container:compile';

public function __construct(
    private string $artifactPath,
    private string $compiledClass = self::DEFAULT_CLASS,
    private LoggerInterface $logger = new NullLogger(),
    private bool $requireWriteProtected = false,
);

public function load(ContainerInterface $runtime): ContainerInterface;
```

`load()` returns the compiled container wrapping `$runtime` **only when all hold**:

1. `WAFFLE_AOT` is set to an on-value — one of `1`, `true`, `on`, `yes` (case-insensitive). Any other value, or an unset variable, keeps the reflection path.
2. The artifact file exists at `$artifactPath`.
3. With `$requireWriteProtected`, neither the artifact nor its directory is writable by the running process (checked **before** the file is included).
4. `require_once`-ing it defines `$compiledClass`, the class implements `CompiledContainerInterface`, and `new $compiledClass($runtime)` constructs without throwing.

**Where the kernel looks, and the write-protection rule** (*since `0.1.0-beta8`*). `AbstractKernel` reads the artifact path from `waffle.paths.compiled_container` (absolute, or relative to the application root), else `DEFAULT_ARTIFACT`, and passes `requireWriteProtected: true` in every environment except `dev` and `test` (the kernel's environment: `waffle.env`, else `APP_ENV`, else `prod`; see [core.md](core.md#boot-static)). In production the loader therefore refuses an artifact the worker could rewrite, such as one under the writable `var/` directory, logs a warning and boots on the reflection container. Compile the artifact at image build into a directory owned by another user than the worker (for example root-owned, outside any `var/` tmpfs) and set `waffle.paths.compiled_container` to it. The application root comes from `waffle.paths.root`, else the `APP_ROOT` constant; with neither, the boot throws `InvalidConfigurationException`.

On **any** miss — disabled, missing/corrupt/writable artifact, wrong class, construction failure — it logs a `warning()` and returns `$runtime` **unchanged** (RFC-019 mandatory fallback). On a **successful** load it logs a prominent `warning()` that the artifact is *not* validated against the current code and **must** be regenerated with `bin/waffle container:compile` after any code change (AOT-04 — no fingerprinting by design). The loader depends only on the container contract; the generated class composes the concrete `Container` internally.

## Route trie — `Waffle\Commons\Routing\Trie\RouteTrie`

`final class`. A segment-keyed lookup tree resolving routes in **O(depth)** instead of the sequential `foreach` + per-route PCRE of `Waffle\Commons\Routing\Router::resolve()` (AOT-02).

```php
namespace Waffle\Commons\Routing\Trie;

final class RouteTrie
{
    public const int FORMAT = 2;                                 // version of the toArray() layout

    public static function build(array $routes): self;          // list<MatchedRoute>, priority-sorted
    public static function isCompatible(array $data): bool;     // a well-formed artifact of the current format?
    public static function fromArray(array $data): self;        // rehydrate; throws IncompatibleRouteTrieException
    public function toArray(): array;                           // array{format: int, root: TrieNode}
    public function match(string $method, string $path): ?MatchedRoute; // null on path miss; throws MethodNotAllowedException on method-only mismatch
}
```

- Routes index by path segment, the route path and the request path both split on every `/` (a trailing, leading or doubled slash is an empty segment, so `/users/` does not match `/users`): a literal segment is a `static` key; a segment that is exactly one placeholder whose constraint cannot match `/` (`{id}`, `{id:\d+}`) is a dynamic edge, one per distinct placeholder, checked against its own constraint; anything else (a placeholder inside a segment, a constraint that can span `/` such as `{path:.*}`) stops the indexing, and the route sits on that node with its compiled `RoutePattern`, tested against the full path. The trie is an index over the routes, never a second definition of what they match: it resolves every path exactly as the sequential matcher's `RoutePattern` does.
- **Priority parity:** `build()` tags each route with its index in the priority-sorted list; `match()` collects all path-matching candidates from every branch and sorts by that build-time order, so the trie's winner is identical to the sequential matcher's. 405 `Allow`-set construction and HEAD/OPTIONS handling are ported verbatim from the `Router`.
- **Root catch-all (AOT-03):** a root-mounted catch-all (`/{path:.*}`) is evaluated even when the path is exhausted, so it matches the root path `/`.
- **Format 2** (*since `0.1.0-beta8`*). `toArray()` returns `['format' => RouteTrie::FORMAT, 'root' => <TrieNode>]`: the root node object itself, whose nodes, `MatchedRoute`s, `RoutePattern`s and `SegmentPlaceholder`s round-trip exactly through `serialize()` + base64 without a `__set_state()` hook. Nodes are mutable only during `build()` and frozen for the worker lifetime thereafter.
- `fromArray()` checks the format stamp and then every node (each child a `TrieNode`, each dynamic edge a `SegmentPlaceholder` and a node, each entry an order and a route, and a pattern where one is expected, no node reached twice) before the trie serves a request. Anything else throws `Waffle\Commons\Routing\Exception\IncompatibleRouteTrieException` (an `\UnexpectedValueException`) naming the format found or the defect; `isCompatible()` answers the same question without throwing.

Each node is a `Waffle\Commons\Routing\Trie\TrieNode` (`final`, `@internal`).

### Router integration

`Waffle\Commons\Routing\Router` holds a nullable `RouteTrie` (prebuilt at `boot()` or loaded from cache) and, in `resolve()`, prefers it whenever present:

- Cache key `waffle.routes.trie` (`TRIE_CACHE_KEY`) — a prebuilt trie array, rehydrated via `RouteTrie::fromArray()` when `isCompatible()` accepts it. An artifact of another format (written by an earlier build) or a malformed one is ignored, and the router rebuilds the trie from the route list: re-run `route:compile` after upgrading.
- Cache key `waffle.routes.discovered` (`CACHE_KEY`) — the priority-sorted route list, stored as plain arrays (internal `RouteTableCodec`) so a JSON-backed PSR-16 cache can hold it, and rebuilt into `MatchedRoute`s on read (object entries written by earlier builds are still accepted); when only this is cached, the router rebuilds the trie from it (`RouteTrie::build()`).
- An unreachable cache backend is a miss: when a read or the write throws `CacheBackendUnavailableExceptionInterface`, `boot()` drops anything it read before the failure and discovers the routes (*since `0.1.0-beta7`*).
- With no trie at all (routes seeded directly without a boot pass), `resolve()` falls back to the sequential matcher — observably equivalent.

## Route compile command — `Waffle\Commons\Console\Command\RouteCompileCommand`

`final readonly`. Console name **`route:compile`**. Synopsis: `route:compile [<artifact-path>]`.

```php
/**
 * @param (Closure(list<MatchedRoute>): array<string, object|array|scalar|null>)|null $trieCompiler
 */
public function __construct(
    private RouterInterface $router,
    private ?Closure $trieCompiler = null,
);
```

Takes the priority-sorted route list from `RouterInterface::getRoutes()` and writes, atomically, a PHP artifact that `return`s the rehydrated payload (`base64_decode` + `unserialize`). The `allowed_classes` list is collected at build time from the payload itself and holds exactly the classes it contains — `MatchedRoute` for a route list; `TrieNode`, `SegmentPlaceholder`, `RoutePattern` and `MatchedRoute` for a format-2 trie — and nothing broader (a payload with no object allows none), so a class a tampered artifact adds stays incomplete. When the optional `$trieCompiler` closure is wired (the app may reference `RouteTrie::build($routes)->toArray()`), the serialised payload is the trie array; otherwise the route list itself is serialised and the router rebuilds the trie at boot — identical behaviour either way (transparency + mandatory fallback).

Default artifact path **`var/cache/routes.trie.php`**, overridable with the positional `artifact-path` argument, which `bin/waffle` honours (*since `0.1.0-beta8`*). Returns `ExitCode::SUCCESS` (`0`), `ExitCode::CONFIG` (`78`) on a write failure, or `ExitCode::FAILURE` (`1`) when discovery throws.

> Perimeter note: `RouteCompileCommand` depends only on the routing **contracts** (`RouterInterface`, `MatchedRoute`), never on the concrete `RouteTrie` — producing the trie array is delegated to the app-wired closure.

## Exceptions

- `Waffle\Commons\Console\Exception\CompilerException` — raised by `ContainerCompiler::compile()` when the container does not implement `CompilableContainerInterface` (it cannot list its class definitions), or when a definition is inlinable and the runtime container class has no `memoise()` method or cannot be loaded.

## Worker-safety contract

The compiled container introduces no cross-request state beyond its memo of the inlined singletons, a fast path over the runtime container's instance cache that lives as long as the worker, like that cache; the runtime's `reset()` scrubs those instances every request. The route trie is immutable once built. Both AOT paths are off by default — only `WAFFLE_AOT=1` consults the compiled container, and the trie is consulted only when present in cache or built at boot. The `igor-php` worker-mode audit passes with zero findings.

## Quick example

```bash
# Build the artifacts as a deploy step (CLI only — never during a request)
php bin/waffle container:compile               # → var/cache/CompiledContainer.php
php bin/waffle route:compile                   # → var/cache/routes.trie.php

# Enable the fast path for the resident worker
WAFFLE_AOT=1 frankenphp run
```

With `WAFFLE_AOT` unset, the kernel boots on the reflection container and live route discovery — the default dev path, entirely unaffected.

> *Verified for Waffle Framework 0.1.0-beta8 running on PHP 8.5.13+.*
