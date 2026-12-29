# Tutorial: First Steps with Async Work and Telemetry (`0.1.0-beta8`)

In this lesson you will take work **off the user-perceived latency path** with Waffle's finish-request deferral (`waffle-commons/async`), then make the resident worker **observable**: you will scrape the Prometheus `/waffle-metrics` endpoint, watch its counters grow, and read the memory gauges that prove the worker stays flat between requests.

**You will need:** a running skeleton project — steps 1 and 2 of [Your First Secured CRUD Endpoint](first-secured-crud-endpoint.md) get you there. This lesson writes nothing to the database.

## 1. The problem, felt first

Some handler work does not change the response: an audit line, a webhook, a confirmation mail. Done inline, the user waits for it anyway. Waffle's answer is **finish-request deferral**: queue the work during the request, run it *after* the response has been flushed to the client — on the same worker, before it accepts the next request. Not a background queue; a latency trick with strict rules.

Keep a second terminal streaming the worker's logs for the whole lesson:

```bash
docker compose logs -f php
```

## 2. Write a deferred task

A task implements `Waffle\Commons\Contracts\Async\DeferredTaskInterface`: a `run()` that does the work and a `name()` used in the runner's failure logs. It must be **self-contained and worker-safe** — it carries everything it needs, so make it `final readonly`. Create `src/Async/BuildReportTask.php`:

```php
<?php

declare(strict_types=1);

namespace App\Async;

use Psr\Log\LoggerInterface;
use Waffle\Commons\Contracts\Async\DeferredTaskInterface;

final readonly class BuildReportTask implements DeferredTaskInterface
{
    public function __construct(
        private LoggerInterface $logger,
        private string $reportId,
    ) {}

    #[\Override]
    public function run(): void
    {
        // Stand-in for short post-response work (audit write, webhook, mail).
        // The sleep exists ONLY so you can observe the timing in this lesson —
        // real deferred tasks should be much shorter than this.
        sleep(1);
        $this->logger->info("[report] built after the response was sent: {$this->reportId}");
    }

    #[\Override]
    public function name(): string
    {
        return 'tutorial.report';
    }
}
```

## 3. Defer it from a handler

The skeleton's `AppKernelFactory` already registers the runner under the `TaskRunnerInterface` contract and subscribes its flush listener to `TerminateEvent` — so a controller only needs to inject the contract and call `defer()`. Create `src/Controller/ReportController.php`:

```php
<?php

declare(strict_types=1);

namespace App\Controller;

use App\Async\BuildReportTask;
use Psr\Http\Message\ResponseInterface;
use Waffle\Commons\Contracts\Async\TaskRunnerInterface;
use Waffle\Commons\Contracts\Routing\Attribute\Route;
use Waffle\Commons\Contracts\Routing\Constant as Routing;
use Waffle\Commons\Contracts\Security\Attribute\PublicAccess;
use Waffle\Commons\Log\Channel\LogChannel;
use Waffle\Commons\Log\StreamLogger;
use Waffle\Core\BaseController;

#[Route(path: '/', name: 'reports_')]
final class ReportController extends BaseController
{
    #[Route(path: 'reports/run', methods: [Routing::METHOD_GET], name: 'run')]
    #[PublicAccess]
    public function run(TaskRunnerInterface $runner): ResponseInterface
    {
        $runner->defer(new BuildReportTask(
            logger: new StreamLogger(channel: LogChannel::APP),
            reportId: 'daily-' . date('Y-m-d'),
        ));

        // The task has only been QUEUED — nothing has run yet.
        return $this->jsonResponse(data: [
            'deferred' => true,
            'pending' => $runner->pending(),
        ]);
    }
}
```

## 4. Watch the response beat the work

Time the request:

```bash
curl -sk -w '\ntime_total: %{time_total}s\n' https://localhost/reports/run
```

**Expected result:** the response arrives long before the second is over —

```json
{"deferred":true,"pending":1}
```

— and `time_total` shows a fraction of a second, even though the task sleeps for a full one (the first call takes longer: the development image compiles the new classes). Roughly one second **later**, the `[report] built after the response was sent: daily-…` line appears in your log terminal. That is the whole feature in one observation: the client got its answer, *then* the worker did the deferred work in its own `Fiber`, and only afterwards accepted its next request.

Three rules keep this honest:

- **Budget.** Each request may defer at most 64 tasks; the 65th `defer()` throws a `DeferralBudgetExceededException`. That exception is a design signal, not a limit to raise: a request deferring dozens of tasks is a batch job, and batch jobs belong in a real queue.
- **Isolation.** A task that throws is logged and skipped — siblings still run, and nothing reaches the client (the response is long gone).
- **Reset.** The runner is request-scoped and `Resettable`: the kernel empties it between worker iterations, so deferred work never bleeds from one request into the next.

## 5. Scrape `/waffle-metrics` — and meet a closed door

The skeleton also wires `waffle-commons/telemetry`: an SDK-free Prometheus endpoint served by `MetricsMiddleware` at the very front of the pipeline. Try it from your host machine:

```bash
curl -sk https://localhost/waffle-metrics
```

**Expected result: no metrics.** You get the answer of the skeleton's catch-all route, `{"gateway":"Waffle","intercepted_path":"/waffle-metrics",…}`, exactly as for a path nobody declared: ask for `https://localhost/nothing-here` and compare. The endpoint is **fail-closed**: a scrape is served only with the configured bearer token or from an exact address listed in `waffle.telemetry.metrics.allowed_ips`; any other request goes on to the application, so an unauthorized caller cannot even tell the endpoint exists. A wrong bearer token gets what it gets on any other path: the application's own `401`. The skeleton configures neither, so out of the box nobody can scrape, not even from inside the container.

Give yourself a token. Generate one:

```bash
openssl rand -hex 32
```

Put it in the skeleton's `.env` as `METRICS_TOKEN=<your-token>`: `config/app.yaml` reads it into `waffle.telemetry.metrics.token`. The token must pass the framework's key-material rule (32 bytes of key material once hex or base64 is decoded, with no repeated pattern); `openssl rand -hex 32` always does. In `dev` a weaker one is ignored with a warning on the security log, so it grants nothing; in production it stops the boot. Restart the worker so it reads the new value, then scrape with the header:

```bash
docker compose restart php
curl -sk -H "Authorization: Bearer <your-token>" https://localhost/waffle-metrics
```

**Expected result:** Prometheus text exposition, along these lines:

```
# HELP waffle_memory_usage_bytes Current real memory used by the PHP worker, in bytes.
# TYPE waffle_memory_usage_bytes gauge
waffle_memory_usage_bytes 12582912
# TYPE waffle_http_requests_total counter
waffle_http_requests_total{method="GET",status="200"} 3
# TYPE waffle_gc_runs_total counter
waffle_gc_runs_total 1
```

## 6. Read the gauges like an operator

Generate some traffic, then scrape again and compare:

```bash
for i in $(seq 1 25); do curl -sko /dev/null https://localhost/reports/run; done
curl -sk -H "Authorization: Bearer <your-token>" https://localhost/waffle-metrics
```

What to look for, and why each one exists:

| Metric | Kind | What it tells you |
| :--- | :--- | :--- |
| `waffle_http_requests_total{method,status}` | counter | Grew by your 25 requests. Lives in **APCu shared memory**, not on the worker heap — one scrape aggregates every worker, and counters survive across requests without violating worker statelessness. |
| `waffle_http_request_duration_seconds` | summary | Request latency as observed by `TracingMiddleware`. Note your deferred task's `sleep(1)` does **not** show up here — deferral is off the measured path too. |
| `waffle_memory_usage_bytes` / `waffle_memory_peak_bytes` | gauge | Worker memory, sampled at scrape time. Scrape, send traffic, scrape again: it stays **flat**. That is the `ΔM = 0` invariant — the runtime cousin of the static `wfl igor` audit. |
| `waffle_gc_runs_total` / `waffle_gc_collected_total` / `waffle_gc_roots` | counter / gauge | PHP's cycle collector. A steadily climbing `gc_collected_total` under flat traffic is the classic smell of cyclic garbage churn. |
| `waffle_db_pool_active` / `waffle_db_pool_idle` / `waffle_db_pool_capacity` | gauge | The RFC-022 connection pool. They always read zero for now: the gauges exist, but no pool shipped in `0.1.0-beta8` implements `PoolStatsInterface`, so the collector has nothing to sample until your application binds its own implementation. Do not expect them to move in this lesson. |

## 7. (Optional) allow a real Prometheus in

A real Prometheus uses the same token: put it in the `authorization` block of its `scrape_config` (see [How to Enable Telemetry and Metrics](../how-to/enable-telemetry-and-metrics.md#4-scrape-the-endpoint)). In a deployment, pass `METRICS_TOKEN` through the process environment (a Kubernetes Secret, the compose `environment:` block): the process environment wins over `.env`.

The comparison is constant-time (`hash_equals`). The other way in is an exact address in `allowed_ips`:

```yaml
# config/app.yaml
waffle:
  telemetry:
    metrics:
      allowed_ips: ['10.0.4.17']   # the scraper's own TCP address
```

It only helps a scraper that reaches the worker directly. A request carrying a proxy-forwarding header (`X-Forwarded-For`, `Forwarded`, …) is never granted by its address, and a proxy that adds no such header makes every client look like the proxy: behind one, use the token and leave the list empty.

**Expected result:** the metrics text for the token or a listed address — and still the answer of an unknown path for everyone else.

## What you built

- A `DeferredTaskInterface` task and a handler that defers it — the response first, the work after the flush, verified in the logs.
- A working Prometheus scrape of `/waffle-metrics`, which looks like any unknown path from outside.
- A first operator's reading of the memory and GC gauges — and the observed `ΔM = 0` flat-memory behaviour of a resident worker.

## Where to go next

- The full deferral recipe (wiring by hand, budget handling, concurrent HTTP fan-out): [How-To: Defer Post-Response Work](../how-to/defer-post-response-work.md)
- Distributed tracing with the OpenTelemetry bridge, and instrumenting the cache: [How-To: Enable Telemetry and Metrics](../how-to/enable-telemetry-and-metrics.md)
- What the Fiber does, and why it is not a thread: [Explanation: Finish-Request Deferral](../explanation/async-finish-request-deferral.md)
- Why the SDK never enters the core: [Explanation: Contract-First Observability](../explanation/observability-telemetry.md)

> *Verified for Waffle Framework 0.1.0-beta8 running on PHP 8.5.14+.*
