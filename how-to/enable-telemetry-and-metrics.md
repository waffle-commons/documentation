# How to Enable Telemetry and Metrics

Waffle's observability ships in two independent, opt-in packages (RFC-005). `waffle-commons/telemetry` is an SDK-free Prometheus implementation: it exposes a fail-closed `/waffle-metrics` scrape endpoint and records request/cache/database metrics. `waffle-commons/telemetry-otel` is the OpenTelemetry bridge for distributed tracing — the only package that pulls in the OTel SDK. The framework core depends on neither; it speaks only the tracing/metrics contracts, whose no-op defaults make instrumentation free until you wire a real backend. This recipe enables both.

The template apps already wire all of this — what follows is the wiring you would write yourself (or read when adapting theirs).

## 1. Add the components

Metrics alone need only the SDK-free package:

```bash
composer require waffle-commons/telemetry
```

Add the OTel bridge **only if you want distributed tracing**:

```bash
composer require waffle-commons/telemetry-otel
```

For cumulative counters (request totals, cache hits), enable APCu — including under the worker SAPI:

```ini
; php.ini / a conf.d drop-in
apc.enabled=1
apc.enable_cli=1
```

Without APCu the wiring falls back to the no-op `NullMetricsRegistry`: live gauges (memory, GC) still render, but counters stay flat. The pool gauges render too, at zero: no shipped pool implements `PoolStatsInterface` yet.

## 2. Wire the metrics registry and the `/waffle-metrics` endpoint

Register a shared `MetricsRegistryInterface`, then install `MetricsMiddleware` early in the pipeline (it short-circuits `/waffle-metrics` before the application pipeline and applies its own fail-closed security):

```php
use Waffle\Commons\Contracts\Telemetry\Metrics\MetricsCollectorInterface;
use Waffle\Commons\Contracts\Telemetry\Metrics\MetricsRegistryInterface;
use Waffle\Commons\Contracts\Telemetry\Metrics\NullMetricsRegistry;
use Waffle\Commons\Telemetry\Collector\GcCollector;
use Waffle\Commons\Telemetry\Collector\MemoryCollector;
use Waffle\Commons\Telemetry\Collector\PoolUtilizationCollector;
use Waffle\Commons\Telemetry\Exporter\PrometheusExporter;
use Waffle\Commons\Telemetry\Metric\ApcuMetricStore;
use Waffle\Commons\Telemetry\Metric\MetricsRegistry;
use Waffle\Commons\Telemetry\Middleware\MetricsMiddleware;

$metricsRegistry = apcu_enabled()
    ? new MetricsRegistry(new ApcuMetricStore())
    : new NullMetricsRegistry();
$container->set(MetricsRegistryInterface::class, $metricsRegistry);

// Stateless collectors sampled at scrape time; the registry is also a collector
// (it exports the request/cache counters it has accumulated in APCu).
$collectors = [new MemoryCollector(), new GcCollector(), new PoolUtilizationCollector()];
if ($metricsRegistry instanceof MetricsCollectorInterface) {
    $collectors[] = $metricsRegistry;
}

$stack->add(middleware: new MetricsMiddleware(
    new PrometheusExporter($collectors),
    $responseFactory,   // PSR-17 ResponseFactoryInterface
    $streamFactory,     // PSR-17 StreamFactoryInterface
    $bearerToken,       // ?string — null = no token access
    $allowedIps,        // list<string> — exact REMOTE_ADDR values; [] = none
    $securityLogger,    // ?LoggerInterface — told of each refused bearer token
    $clientIp,          // ?ClientIpResolverInterface — names the client in that log behind trusted proxies
    $metricsRegistry,   // ?MetricsRegistryInterface — counts them: waffle_metrics_auth_denials_total
));
```

`/waffle-metrics` is **fail-closed**: a scrape is served only when it presents `Authorization: Bearer <token>` (constant-time `hash_equals`) **or** comes from an exact `REMOTE_ADDR` in `$allowedIps`. Anything else goes on to your application, which answers it as any path it does not know, so the endpoint's existence is never confirmed to an unauthorised caller. If the answer to your scrape is your 404 or your catch-all page, the token or the address was refused. With `null` and `[]`, nobody can scrape, the local host included. A bearer token that is presented and refused is logged and counted, so an alert on `waffle_metrics_auth_denials_total` shows someone guessing it.

The middleware holds the token to utils' key-material rule (`KeyMaterial::isStrong()` with
`MetricsMiddleware::MIN_TOKEN_BYTES`, 32): a weaker one throws `Waffle\Commons\Telemetry\Exception\InvalidMetricsTokenException`
when the middleware is built, so the application fails at boot. To fall back to no token instead, outside production,
check it with the same rule before you pass it, as the template apps do:

```php
use Waffle\Commons\Utils\Security\KeyMaterial;

$token = $config->getString('waffle.telemetry.metrics.token') ?? '';
$bearerToken = $token !== '' && KeyMaterial::isStrong($token) ? $token : null; // production: refuse the boot instead
```

Generate the token with `openssl rand -hex 32`.

### In the template apps

The skeleton and the workspace read the access rule from `config/app.yaml`; `/waffle-metrics` and the detailed
`/readyz` report share it:

```yaml
waffle:
  telemetry:
    metrics:
      token: '%env(METRICS_TOKEN)%'
      allowed_ips: []
```

Both are empty by default, so nobody is granted. To let a scraper in, either set `METRICS_TOKEN` (in production a
token that fails the key-material rule stops the boot; in `dev` and `test` it is ignored with a warning on the
security log, so it grants nothing), or list the scraper's exact address in `allowed_ips`.

**Behind a reverse proxy or a sidecar, use the token.** The allow-list compares the TCP peer (`REMOTE_ADDR`), which is
the proxy for every client. A request that carries a forwarding header (`Forwarded`, `X-Forwarded-For`, `X-Real-IP`,
`X-Forwarded-Host`, `X-Forwarded-Proto`) is never authorised by its address. A proxy that adds no forwarding header
still makes every client look like the proxy, so there, configure the token for the scraper and leave the allow-list
empty.

## 3. Record request metrics with `TracingMiddleware`

Install `TracingMiddleware` so every request records `waffle_http_requests_total{method,status}` and the `waffle_http_request_duration_seconds` summary — and opens the per-request root span (a no-op until you wire a real tracer in step 5):

```php
use Waffle\Commons\Telemetry\Middleware\TracingMiddleware;

$stack->add(middleware: new TracingMiddleware($tracer, $metricsRegistry, $tracePropagator));
```

It records the status it sees. An exception that passes through it is recorded as `500` and marks the span as an error, even when an `ErrorHandlerMiddleware` further out renders it as a 404 or a 422: the error renderer decides the status, outside this middleware. Add your error handler again right after it, so the application's exceptions become responses inside the span:

```php
$stack->add(middleware: new TracingMiddleware($tracer, $metricsRegistry, $tracePropagator));
// The ErrorHandlerMiddleware prepended at the top of the stack, a second time: the client's status is counted.
$stack->add(middleware: $errorHandler);
```

Keep the one at the top of the stack: it still catches a failure in the middlewares outside the span. The span then carries the rendered status rather than the exception; the error handler's log entry keeps the exception and its trace.

## 4. Scrape the endpoint

```bash
# with the bearer token, from anywhere
curl -s -H 'Authorization: Bearer <token>' https://your-app/waffle-metrics
# or, without a header, from an address listed in allowed_ips (no proxy in between)
curl -s http://your-app:8080/waffle-metrics
```

You get Prometheus text exposition (v0.0.4), e.g.:

```
# HELP waffle_memory_usage_bytes Current real memory used by the PHP worker, in bytes.
# TYPE waffle_memory_usage_bytes gauge
waffle_memory_usage_bytes 12582912
# TYPE waffle_http_requests_total counter
waffle_http_requests_total{method="GET",status="200"} 41
# TYPE waffle_gc_runs_total counter
waffle_gc_runs_total 7
```

Point a Prometheus `scrape_config` at the path:

```yaml
scrape_configs:
  - job_name: 'waffle'
    metrics_path: /waffle-metrics
    authorization:
      credentials: '<bearer-token>'   # omit only when scraping directly (no proxy) from an address in allowed_ips
    static_configs:
      - targets: ['your-app:8080']
```

## 5. Turn on distributed tracing (OTel)

Tracing is off by default — the no-op `NullTracer` adds ~zero overhead and emits no headers. Build the OTel bridge behind an environment toggle and inject the **one** tracer everywhere spans are opened:

```php
use Waffle\Commons\Contracts\Telemetry\NullTextMapPropagator;
use Waffle\Commons\Contracts\Telemetry\NullTracer;
use Waffle\Commons\Contracts\Telemetry\TracerInterface;
use Waffle\Commons\TelemetryOtel\Factory\OtelTracerFactory;
use Waffle\Commons\TelemetryOtel\Propagation\W3CTraceContextPropagator;

$tracer = new NullTracer();
$tracePropagator = new NullTextMapPropagator();
if (getenv('WAFFLE_TRACING') === 'otel') {
    $otelService = getenv('WAFFLE_SERVICE_NAME');
    $tracer = OtelTracerFactory::console(
        is_string($otelService) && $otelService !== '' ? $otelService : 'waffle',
    );
    $tracePropagator = new W3CTraceContextPropagator();
}
$container->set(TracerInterface::class, $tracer);
```

| Environment variable | Effect |
| :--- | :--- |
| `WAFFLE_TRACING=otel` | Mounts the OpenTelemetry bridge (`OtelTracerFactory::console`) + the W3C propagator. Any other value keeps the no-op default. |
| `WAFFLE_SERVICE_NAME` | The `service.name` tag on every span (defaults to `waffle`). |

`OtelTracerFactory::console()` exports each span as JSON to `php://stdout`, so a container's logs become a zero-dependency span collector (`docker logs <service>`). For production, build the tracer with `OtelTracerFactory::create($serviceName, $exporter)` and pass an OTLP exporter instead.

### Share one tracer for an end-to-end trace

The same `$tracer` must reach all three span sources so they nest into a single trace:

```php
// outbound HTTP client — injects `traceparent` onto outbound requests
$httpClient = new Client($responseFactory, $streamFactory, $ssrfGuard, $tracer, $tracePropagator);

// per-request root span (already wired in step 3)
$stack->add(middleware: new TracingMiddleware($tracer, $metricsRegistry, $tracePropagator));

// native DB query spans — every RFC-022 repository has a withTracer() wither
$users = (new SQLRepository($pool, UserRow::class, $compiler))->withTracer($tracer);
```

With this, an inbound request whose `traceparent` is extracted by `TracingMiddleware`, the `waffle.db.query` spans from the repositories, and the `http.client.request` span (which injects `traceparent` downstream) all join one distributed trace. The workspace app ships a two-service `waffle-upstream` → `waffle-downstream` demo (`WAFFLE_TRACING=otel`, `WAFFLE_SERVICE_NAME` per service) that proves the trace crosses the service boundary over `docker logs`.

## 6. (Optional) instrument the cache

Wrap any Waffle/PSR-16 cache to feed the cache-hit-ratio metrics:

```php
use Waffle\Commons\Telemetry\Cache\MeteredCache;

$cache = new MeteredCache($innerCache, $metricsRegistry);
// get() now records waffle_cache_hits_total / waffle_cache_misses_total
```

## How it works

- **Contract-first:** the core imports only the contracts; the OTel SDK lives solely in `telemetry-otel`, and the metrics package is SDK-free. See [Explanation: Contract-First Observability](../explanation/observability-telemetry.md).
- **Worker-safe metrics:** cumulative counters live in APCu shared memory (`ApcuMetricStore`), never on the worker heap, so one scrape aggregates every worker and `igor-php` stays clean.
- **W3C propagation:** outbound calls inject `traceparent`; `TracingMiddleware` extracts it inbound, so a trace continues across services.

See the [telemetry reference](../reference/telemetry.md) and the [telemetry-otel reference](../reference/telemetry-otel.md) for the full API surface.

> *Verified for Waffle Framework 0.1.0-beta8 running on PHP 8.5.13+.*
