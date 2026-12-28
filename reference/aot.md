# AOT Compilation Reference

> **Release:** `0.1.0-beta8` &nbsp;|&nbsp; *RFC-019: compiled normalizers (API-02), route trie (AOT-02); the compiled container (AOT-01) and the route export are deprecated*
> **Spans:** `waffle-commons/serializer`, `waffle-commons/routing`; the deprecated parts also `contracts`, `container`, `security`, `console` and `waffle`.

`WAFFLE_AOT=1` makes a worker serve the DTO normalizers that `serializer:compile` wrote at build time. For the reasoning
see [Explanation: Ahead-of-Time Compilation](../explanation/aot-compilation.md); to switch it on, see
[How to: Enable AOT](../how-to/enable-aot.md).

## The `WAFFLE_AOT` flag

Read from the process environment when a worker starts. `1`, `true`, `on` and `yes`, in any case, turn it on; any other
value, or no variable, leaves it off.

| Artefact | Written by | Loaded by | State |
| :--- | :--- | :--- | :--- |
| DTO normalizers | `serializer:compile` | `Serializer\Normalizer\CompiledNormalizerLoader`, which the application calls | Supported |
| Compiled container | `container:compile` | `Waffle\Factory\CompiledContainerLoader`, which the kernel calls | Deprecated, removed in `1.0.0-RC1` |
| Exported routes | `route:compile` | nothing, whatever the flag | Deprecated, removed in `1.0.0-RC1` |

Every loader falls back: with the flag off, or a file that is missing, damaged or writable by the worker outside `dev`
and `test`, the interpreted path serves.

## Compiled normalizers

The compiler, the loader, the manifest and the write-protection rule are described with the component:
[serializer.md](serializer.md), sections 5 and 6.

## Route trie — `Waffle\Commons\Routing\Trie\RouteTrie`

`final class`. The router's in-memory index: it resolves a path in **O(depth)**, the number of its segments, instead of
one pattern test per route (AOT-02). No build step and no flag: `Router::boot()` builds it.

```php
namespace Waffle\Commons\Routing\Trie;

final class RouteTrie
{
    public static function build(array $routes): self;                  // list<MatchedRoute>, priority-sorted
    public function match(string $method, string $path): ?MatchedRoute; // null on path miss; throws MethodNotAllowedException on method-only mismatch
}
```

- Routes index by path segment, the route path and the request path both split on every `/` (a trailing, leading or doubled slash is an empty segment, so `/users/` does not match `/users`): a literal segment is a `static` key; a segment that is exactly one placeholder whose constraint cannot match `/` (`{id}`, `{id:\d+}`) is a dynamic edge, one per distinct placeholder, checked against its own constraint; anything else (a placeholder inside a segment, a constraint that can span `/` such as `{path:.*}`) stops the indexing, and the route sits on that node with its compiled `RoutePattern`, tested against the full path. The trie is an index over the routes, never a second definition of what they match: it resolves every path exactly as the sequential matcher's `RoutePattern` does.
- **Priority parity:** `build()` tags each route with its index in the priority-sorted list; `match()` collects all path-matching candidates from every branch and sorts by that build-time order, so the trie's winner is identical to the sequential matcher's. The 405 `Allow` set and the HEAD/OPTIONS rules are the same too.
- **Root catch-all (AOT-03):** a root-mounted catch-all (`/{path:.*}`) is evaluated even when the path is exhausted, so it matches the root path `/`.

Each node is a `Waffle\Commons\Routing\Trie\TrieNode` (`final`, `@internal`). Nodes change only during `build()`, so a
built trie is safe to keep for the worker's lifetime.

### Router integration

`Waffle\Commons\Routing\Router` builds its `RouteTrie` in `boot()`, once per worker, from the `#[Route]` attributes under the controller directory, and `resolve()` walks it. The code is the only source of routes (*since `0.1.0-beta8`*): the router reads no cache, so a table left by another build, or written by someone else, changes nothing, and a worker boots with the cache backend down.

With no trie at all (routes seeded directly without a boot pass), `resolve()` falls back to the sequential matcher — observably equivalent.

## Deprecated: the compiled container and the route export

*Deprecated since `0.1.0-beta8`, removed in `1.0.0-RC1`, with no replacement.* Behind the `SecureContainer` the kernel
boots with, the compiled container handed every service back to the runtime container, so it saved nothing; no framework
code reads the exported routes. [How to leave them](../how-to/enable-aot.md#4-leave-the-compiled-container).

| Package | Removed in `1.0.0-RC1` |
| :--- | :--- |
| `contracts` | `Container\CompilableContainerInterface` and `Container\CompiledContainerInterface`, both `@internal` |
| `console` | `Command\ContainerCompileCommand` (`container:compile`), `Command\RouteCompileCommand` (`route:compile`), `Compiler\ContainerCompiler`, `Exception\CompilerException` |
| `container` | `Container::classDefinitions()` and `Container::memoise()` |
| `security` | `Container\SecureContainer::classDefinitions()` |
| `routing` | `Trie\RouteTrie::FORMAT`, `toArray()`, `fromArray()` and `isCompatible()`; `Trie\TrieArtifact`; `Exception\IncompatibleRouteTrieException` |
| `waffle` | `Waffle\Factory\CompiledContainerLoader` (`@internal`) and the `waffle.paths.compiled_container` key |

What they do until then:

- **`container:compile [<artifact-path>]`** writes `Waffle\Generated\CompiledContainer` to `var/cache/CompiledContainer.php`
  by default, atomically. It refuses a container that does not implement `CompilableContainerInterface`, with a
  `CompilerException`.
- **`route:compile [<artifact-path>]`** writes the route list, or the trie when the application passes a `trieCompiler`
  closure, to `var/cache/routes.trie.php` by default.
- Both print a deprecation line on the error output, then return `0` on success, `78` when the file cannot be written
  and `1` when the compilation fails.
- **The kernel's loader** looks for the file that `waffle.paths.compiled_container` names (absolute, or relative to the
  application root), else for the default path. No file is the normal case, and leaves a `debug` line. It refuses a file
  that the worker can write outside `dev` and `test`, a class that is not a `CompiledContainerInterface` and one that
  cannot be constructed, each with a warning, and the runtime container serves. A successful load is a warning too.
- **A container compiled by beta7** declares `get(): mixed`, which beta8's `ContainerInterface::get(): object` refuses:
  PHP stops when it loads the class, before any fallback. Delete the file.

> *Verified for Waffle Framework 0.1.0-beta8 running on PHP 8.5.14+.*
