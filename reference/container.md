# Container Reference (`waffle-commons/container`)

> **Release:** `0.1.0-beta8` &nbsp;|&nbsp; *The container contract returns `object`; `lock()` runs the compliance scan on every kernel boot*
> **PSR Compliance:** PSR-11 (`Psr\Container\ContainerInterface`)

A strict PSR-11 container with reflection-based autowiring, circular-dependency detection, and worker-mode reset semantics. Core services (the PSR-11 `ContainerInterface` itself) cannot be redefined after registration.

## Constructor

```php
namespace Waffle\Commons\Container;

final class Container implements ContainerInterface
{
    /**
     * @param array<string, object|string> $definitions A class name, a Closure factory or an instance, by id.
     */
    public function __construct(
        array $definitions = [],
        bool $strictComplianceScan = false,   // DIAG-02: dev-only state-reset scanner
    );
}
```

`$strictComplianceScan = true` enables the dev-only `Waffle\Commons\Container\Compliance\ComplianceScanner`: a boot-time scan of the resolved instances, run when the container is locked, that flags worker-unsafe residual state. Leave it `false` in production.

A definition value can be:

| Type | Meaning |
| :--- | :--- |
| Object instance | Returned as-is by `get($id)`. |
| Class-string FQCN | Autowired via `Autowire` on first `get($id)`. |
| `Closure` / callable | Invoked as a factory on first `get($id)`. |

## Public API

From `Waffle\Commons\Contracts\Container\ContainerInterface` (which extends `Psr\Container\ContainerInterface` and `ResettableInterface`):

```php
public function get(string $id): object;
public function has(string $id): bool;
public function set(string $id, object|string $concrete): void;
public function reset(): void;
```

`get()` always returns an object: a factory or definition that yields anything else (a string, `null`) is refused with `ContainerException`. A `Closure` is passed as an `object`.

`Container` also implements `Waffle\Commons\Contracts\Container\LockableContainerInterface` and `CompilableContainerInterface`:

```php
public function lock(): void;               // LockableContainerInterface
public function classDefinitions(): array;  // deprecated — CompilableContainerInterface, array<string, string>
```

`lock()` closes registration: `set()` then throws `ContainerException`. A second call leaves it locked; `reset()` never unlocks it. With the strict compliance scan on, `lock()` first runs the scan and throws `ComplianceException` (which extends `ContainerException`). `classDefinitions()` returns the ids whose definition is a class name, mapped to that class name; closures and instances are left out. Only `container:compile` reads it: it is **deprecated since `0.1.0-beta8`** and removed in `1.0.0-RC1`, with the compiled container ([aot.md](aot.md#deprecated-the-compiled-container-and-the-route-export)).

### Beyond the interface — `memoise()`

Added in 0.1.0-beta7; **deprecated since `0.1.0-beta8`, removed in `1.0.0-RC1`**, with the compiled container, its only caller. Not part of the contract:

```php
public function memoise(string $id, Closure $build): object|string|null;
```

It returns the instance the container holds for `$id`. The first time, it builds that instance with `$build` (under the same circular-dependency guard as `get()`, which throws `ContainerException`) and keeps it. A compiled container ([`reference/aot`](aot.md)) builds through it the services it wires without reflection. Whichever path resolves an id first, every later resolution returns that instance, and `reset()` covers it once. It stores instances, never definitions, so it keeps working after `lock()`, but only for an id the container can resolve: an unknown id throws `NotFoundException`, as in `get()`, so it cannot add a service after `lock()`.

## Resolution algorithm — `get($id)`

1. If an instance is already cached, return it.
2. Record the id in the `resolving` stack; throw `ContainerException` if a cycle is detected.
3. Look up the definition:
   - **Closure / callable** → invoke it; cache the result.
   - **Class-string FQCN** → autowire via reflection on the constructor (see Autowire below).
   - **Object** → return directly.
4. If no definition exists → throw `NotFoundException`.
5. Cache the result, pop the resolving frame.

## Autowiring — `Waffle\Commons\Container\Autowire`

Inspects the target class's constructor parameters. For each parameter:

| Parameter kind | Resolution |
| :--- | :--- |
| Class / interface type | `Container::get($paramType)` (recursive). |
| Built-in scalar with a default value | Default value is used. |
| Nullable built-in scalar | `null`. |
| Built-in scalar without a default and not nullable | `ContainerException`. |

## Locked core services

```php
private const CORE_SERVICES = [
    \Psr\Container\ContainerInterface::class => true,
];
```

`set()` against any of these identifiers after registration throws `ContainerException` — preventing application code from swapping out the container at runtime.

## Upgrade note — the compliance scan at boot (since 0.1.0-beta8)

Since 0.1.0-beta8 every kernel boot locks the container: `SecureContainer::lock()` forwards to its lockable inner container. With the strict compliance scan on (development), that lock checks every service **instance** the container holds at that point (every object `set()` received built, and every service a factory has already built), and refuses a property that is not `readonly`, `static` or virtual, unless the property or its class carries `#[WorkerSafe]` (`IgorPhp\IgorBundle\Attribute\WorkerSafe`), or the service implements `ResettableInterface`. Production boots do not scan.

A beta7 boot never ran the scan, so an application that upgrades can meet a `Waffle\Commons\Container\Exception\ComplianceException` naming `Class::$property`. The fixes:

- make the property `readonly`;
- implement `ResettableInterface` with a `reset()`;
- mark a property set once at boot `#[WorkerSafe]`;

Registering a factory instead of an instance is not a fix: the service it builds is shared all the same, whether or not the boot resolves it before the lock. A property that comes from a trait (PSR-3's `LoggerAwareTrait`) cannot carry the attribute: mark the class. Value objects with validating hooks (`RetryPolicy`, `CircuitBreakerPolicy`, …) are not services: pass them to constructors instead of registering them.

See `container/src/Compliance/ComplianceScanner.php`, `container/src/Exception/ComplianceException.php` and `security/src/Container/SecureContainer.php`.

## Worker-mode reset

`reset()` clears `instances` while leaving `definitions` intact. The kernel calls it between FrankenPHP worker requests so that per-request services (e.g. a request-scoped clock, user context) are rebuilt while singleton infrastructure stays in place.

## Exceptions

- `Waffle\Commons\Container\Exception\ContainerException` — implements `Psr\Container\ContainerExceptionInterface`. Thrown on resolution / autowiring failures.
- `Waffle\Commons\Container\Exception\NotFoundException` — implements `Psr\Container\NotFoundExceptionInterface`. Thrown when `get($id)` cannot find a definition.

## Quick example

```php
use Waffle\Commons\Container\Container;
use Psr\Log\LoggerInterface;

$container = new Container([
    LoggerInterface::class => new StreamLogger(),
    UserService::class      => UserService::class,           // autowired
    'app.config'           => static fn() => new Config(/*…*/),
]);

$service = $container->get(UserService::class);
$exists  = $container->has(LoggerInterface::class);          // true

$container->set('feature.flag', true);
$container->reset();                                          // clears instance cache
```
