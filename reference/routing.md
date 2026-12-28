# Routing Reference (`waffle-commons/routing`)

> **Release:** `0.1.0-beta8`

Attribute-driven router. Routes live next to the controller code via the `#[Route]` attribute; the `RouteDiscoverer` scans the configured controller directory once per worker, at boot. The code is the only source of routes: no cache holds them (*since `0.1.0-beta8`*).

## `#[Route]` attribute — exact signature

From `Waffle\Commons\Contracts\Routing\Attribute\Route` (in contracts):

```php
namespace Waffle\Commons\Contracts\Routing\Attribute;

use Attribute;

#[Attribute(Attribute::TARGET_CLASS | Attribute::TARGET_METHOD)]
final readonly class Route
{
    /**
     * @param string $path The route path or pattern.
     * @param list<string>      $methods   Allowed HTTP methods (e.g. ['GET', 'POST']). Discovery upper-cases them
     *                                     and drops duplicates; an empty list accepts every method.
     * @param string|null       $name      This attribute's part of the composed route name; null gives `default`.
     * @param list<object>|null $arguments Read by nothing (see the property).
     * @param int               $priority  Match priority, higher evaluated first; on the class, the default of its
     *                                     routes.
     */
    public function __construct(
        public string $path,
        public array $methods = ['GET'],
        public ?string $name = null,
        /**
         * @deprecated since 0.1.0-beta8: discovery never reads it, as it takes each argument's name and type from
         *             the method signature; use the signature and drop `arguments:`; removed in 1.0.0-RC1.
         */
        public ?array $arguments = null,
        public int $priority = 0,
    ) {}
}
```

| Parameter | Type | Default | Purpose |
| :--- | :--- | :--- | :--- |
| `path` | `string` | (required) | URL pattern. Use `{name}` for placeholders, `{name:regex}` for a constrained placeholder, and `{name:.*}` for a multi-segment catch-all — captured values land in `$request->getAttribute('_params')`. |
| `methods` | `array<string>` | `['GET']` | Allowed HTTP methods (e.g. `['GET', 'POST']`). If empty (`[]`), the route accepts any HTTP method. Matching is case-insensitive, and methods are upper-cased + de-duplicated at discovery. A `GET` route also answers `HEAD` (RFC 7231 §4.3.2), and `OPTIONS` is auto-served — see [HTTP Method Filtering](#http-method-filtering--route-overloading). |
| `name` | `?string` | `null` | This attribute's part of the composed route name (see below); `null` gives `default`. Used for debugging and the `route:list` console command. |
| `arguments` | `?array` (`list<object>\|null`) | `null` | Deprecated since 0.1.0-beta8, removed in 1.0.0-RC1: discovery never reads it. Each argument's name and type come from the method signature. |
| `priority` | `int` | `0` | Match order. Routes are sorted by **descending** priority at boot; higher matches first, negative values (e.g. `-1000`) run last as catch-all fallbacks. |

Targets both `TARGET_CLASS` and `TARGET_METHOD`. Discovery makes one route of each method that carries `#[Route]`, and its class must carry one too ([below](#a-routed-method-needs-a-routed-class)):

- The class-level `#[Route]` gives the path prefix, the name prefix and the default priority for every method-level route of that class. Its `methods` are ignored.
- The method-level `#[Route]` gives the rest of the path (joined to the prefix with a single `/`), the HTTP methods, the name suffix, and a priority that replaces the class default unless it is `0`.

### Composed route name

The route name is `<class-level name or 'default'>_<method-level name or 'default'>`. `#[Route('/users', name: 'user')]` on the class and `#[Route('/{id}', name: 'show')]` on a method give the route `/users/{id}` named `user_show`. `MatchedRoute::$name` carries the composed name, and `_name` on the request (`Constant::ATTR_NAME`) too.

## `#[Argument]` attribute

Deprecated since 0.1.0-beta8, removed in 1.0.0-RC1. `#[Route]` no longer takes `arguments:`, its only use: a route's values come from its path and the action's parameters. From `src/Attribute/Argument.php`:

```php
namespace Waffle\Commons\Routing\Attribute;

use Attribute;

#[Attribute]
final class Argument
{
    public function __construct(
        public string $classType,
        public string $paramName,
        public bool $required = true,
    ) {}
}
```

## `RouterInterface`

From `Waffle\Commons\Contracts\Routing\RouterInterface`:

```php
/** @deprecated since 0.1.0-beta8, removed in 1.0.0-RC1: use the concrete router's own boot(). */
public function boot(ContainerInterface $container): static;

public function matchRequest(ServerRequestInterface $request): ?MatchedRoute;

/** @return list<MatchedRoute> Every route, in match order: priority descending, declaration order within a priority. Empty until the router is booted. */
public function getRoutes(): array;
```

`matchRequest()` throws `MethodNotAllowedExceptionInterface` when routes match the path but none accepts the request method. `boot()` is deprecated since 0.1.0-beta8, removed in 1.0.0-RC1: nothing boots a router through the contract and no implementation reads the container; boot the concrete router through its own `boot()`.

`Router::$routes` holds the same list. It is read-only from outside (`public private(set)`, *since `0.1.0-beta8`*): routes
come from `boot()` only, and a test that needs some boots the router on a directory of controllers.

`matchRequest()` returns `null` when no route matches — `CoreRoutingMiddleware` converts that to the concrete `Waffle\Commons\Contracts\Routing\Exception\RouteNotFoundException` (rendered as RFC 7807 `404` by the error handler).

### `MatchedRoute` DTO

`MatchedRoute` plays two roles: `getRoutes()` lists the table's entries (their `$params` are empty), and `matchRequest()` returns the entry that matched, copied by `withParams()` with the request's path values. The stable surface is described in `contracts/BC-POLICY.md`.

```php
final readonly class MatchedRoute
{
    /**
     * @param class-string          $className
     * @param non-empty-string      $method
     * @param array<string, string> $arguments
     * @param non-falsy-string      $path
     * @param non-falsy-string      $name
     * @param array<string, string> $params
     * @param list<string>          $methods
     */
    public function __construct(
        public string $className,   // FQCN of the controller bound to this route
        public string $method,      // method name on the controller
        public array  $arguments,   // parameter name => declared type name, read from the method signature ('id' => 'int')
        public string $path,        // route path pattern, class prefix included (e.g. "/users/{id}")
        public string $name,        // composed route name: <class name or 'default'>_<method name or 'default'>
        public array  $params = [], // placeholder name => path segment; empty in a route-table entry
        public int    $priority = 0, // higher matches first; negative = catch-all
        public array  $methods = [], // upper-case, no duplicates; empty accepts every method
    ) {}

    /** @param array<string, string> $params */
    public function withParams(array $params): self;
}
```

`$arguments` lists only parameters with a single named type. Read it via property access: `$match->className`, `$match->params['id']`, etc. The previous nested-array return shape has been removed — type-system enforcement now catches every typo at compile time instead of runtime.

## Path placeholders & PCRE compilation

`Router::compilePattern()` (memoised once per worker) compiles each route path into a PCRE with named capture groups. Three placeholder forms are supported:

| Placeholder | Compiles to | Matches |
| :--- | :--- | :--- |
| `{id}` | `(?P<id>[^/]+)` | a single URL segment (the default constraint) |
| `{id:\d+}` | `(?P<id>\d+)` | one segment restricted by a custom regex constraint |
| `{path:.*}` | `(?P<path>.*)` | **multiple** segments — spans `/`, the basis for catch-all routing |

Static text between placeholders is `preg_quote`d, so literal dots and dashes in a path stay literal (`/v1.0/status` only matches `/v1.0/status`, never `/v1x0/status`). A custom constraint containing a literal `}` is unsupported.

## Priority & catch-all routes

Beta-1 Phase 3 introduces the `priority` field on `#[Route]`. Higher values match first; the router sorts the table by descending priority at boot, once per worker. The default priority is `0`, so unannotated routes keep their declaration order within a single priority bucket.

```php
#[Route(path: '/', name: 'app')]
final class AppController
{
    #[Route(path: 'users/{id:\d+}', name: 'user_show')]   // constrained: digits only
    public function show(int $id): array { /* ... */ }
}

// Edge-gateway forward: a multi-segment catch-all that ONLY matches when no
// higher-priority route claimed the URI. `{forwarded:.*}` spans every remaining
// segment, and the negative priority guarantees it sits at the tail of the table.
#[Route(path: '/', name: 'gateway', priority: -1000)]
final class GatewayController
{
    #[Route(path: '{forwarded:.*}', name: 'fallback')]
    public function forward(string $forwarded): ResponseInterface { /* proxy to legacy monolith */ }
}
```

**Method-level wins** — if a method's `#[Route]` declares a non-zero `priority`, it overrides the class-level value. If only the class declares one, every method inherits it. This mirrors how the `path` is already composed (class prefix + method suffix).

**Multi-segment catch-all** — the `{name:.*}` form matches across `/` boundaries, so a single gateway route can absorb arbitrarily deep URIs. Combine it with a negative `priority` so it only fires after every specific route has been tried.

### Exact paths

A route matches its path exactly, slashes included (*since `0.1.0-beta8`*). The path is split on every `/`, so a trailing, leading or doubled slash is an empty segment like any other: a route declared as `/users` does **not** match `/users/` or `//users`, and both answer `404`. A default placeholder (`{id}`, constraint `[^/]+`) never matches an empty segment. Every route's path is compiled once to an anchored PCRE (`Waffle\Commons\Routing\Matching\RoutePattern`, `@internal`), and both the AOT trie and the sequential matcher resolve through it, so the two always give the same answer. To serve both spellings, declare both paths, or redirect at the proxy.

### Duplicate routes stop the boot

Two handlers that declare the same path for an overlapping set of HTTP methods (of one controller or of two) make discovery throw `Waffle\Commons\Routing\Exception\DuplicateRouteException` (a `\LogicException`), naming both handlers (*since `0.1.0-beta8`*):

```text
Route conflict: App\Controller\B::list() declares GET /users, already declared by App\Controller\A::index().
```

The second route could never be reached, so the kernel refuses to boot rather than drop it. A route with an empty `methods` list (any method) overlaps every other route on its path. Routes on the same path with disjoint methods (`GET /users` and `POST /users`) are the route overloading below, and are accepted.

### A routed method needs a routed class

A method that carries `#[Route]` in a class that does not makes discovery throw `Waffle\Commons\Routing\Exception\MissingClassRouteException` (a `\LogicException`), naming the method (*since `0.1.0-beta8`*):

```text
App\Controller\Health::check() declares #[Route], but App\Controller\Health does not, so the route would never be served. Add #[Route('/')] to the class, or a path prefix of your choice.
```

The route used to be ignored without a word, and its path answered `404`. `#[Route('/')]` on the class adds nothing to the paths of its methods. Discovery leaves two cases alone: an abstract class, whose concrete children each declare their own prefix, and a class that extends a controller which already serves these routes.

## HTTP Method Filtering & Route Overloading

Waffle supports strict, RFC 7231-aware HTTP method filtering and route overloading: several controller methods may share the exact same URL path as long as they declare different HTTP methods (e.g. `GET /users` and `POST /users`).

### Matching with method awareness
`Router::matchRequest()` scans the priority-sorted table once, then decides:

1. **Path + method match.** For every route whose compiled PCRE matches the URI, the requested method is compared (case-insensitively) against the route's `methods`. A route with an empty `methods` array accepts any method. Per RFC 7231 §4.3.2, a `HEAD` request also matches a route that allows `GET` (the controller runs; stripping the body is the response emitter's job). The first method match wins and is returned as a `MatchedRoute`.
2. **No path match → `null`.** Bubbles up as a `404` `RouteNotFoundException`.
3. **Path match but no method match → `405`.** The router throws `MethodNotAllowedException`. Its allowed-methods list is built from **every** path-matching candidate: upper-cased, de-duplicated, augmented with the verbs the framework auto-serves (`HEAD` whenever `GET` is allowed, and `OPTIONS` always), then **sorted alphabetically** for a deterministic response. A `GET`+`POST` path therefore advertises `Allow: GET, HEAD, OPTIONS, POST`.

### OPTIONS preflight (auto-answered)
When `CoreRoutingMiddleware` is constructed with a PSR-17 `ResponseFactoryInterface` (the default app wiring), an `OPTIONS` request to a **known** path that declares no explicit `OPTIONS` handler is answered directly with `204 No Content` + the `Allow` header — short-circuiting the 405 path *before* it is logged as an exception. A route that explicitly lists `OPTIONS` still runs its controller. Without a response factory, `OPTIONS` falls back to the normal `405`.

### Allow header injection (405 path)
A genuine `405` (a non-OPTIONS method mismatch) bubbles to the global `ErrorHandlerMiddleware`. `JsonErrorRenderer` reads `MethodNotAllowedException::getAllowedMethods()`, injects the RFC 7231 `Allow` header (e.g. `Allow: GET, HEAD, OPTIONS, POST`; omitted only if the list is empty), and renders a standardized RFC 7807 `405 Method Not Allowed` JSON response.

## Components

| Class | Responsibility |
| :--- | :--- |
| `Waffle\Commons\Routing\Router` | The router entry point. Boots from the container, compiles the route table. `__construct(private(set) string\|false $directory, ?CacheInterface $cache = null, private readonly TracerInterface $tracer = new NullTracer())`. The `$cache` argument is not used any more, and the `$directory` and `$files` properties are read by nothing: all three are **deprecated since `0.1.0-beta8`** (removed in `1.0.0-RC1`), so name the tracer: `new Router($directory, tracer: $tracer)`. |
| `Waffle\Commons\Routing\RouteDiscoverer` | Orchestrates discovery over the controller directory (`waffle.paths.controllers` in `app.yaml`): feeds each FQCN found by `ControllerFinder` through `RouteParser` and aggregates the resulting `MatchedRoute` list. |
| `Waffle\Commons\Routing\ControllerFinder` | Filesystem traversal of files ending in `.php` (a `.php.bak` is skipped); resolves each file's FQCN via `Waffle\Commons\Utils\Service\ClassParser`. The directory is scanned when `RouteDiscoverer::discover()` runs. `discover()`'s container parameter is unused and **deprecated since `0.1.0-beta8`** (removed in `1.0.0-RC1`). |
| `Waffle\Commons\Routing\RouteParser` | Reads `#[Route]` attributes via native `ReflectionClass`/`ReflectionMethod` and converts them into `MatchedRoute` DTOs (method-level `priority` overrides the class-level default). Refuses a duplicate route, and a routed method whose class carries no `#[Route]`. |
| `Waffle\Commons\Routing\Trie\RouteTrie` | The router's in-memory index (AOT-02, RFC-019), built at boot: `build(array $routes): self` and `match(string $method, string $path): ?MatchedRoute`; see [aot.md](aot.md#route-trie--wafflecommonsroutingtrieroutetrie). `FORMAT`, `toArray()`, `fromArray()` and `isCompatible()`, which exported it to a file, are **deprecated since `0.1.0-beta8`** (removed in `1.0.0-RC1`), with `Trie\TrieArtifact` and `Exception\IncompatibleRouteTrieException`. |
| `Waffle\Commons\Routing\Trait\RequestTrait` | **Deprecated since `0.1.0-beta8`, removed in `1.0.0-RC1`:** used by nothing. PHP reports it when a class that uses it loads. Its only method, `getPathUri(string $path): array` (`list<string>`), splits a path into segments on `/`. |

## Configuration

```yaml
# config/app.yaml
waffle:
  paths:
    controllers: src/Controller
```

`RouteDiscoverer` is rooted at `APP_ROOT . '/' . waffle.paths.controllers` and recursively scans for `*.php` files containing controllers with `#[Route]` attributes.

## Request attributes after routing

When `CoreRoutingMiddleware` runs successfully, the following attributes are present on the request when the controller is invoked:

- `_classname` — the FQCN of the resolved controller class (`Constant::ATTR_CLASSNAME`).
- `_method` — the controller method name to invoke (`Constant::ATTR_METHOD`).
- `_arguments` — `array<string, string>`, parameter name to declared type name, read from the method signature (`Constant::ATTR_ARGUMENTS`, added in 0.1.0-beta8).
- `_path` — the original route path pattern, e.g. `/users/{id}` (`Constant::ATTR_PATH`, added in 0.1.0-beta8).
- `_name` — the composed route name (`Constant::ATTR_NAME`, added in 0.1.0-beta8).
- `_params` — `array<string, string>`, placeholder name to path segment (`Constant::ATTR_PARAMS`, added in 0.1.0-beta7).

Read them with `$request->getAttribute(Constant::ATTR_PARAMS)`, never a literal.
