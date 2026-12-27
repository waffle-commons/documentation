# Event Dispatcher Reference (`waffle-commons/event-dispatcher`)

> **Release:** `0.1.0-beta8` &nbsp;|&nbsp; *An unresolvable listener attribute stops the boot*
> **PSR Compliance:** PSR-14 (`Psr\EventDispatcher\EventDispatcherInterface`, `ListenerProviderInterface`, `StoppableEventInterface`)

Minimal, strict PSR-14 dispatcher and listener provider. No magic, no auto-wiring — listeners are registered explicitly or discovered via the `#[AsEventListener]` attribute by the kernel factory.

## Surface

| Class | Role |
| :--- | :--- |
| `Waffle\Commons\EventDispatcher\Dispatcher\EventDispatcher` | `final readonly` PSR-14 dispatcher. Iterates `getListenersForEvent()`, invokes each listener, honours `StoppableEventInterface`. |
| `Waffle\Commons\EventDispatcher\Provider\ListenerProvider` | PSR-14 listener provider. Holds the registered listeners and yields them for a given event. |
| `Waffle\Commons\EventDispatcher\Event\AbstractStoppableEvent` | Base class for events that may halt propagation mid-iteration. |
| `Waffle\Commons\EventDispatcher\Attribute\AsEventListener` | `final readonly` attribute marking a class/method as a listener. Discovered by `AppKernelFactory`. |

## `EventDispatcher`

```php
namespace Waffle\Commons\EventDispatcher\Dispatcher;

final readonly class EventDispatcher implements EventDispatcherInterface
{
    public function __construct(
        private ListenerProviderInterface $listenerProvider,
    );

    public function dispatch(object $event): object;
}
```

Behaviour:

1. Asks the provider for listeners interested in `$event` (PSR-14: class-based dispatch).
2. Invokes each listener in the provider's order: those of the event's class, then of its parents, then of its interfaces, each group in priority order.
3. If the event implements `StoppableEventInterface` and `isPropagationStopped()` returns `true`, iteration halts.
4. Returns the (possibly mutated) event.

## `#[AsEventListener]` attribute

```php
namespace Waffle\Commons\EventDispatcher\Attribute;

#[Attribute(Attribute::TARGET_CLASS | Attribute::TARGET_METHOD)]
final readonly class AsEventListener
{
    public function __construct(
        public ?string $event = null,
        public int     $priority = 0,
        public ?string $method = null,
    );
}
```

| Parameter | Meaning |
| :--- | :--- |
| `event` | FQCN of the event the listener responds to. `null` lets the listener declare via its method signature instead (`__invoke(MyEvent $event)`): the handler's first parameter must name one event class or interface. |
| `priority` | Higher runs first, among the listeners of one event type (descending sort). Default `0`. A listener registered on an interface never runs before one registered on the event's class, whatever its priority. |
| `method` | Class-level attribute only: the handler method. Without it, the handler is `__invoke()`, else the class's only public instance method. |

`ListenerProvider::register(object $listener)` throws `Waffle\Commons\EventDispatcher\Exception\InvalidListenerException` (a `\LogicException`) when an attribute resolves to no single handler or event type (*since `0.1.0-beta8`*; such an attribute was skipped before). `EventDispatcher::dispatch()` throws it too when the provider yields a value that is not callable. See [How to: Use Events](../how-to/events.md#using-attribute-on-a-class).

## Discovery (auto-registration)

`App\Discovery\EventListenerDiscovery::discover()` (in the skeleton) scans `waffle.paths.event_listeners`, resolves each PHP file's class with `Waffle\Commons\Utils\Service\ClassParser`, and keeps the classes that implement `EventListenerInterface` and carry `#[AsEventListener]`, on the class or on a method. It builds each one without arguments, then registers it with the `ListenerProvider` and, *since `0.1.0-beta8`*, in the container under its class name.

The scan runs **once, at boot**: a listener lives as long as its worker. The container resets it after each request when it implements `ResettableInterface`, and in `dev` refuses to boot with one that keeps mutable state without implementing it.

## `AbstractStoppableEvent`

```php
namespace Waffle\Commons\EventDispatcher\Event;

abstract class AbstractStoppableEvent implements StoppableEventInterface
{
    private bool $propagationStopped = false;

    public function isPropagationStopped(): bool;
    public function stopPropagation(): void;
}
```

Inherit when your event needs an "early veto" pattern (e.g. a `RequestReceivedEvent` whose first listener can deny the entire request).

## Kernel-emitted events (Waffle conventions)

The `waffle-commons/waffle` kernel emits a small set of lifecycle events that listeners commonly subscribe to. The exact set is documented in [core.md](core.md); typical members include:

- `RequestReceivedEvent` — fired before middleware dispatch.
- `ResponseGeneratedEvent` — fired after middleware dispatch, before emission.
- `TerminateEvent` — fired after the response has been emitted to the client (heavy post-response work).

Application listeners typically tag their class with `#[AsEventListener]` and implement `__invoke(SpecificEvent $event)`.

## Worker-mode safety

- `EventDispatcher` is `final readonly`. No per-request state.
- `ListenerProvider` is registered once at boot and reused. Listeners themselves are expected to be stateless (or to reset between requests if they're registered as services on the container with `ResettableInterface`).
- Events are short-lived per request — they're created, dispatched, mutated, and discarded.

## Related

- [core.md](core.md) — kernel lifecycle events.
- [how-to/events.md](../how-to/events.md) — task-oriented event guide.
- [contracts.md](contracts.md) — `EventDispatcherInterface`, `EventListenerInterface`.
