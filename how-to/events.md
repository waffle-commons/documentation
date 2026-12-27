# How to Use Events (PSR-14)

Waffle provides a fully decoupled event system based on the PSR-14 standard.

## Creating an Event

An event in Waffle is a simple PHP object. It can optionally implement `Psr\EventDispatcher\StoppableEventInterface` if you want to allow listeners to stop propagation.

```php
namespace App\Event;

class UserRegisteredEvent
{
    public function __construct(
        public readonly string $email,
        public readonly \DateTimeImmutable $registeredAt,
    ) {}
}
```

## Creating a Listener

A listener is a class that implements the marker `Waffle\Commons\Contracts\EventDispatcher\EventListenerInterface` (it declares no method) and carries the `#[AsEventListener]` attribute, on the class or on a method. Discovery ignores a class without both. In the skeleton, put it under `src/EventListener` (`waffle.paths.event_listeners`), or generate it with its event: `bin/waffle make:event-pair`.

Discovery builds each listener once, at boot, with no constructor argument. See [Listeners live as long as the worker](#listeners-live-as-long-as-the-worker).

### Using Attribute on a Method

This is the recommended way to create a listener. The event type is automatically resolved from the method's first parameter type hint.

```php
use Waffle\Commons\Contracts\EventDispatcher\EventListenerInterface;
use Waffle\Commons\EventDispatcher\Attribute\AsEventListener;
use App\Event\UserRegisteredEvent;

final readonly class WelcomeEmailListener implements EventListenerInterface
{
    #[AsEventListener(priority: 10)]
    public function onUserRegistered(UserRegisteredEvent $event): void
    {
        // Send welcome email...
    }
}
```

### Using Attribute on a Class

If you put the attribute on the class, the listener provider picks the handler in this order:

1. the method the attribute names (`method: 'handle'`);
2. else `__invoke()`;
3. else the class's only public instance method (magic `__*` methods do not count).

The handler must be a public instance method. The event is the attribute's `event`, else the class or interface the handler's first parameter is typed with.

```php
#[AsEventListener(event: UserRegisteredEvent::class, method: 'handle')]
final readonly class LoggerListener implements EventListenerInterface
{
    public function handle(UserRegisteredEvent $event): void
    {
        // Log user registration...
    }
}
```

Since `0.1.0-beta8`, `ListenerProvider::register()` throws `Waffle\Commons\EventDispatcher\Exception\InvalidListenerException` (a `\LogicException`) for an attribute it cannot resolve, instead of skipping it: a named method the class does not declare, or one that is not a public instance method; a class-level attribute without `method` or `__invoke()` on a class with zero or several public methods; or no `event` and a first parameter that is missing, builtin, a union or an intersection. Registration runs at boot, so such a listener stops the boot with a message naming it.

## Listeners live as long as the worker

The same listener object serves every request of its worker. Keep it stateless (`final readonly class`) where you can. When it must keep something during a request, implement `Waffle\Commons\Contracts\Service\ResettableInterface` and clear it in `reset()`: discovery registers the listener in the container (*since `0.1.0-beta8`*), which resets it after each request. In `dev`, a listener that holds mutable state without implementing it stops the boot.

```php
final class AuditTrailListener implements EventListenerInterface, ResettableInterface
{
    /** @var list<string> */
    private array $emails = [];

    #[AsEventListener]
    public function onUserRegistered(UserRegisteredEvent $event): void
    {
        $this->emails[] = $event->email;
    }

    #[\Override]
    public function reset(): void
    {
        $this->emails = [];
    }
}
```

## Dispatching an Event

To dispatch an event, inject the `EventDispatcherInterface` into your service or controller:

```php
use Waffle\Commons\Contracts\EventDispatcher\EventDispatcherInterface;
use App\Event\UserRegisteredEvent;

class RegistrationService
{
    public function __construct(
        private EventDispatcherInterface $dispatcher
    ) {}

    public function register(string $email): void
    {
        // ... registration logic ...

        $this->dispatcher->dispatch(new UserRegisteredEvent($email, new \DateTimeImmutable()));
    }
}
```

## Core Kernel Events

Waffle dispatches several events during the request lifecycle:

| Event Class | Dispatch Time | Purpose |
|-------------|---------------|---------|
| `Waffle\Event\RequestReceivedEvent` | Before Middleware | Modify the incoming request. |
| `Waffle\Event\ResponseGeneratedEvent` | After Middleware | Modify the outgoing response. |
| `Waffle\Event\TerminateEvent` | After Response Emission | Perform heavy background tasks. |
