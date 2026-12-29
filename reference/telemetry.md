# Telemetry Reference (`waffle-commons/telemetry`)

> **Release:** `0.1.0-beta8` &nbsp;|&nbsp; *SDK-free Prometheus metrics + tracing wiring (OBS-02, RFC-005, AXE5); the key-material rule on the scrape token*
> **Requires:** PHP 8.5.14+. Depends only on `waffle-commons/contracts`.
> **Suggests:** `ext-apcu` (with `apc.enable_cli` under the worker SAPI) for cumulative counters; without it the wiring falls back to the contract `NullMetricsRegistry`.

The SDK-free half of Waffle's observability stack: a Prometheus metrics implementation written from scratch (no OpenTelemetry, no third-party metrics library), the fail-closed `/waffle-metrics` scrape endpoint, the per-request tracing/metrics middleware, and the cache/repository instrumentation decorators. Distributed tracing is bound separately by the [`waffle-commons/telemetry-otel`](telemetry-otel.md) bridge; the tracing contracts and their no-op defaults live in [contracts](contracts.md).

For the architectural reasoning (why contract-first, why the SDK never enters the core, why metrics live in APCu), see [Explanation: Contract-First Observability](../explanation/observability-telemetry.md).

## Tracing contracts (in `waffle-commons/contracts`)

The framework core depends only on these interfaces and their inert defaults — they are documented here because they are the surface the telemetry components implement and the apps wire.

### `Waffle\Commons\Contracts\Telemetry\TracerInterface`

```php
public function startSpan(
    string $name,
    SpanKind $kind = SpanKind::Internal,
    ?SpanContextInterface $parent = null,
): SpanInterface;
public function currentContext(): ?SpanContextInterface;
```

When `$parent` is null the current active context is used as the parent; otherwise the span starts from the supplied (typically remote) context. The default `Waffle\Commons\Contracts\Telemetry\NullTracer` returns a `NullSpan` and never has an active context.

### `Waffle\Commons\Contracts\Telemetry\SpanInterface`

```php
public function setAttribute(string $key, string|int|float|bool $value): void; // OTel semantic-convention key
public function recordException(Throwable $exception): void;                    // does NOT end the span
public function setStatus(SpanStatus $status): void;
public function context(): SpanContextInterface;
public function end(): void;                                                    // idempotent
```

The idiom is `try { … } finally { $span->end(); }`. Default `NullSpan` — every method is a no-op.

### `Waffle\Commons\Contracts\Telemetry\SpanContextInterface`

The immutable W3C identity of a span: `traceId(): string` (32-hex), `spanId(): string` (16-hex), `traceFlags(): int`, `traceState(): string`, `isValid(): bool`, and `toTraceparent(): string` (`00-<trace>-<span>-<flags>`). Default `NullSpanContext` is the all-zero, never-valid context.

### `Waffle\Commons\Contracts\Telemetry\TextMapPropagatorInterface`

```php
/** @param array<string, string> $carrier  @param-out array<string, string> $carrier */
public function inject(SpanContextInterface $context, array &$carrier): void;
/** @param array<string, string> $carrier */
public function extract(array $carrier): ?SpanContextInterface;
```

Default `NullTextMapPropagator` injects nothing and extracts nothing. The real W3C propagator ships in [telemetry-otel](telemetry-otel.md).

### Enums

- `Waffle\Commons\Contracts\Telemetry\Enum\SpanKind: string` — `Internal 'internal'` (default), `Server 'server'`, `Client 'client'`, `Producer 'producer'`, `Consumer 'consumer'`.
- `Waffle\Commons\Contracts\Telemetry\Enum\SpanStatus: string` — `Unset 'unset'` (default), `Ok 'ok'`, `Error 'error'`.

## Metrics contracts (in `waffle-commons/contracts`)

### `Waffle\Commons\Contracts\Telemetry\Metrics\MetricsRegistryInterface`

```php
/** @param array<string, string> $labels */
public function increment(string $name, float $value = 1.0, array $labels = []): void; // monotonic counter
public function observe(string $name, float $value, array $labels = []): void;          // a value observed; stored as a summary (sum + count), not a histogram
public function gauge(string $name, float $value, array $labels = []): void;            // absolute point-in-time value
```

Implementations MUST keep cumulative state out of the resident worker heap (e.g. APCu). Default `Waffle\Commons\Contracts\Telemetry\Metrics\NullMetricsRegistry` — records nothing.

### `Waffle\Commons\Contracts\Telemetry\Metrics\MetricsCollectorInterface`

```php
/** @return iterable<MetricSample> */
public function collect(): iterable;
```

A scrape-time source of samples. Collectors are stateless: they read live values when `collect()` is called.

### `Waffle\Commons\Contracts\Telemetry\Metrics\MetricSample`

`final readonly` — one export-ready reading:

```php
public function __construct(
    public string $name,
    public MetricType $type,
    public float $value,
    public array $labels = [],     // array<string, string>
    public string $help = '',
);
```

### `Waffle\Commons\Contracts\Telemetry\Metrics\PoolStatsInterface`

Live connection-pool utilisation, sampled for the endpoint: `activeLeases(): int`, `idleConnections(): int`, `capacity(): int`. **No pool shipped in `0.1.0-beta8` implements it**, so `PoolUtilizationCollector` reports zeros until an application binds its own implementation; a pool may implement it in a later minor without breaking anything. A snapshot never breaks `activeLeases() + idleConnections() <= capacity()`.

### `Waffle\Commons\Contracts\Telemetry\Metrics\Enum\MetricType: string`

`Counter 'counter'` · `Gauge 'gauge'`. There is no `Histogram` case: the enum is open, so a later v1.x minor may add one (a bucketed histogram would come with a sample shape that carries its buckets), and code that matches on it keeps a default arm. See `contracts/BC-POLICY.md`.

## Metrics registry — `Waffle\Commons\Telemetry\Metric\MetricsRegistry`

`final readonly` implementation of **both** `MetricsRegistryInterface` and `MetricsCollectorInterface`.

```php
public function __construct(private MetricStoreInterface $store);

public function increment(string $name, float $value = 1.0, array $labels = []): void; // store->add(Counter key)
public function gauge(string $name, float $value, array $labels = []): void;            // store->set(Gauge key)
public function observe(string $name, float $value, array $labels = []): void;          // <name>_sum + <name>_count counters
public function collect(): iterable;                                                    // store snapshot → MetricSamples
```

- Stateless: every cumulative value lives in the injected `MetricStoreInterface`, never on the worker heap, so one scrape reflects every worker.
- `observe()` is recorded as a **summary** — a `<name>_sum` (Counter) plus a `<name>_count` (Counter) — so a mean is derivable downstream.
- The metric descriptor (name, type, labels) is JSON-encoded into the store key (labels `ksort`ed for a stable key), so it can be faithfully reconstructed during `collect()`; a malformed key is silently dropped.

## Metric store — `Waffle\Commons\Telemetry\Metric\MetricStoreInterface`

```php
public function add(string $key, float $delta): void; // absent key treated as 0
public function set(string $key, float $value): void;
/** @return array<string, float> */
public function snapshot(): array;
```

Shared, worker-safe storage (opaque key → float). The production binding keeps values in instance-shared memory, never on the resident worker heap, so counters survive across requests.

### `Waffle\Commons\Telemetry\Metric\ApcuMetricStore`

`final readonly` APCu binding. Counters live in the host's shared memory, so one scrape adds up every worker of the instance.

```php
public const int DEFAULT_MAX_SERIES = 10_000;
public const string DROPPED_METRIC = 'waffle_metrics_series_dropped_total';

public function __construct(
    private string $prefix = 'wfl_metric:',
    private int $maxSeries = self::DEFAULT_MAX_SERIES,
);
public static function isAvailable(): bool;
```

- Requires `ext-apcu` (with `apc.enable_cli` under the worker SAPI). Gate the wiring on `isAvailable()`, never on `apcu_enabled()`, which is a fatal error without the extension, and fall back to `NullMetricsRegistry`.
- Every write is atomic across the workers (*since `0.1.0-beta8`*): two workers that count at the same time lose no increment.
- `$maxSeries` bounds the distinct series, that is, each metric name with its label values. Once every slot is taken, a write to a new series is dropped and counted: the store is itself a collector and exports `waffle_metrics_series_dropped_total`. A dropped-writes counter that moves means a label takes too many values.
- The instance fields are immutable configuration, so the store is stateless from the worker's view.

## Collectors (`Waffle\Commons\Telemetry\Collector\…`)

All `final readonly`, all `MetricsCollectorInterface`. They sample live values at scrape time and hold no state.

| Collector | Constructor | Emitted samples |
| :--- | :--- | :--- |
| `MemoryCollector` | `()` | `waffle_memory_usage_bytes` (Gauge), `waffle_memory_peak_bytes` (Gauge) — real memory via `memory_get_usage(true)` / `memory_get_peak_usage(true)` |
| `GcCollector` | `()` | `waffle_gc_runs_total` (Counter), `waffle_gc_collected_total` (Counter), `waffle_gc_roots` (Gauge) — from `gc_status()` |
| `PoolUtilizationCollector` | `(?PoolStatsInterface $pool = null)` | `waffle_db_pool_active` (Gauge), `waffle_db_pool_idle` (Gauge), `waffle_db_pool_capacity` (Gauge) — zeros: no shipped pool implements `PoolStatsInterface` |

The request middleware also feeds dynamic series into the registry (which is itself a collector):

- `waffle_http_requests_total` (Counter, labels `method`, `status`);
- `waffle_http_request_duration_seconds` summary (`_sum` + `_count`, label `method`).

## Exporter — `Waffle\Commons\Telemetry\Exporter\PrometheusExporter`

`final readonly`. Renders the samples of a set of collectors into the Prometheus text exposition format (v0.0.4) — no SDK required.

```php
public const string CONTENT_TYPE = 'text/plain; version=0.0.4; charset=utf-8';

/** @param iterable<MetricsCollectorInterface> $collectors */
public function __construct(private iterable $collectors);

public function render(): string;
```

`# HELP` / `# TYPE` are emitted once per metric name; labels are escaped; values are rendered in fixed notation with trailing zeros trimmed (`42.0` → `42`, `0.012000` → `0.012`). Stateless.

## Metrics endpoint middleware — `Waffle\Commons\Telemetry\Middleware\MetricsMiddleware`

`final readonly`, PSR-15. Serves the scrape endpoint; **fail-closed**.

```php
public const string PATH = '/waffle-metrics';

/** Bearer tokens presented and refused. */
public const string DENIALS_METRIC = 'waffle_metrics_auth_denials_total';

/** The fewest bytes of key material a bearer token must carry. */
public const int MIN_TOKEN_BYTES = 32;

/**
 * @param list<string> $allowedIps Exact `REMOTE_ADDR` values permitted to scrape.
 * @param LoggerInterface|null $logger The SECURITY channel: told of each refused bearer token.
 * @param ClientIpResolverInterface|null $clientIp Names the client in that log behind trusted proxies.
 * @param MetricsRegistryInterface|null $metrics Counts them, as DENIALS_METRIC.
 *
 * @throws InvalidMetricsTokenException A token the key-material rule refuses, the empty token included.
 */
public function __construct(
    private PrometheusExporter $exporter,
    private ResponseFactoryInterface $responseFactory,   // PSR-17
    private StreamFactoryInterface $streamFactory,       // PSR-17
    #[\SensitiveParameter]
    private ?string $bearerToken = null,
    private array $allowedIps = [],
    private ?LoggerInterface $logger = null,
    private ?ClientIpResolverInterface $clientIp = null,
    private ?MetricsRegistryInterface $metrics = null,
);
```

- A request to `/waffle-metrics` is answered (`200`, `Content-Type: text/plain; version=0.0.4`) only when it presents `Authorization: Bearer <token>` (compared with `hash_equals()`) **or** comes from an allow-listed `REMOTE_ADDR`. Any other request to it goes on to `$handler`, so the application answers it as it answers any path it does not know (the router's `404`, a catch-all route's page, a `401` for a token its authentication refuses), and nothing reveals that the endpoint exists (mirrors AXE0 `LEAK-03`; the middleware answered a `404` of its own before `0.1.0-beta8`).
- **Token strength.** The token must pass utils' key-material rule (`KeyMaterial::isStrong()` with `MIN_TOKEN_BYTES`, see [utils.md](utils.md#keymaterial--the-rule-for-a-configured-secret)): at least 32 bytes of key material once a hex or base64 token is decoded, at least 10 distinct bytes, no repeated 8-byte sequence, no `changeme` placeholder. Any other token, the empty string included, is refused at construction with `Waffle\Commons\Telemetry\Exception\InvalidMetricsTokenException` (an `\InvalidArgumentException` implementing `WaffleExceptionInterface`; its message states the rule and never repeats the token), so a weak token fails at boot; 32 hex characters (16 bytes) are refused. `null` (the default) disables token access and is still accepted (*since `0.1.0-beta8`*). Generate one with, for example, `openssl rand -hex 32`.
- **The IP allow-list trusts the TCP peer alone.** A request carrying a proxy-forwarding header (`Forwarded`, `X-Forwarded-For`, `X-Real-IP`, `X-Forwarded-Host`, `X-Forwarded-Proto`) is never authorised by its `REMOTE_ADDR`; it needs the bearer token. Behind a reverse proxy or a same-host sidecar, the peer is the proxy for every client, and a proxy that adds no forwarding header still makes every client look like the proxy: there, configure the token for the scraper and leave `allowedIps` empty.
- **A refused token is reported.** Given a `logger` and a `metrics` registry, a request whose bearer token is refused is logged as a warning with the path, the client (`ip`) and the TCP peer (`peer`), never the header, and counted as `waffle_metrics_auth_denials_total`. A request that presents no token is not (*since `0.1.0-beta8`*).
- With both `bearerToken === null` and `allowedIps === []`, no request is ever authorised — fail-closed by construction.
  This is the template apps' default (`waffle.telemetry.metrics.token` and `allowed_ips` empty, see
  [Configuration Keys](configuration-keys.md#telemetry-access--metrics-and-the-readiness-report)); they hold
  `METRICS_TOKEN` to the same key-material rule before passing it, to refuse a weak token in French in production
  and to ignore it with a warning outside production.
- Every other path passes straight through to `$handler`. Stateless.

## Tracing/metrics middleware — `Waffle\Commons\Telemetry\Middleware\TracingMiddleware`

`final readonly`, PSR-15. Opens the per-request root span and records request count + duration.

```php
public function __construct(
    private TracerInterface $tracer = new NullTracer(),
    private MetricsRegistryInterface $metrics = new NullMetricsRegistry(),
    private TextMapPropagatorInterface $propagator = new NullTextMapPropagator(),
);
```

- Opens an `http.request` span (`SpanKind::Server`), tagged `http.request.method` and `url.path`. If the inbound request carries a `traceparent` header it is handed to `propagator->extract()` and used as the parent, so this service continues the caller's distributed trace.
- On the way out it sets `http.response.status_code` and a `SpanStatus` (`Error` for `>= 500`, else `Ok`); on a thrown error it records the exception, sets `Error`, and re-throws — the span is always `end()`ed in `finally`.
- Records `waffle_http_requests_total{method,status}` and observes `waffle_http_request_duration_seconds{method}`. Safe to install with the no-op defaults; cumulative state lives in the registry's shared store.

## Cache instrumentation — `Waffle\Commons\Telemetry\Cache\MeteredCache`

`final readonly` decorator over any `Waffle\Commons\Contracts\Cache\CacheInterface` (Waffle/PSR-16), recording cache hit/miss counters for the hit-ratio.

```php
public function __construct(
    private CacheInterface $inner,
    private MetricsRegistryInterface $metrics = new NullMetricsRegistry(),
);
```

`get()` judges hit vs miss with `has()` (so the stored value is never captured into a `mixed` local), incrementing `waffle_cache_hits_total` or `waffle_cache_misses_total`; every other PSR-16 operation delegates untouched. Stateless.

It implements `ResettableInterface`, because the container resets the services it holds and it holds the decorator: `reset()` forwards to the inner cache when that one is resettable. The `array` adapter is therefore emptied at the end of each request behind the decorator too; `file` and `redis` keep their entries (see [cache](cache.md#adapters)).

## Repository instrumentation — `Waffle\Commons\Telemetry\Repository\TracingRepositoryDecorator`

`final readonly` decorator over any RFC-022 `RepositoryInterface<T>`, emitting a `waffle.db.query` `SpanKind::Client` span around each read (`find`, `findOne`, `stream`).

```php
/**
 * @template T of object
 * @implements RepositoryInterface<T>
 * @param RepositoryInterface<T> $inner
 */
public function __construct(
    private RepositoryInterface $inner,
    private TracerInterface $tracer = new NullTracer(),
    private string $system = 'sql',
);
```

Each span is tagged `db.system` and `db.operation`; a failure records the exception, sets `SpanStatus::Error`, and re-throws (the span is always `end()`ed). Stateless and holds no record state.

> **Note — native vs decorator:** the `data` component already traces its repositories *natively* via its own `QueryTracer` + a `withTracer(TracerInterface)` wither on every repository (see the [data reference](data.md)), so `TracingRepositoryDecorator` is the alternative for wrapping a repository you cannot reconfigure — both emit the same `waffle.db.query` CLIENT span.

## Dev profiler headers — `Waffle\Commons\Telemetry\Middleware\ProfilerHeadersMiddleware`

*Added in `0.1.0-beta7` (DXP-01, RFC-018 §3.2).* A PSR-15 middleware for **debug mode only**: the headers
disclose internals, so the skeleton adds it only when `$debug` is true, which `AppKernelFactory` refuses in
production (RFC-018 §4).

```php
final readonly class ProfilerHeadersMiddleware implements MiddlewareInterface
{
    public const string TIME_HEADER = 'X-Waffle-Time';
    public const string MEMORY_HEADER = 'X-Waffle-Memory';
    public const string QUERIES_HEADER = 'X-Waffle-Queries';
    public const string SERVER_TIMING_HEADER = 'Server-Timing';

    public function __construct(private ?QueryCountingTracer $queries = null) {}
}

final class QueryCountingTracer implements TracerInterface, ResettableInterface
{
    public const string QUERY_SPAN = 'waffle.db.query';

    public function __construct(private readonly TracerInterface $tracer) {}
    public function queryCount(): int;   // queries since the last reset(): the current request
}
```

- `X-Waffle-Time` — the time the request took through the middlewares inside this one, in ms; the skeleton
  places it first, so it covers the whole pipeline and error responses carry the headers too.
  `Server-Timing: app;dur=…` repeats it for browser devtools.
- `X-Waffle-Memory` — the worker's current memory once the request is answered, in MiB. Not the peak: the
  peak is process-wide in a worker, and resetting it per request would corrupt the one `/waffle-metrics`
  reports.
- `X-Waffle-Queries` — present when the middleware gets a `QueryCountingTracer`. That tracer decorates the
  registered `TracerInterface`, forwards every span, and counts the `waffle.db.query` spans the data layer
  opens per query, so it counts what the traces show: queries run through a repository given this tracer
  (`withTracer()`). Raw PDO on a pooled connection opens no span and is not counted.

```console
$ curl -si http://localhost/hello/ada | grep -iE '^(x-waffle|server-timing)'
# illustrative values: they vary with the request and the host
X-Waffle-Time: 3.2ms
X-Waffle-Memory: 6.4MiB
Server-Timing: app;dur=3.2
X-Waffle-Queries: 0
```

## Support — `Waffle\Commons\Telemetry\Support\Coerce` (deprecated)

> **Deprecated since `0.1.0-beta8`, removed in `1.0.0-RC1`.** The helpers take `mixed`, which the coding standard
> forbids, and nothing in the package uses them any more. Narrow the value in place instead: an `is_*()` check on
> the value, or on its array slot.

A tiny static type-coercion helper for the inherently-`mixed` returns of APCu and `json_decode()`. Each method takes a `mixed` parameter, narrows it with `is_*()` (or `array_filter` with a typed predicate) and returns the typed fallback (`0.0`, `''`, `[]`) when the value is of another type. Only its own test calls it now: `toFloat()`, `toString()`, `toArray()`, `toStringList()`, `toStringMap()`.

## Worker-safety contract

Every class in the component is `final readonly` with no accumulating field, except `Profiler\QueryCountingTracer`, whose per-request query count is cleared by `reset()` (it implements `ResettableInterface` directly); the only cumulative state — the metric counters — lives in APCu, outside the worker heap. The component passes the `igor-php` worker-mode audit with zero findings.

> *Verified for Waffle Framework 0.1.0-beta8 running on PHP 8.5.14+.*
