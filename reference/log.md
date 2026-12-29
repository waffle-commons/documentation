# Log Reference (`waffle-commons/log`)

> **Release:** `0.1.0-beta8` &nbsp;|&nbsp; *An exception in the context is described; one bad byte no longer costs the record*
> **PSR Compliance:** PSR-3 (`Psr\Log\LoggerInterface`, `AbstractLogger`)

PSR-3 logger that emits JSON-formatted records to a stream. Optimised for Docker / Kubernetes deployments where logs are collected from `stdout` / `stderr`.

## Surface

| Class | Role |
| :--- | :--- |
| `Waffle\Commons\Log\StreamLogger` | PSR-3 logger writing JSON lines to a stream. |
| `Waffle\Commons\Log\Channel\LogChannel` | Final class of `public const string` channel identifiers. |

## `StreamLogger` — constructor

```php
namespace Waffle\Commons\Log;

final class StreamLogger extends AbstractLogger
{
    public function __construct(
        private(set) readonly string $streamPath  = 'php://stderr',
        private(set) readonly string $channel     = LogChannel::APP,
        private(set) readonly int    $permissions = 0o644,
    );
}
```

| Parameter | Default | Meaning |
| :--- | :--- | :--- |
| `streamPath` | `php://stderr` | Any fopen-able stream. `php://stdout`, `php://stderr`, a file path. |
| `channel` | `LogChannel::APP` | Channel name written into every record. |
| `permissions` | `0644` | UNIX mode set on the file each time a logger opens it, whether it existed or not. Not applied to `php://*` streams. |

The constructor opens the stream in `ab` mode (append-binary). If the stream cannot be opened, `Psr\Log\InvalidArgumentException` is thrown.

## Record shape

Every line is a single JSON object — newline-delimited, Monolog-shaped, log-collector friendly:

```json
{
  "channel":    "app",
  "message":    "Order #42 created",
  "context":    { "order_id": 42, "user_id": 7 },
  "level":      200,
  "level_name": "INFO",
  "datetime":   "2026-03-22T11:42:00.000+00:00",
  "extra":      []
}
```

| Field | Source |
| :--- | :--- |
| `channel` | The channel passed to the constructor. |
| `message` | The interpolated message (PSR-3 placeholder substitution). |
| `context` | The context array passed by the caller; an empty one is written `[]`. A `Throwable` value is described, see below. |
| `level` | Monolog's integer for the PSR-3 level (`debug=100`, `info=200`, `notice=250`, `warning=300`, `error=400`, `critical=500`, `alert=550`, `emergency=600`; unknown level → `0`). |
| `level_name` | The upper-cased PSR-3 level string (`DEBUG` … `EMERGENCY`). |
| `datetime` | `new DateTimeImmutable()->format(DateTimeInterface::RFC3339_EXTENDED)` (millisecond precision). |
| `extra` | Always `[]` — placeholder for future extensibility. |

The record is serialised with `json_encode()`, slashes and Unicode left readable. A byte that is not valid UTF-8, in the message or in any context value, becomes `U+FFFD` (since `0.1.0-beta8`). When the context still cannot be encoded (a recursion, a resource, `NAN`, an object whose `jsonSerialize()` throws), the logger does not throw: the record keeps its channel, level, message and date, and its `context` is replaced by one entry, `{"log_error": "Log Serialization Failed: …"}`. During placeholder interpolation, only scalar-castable context values (non-arrays; objects with `__toString()`) are substituted into the message.

**A `Throwable` in the context** (since `0.1.0-beta8`) is written as an object with its `class`, `message`, `code`, `file`, `line`, `trace` and `previous`; `json_encode()` alone would give `{}`. The trace keeps the first 20 frames (`StreamLogger::MAX_TRACE_FRAMES`), without the arguments of the calls, which may hold credentials, and `previous` follows 5 causes at most (`StreamLogger::MAX_PREVIOUS_DEPTH`).

## `LogChannel` — predefined channels

```php
namespace Waffle\Commons\Log\Channel;

final class LogChannel
{
    public const string APP      = 'app';    // userland (controllers, services)
    public const string CORE     = 'core';   // framework internals (kernel, container, boot)
    public const string HTTP     = 'http';   // request/response/routing errors
    public const string SECURITY = 'sec';    // auth, ABAC, CSRF denials
    public const string AUDIT    = 'audit';  // compliance / critical business events
}
```

Using the constants prevents typos and keeps the channel set discoverable. Application-defined channels are still allowed — just declare them in your own constant class.

## Typical instantiation

```php
use Waffle\Commons\Log\StreamLogger;
use Waffle\Commons\Log\Channel\LogChannel;

$appLogger      = new StreamLogger();                                          // app, php://stderr
$securityLogger = new StreamLogger(channel: LogChannel::SECURITY);
$auditLogger    = new StreamLogger(streamPath: '/var/log/audit.log',
                                   channel: LogChannel::AUDIT,
                                   permissions: 0o600);
```

The skeleton builds every logger through `App\Factory\LoggerFactory::create($channel)`, so all channels share one destination: `php://stderr`, or the stream or file that the `WAFFLE_LOG_STREAM` process variable names. The security middlewares write to the `SECURITY` channel, the kernel and the runtime to `CORE`.

## Worker-mode safety

- The stream resource is opened once in the constructor and reused across all `log()` calls.
- No buffering at the PHP level — every record is written and (for `php://stderr` / `php://stdout`) flushed by the SAPI.
- Nothing changes after the constructor: the parameters are `readonly`, and the stream is never replaced.

## PSR-3 placeholder interpolation

Standard PSR-3 interpolation is supported:

```php
$logger->info('User {id} signed in from {ip}', ['id' => 42, 'ip' => '203.0.113.7']);
// → message: "User 42 signed in from 203.0.113.7"
//   context: { "id": 42, "ip": "203.0.113.7" }
```

Placeholders are also retained in `context` for structured-log consumers (Loki, Splunk, Elasticsearch).

## Related

- [contracts.md](contracts.md) — PSR-3 `LoggerInterface` is the contract.
- [how-to/error-handling.md](../how-to/error-handling.md) — how `ErrorHandlerMiddleware` uses the logger.
