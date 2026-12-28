# Ahead-of-Time Compilation

> **Release:** `0.1.0-beta8` &nbsp;|&nbsp; *RFC-019, compiled normalizers (API-02)*
> **Companion pages:** [AOT reference](../reference/aot.md) · [How to: Enable AOT](../how-to/enable-aot.md).

Ahead-of-Time (AOT) compilation writes plain PHP at build time, so that a running application does not work out again
what the code alone decides. This page explains what Waffle compiles, what it stopped compiling in `0.1.0-beta8`, and
why.

## Only per-request work is worth compiling

FrankenPHP keeps the application in memory. Work that depends on the code alone therefore comes in two kinds:

- **Once per worker.** The container reads a service's constructor the first time something asks for that service, then
  keeps the instance. The router reads the `#[Route]` attributes before the first request, then keeps the table.
- **Once per request.** An API route turns a JSON body into a DTO and a DTO into JSON on every call. The interpreted
  serializer reads the classes by reflection each time, because it keeps nothing from one lookup to the next.

Compiling the first kind saves something once in a worker's life; compiling the second saves something on every
request. `0.1.0-beta8` keeps the second and retires the first:

| Artefact | Command | State |
| :--- | :--- | :--- |
| DTO normalizers | `serializer:compile` | Supported; loaded with `WAFFLE_AOT=1`. |
| Compiled container | `container:compile` | Deprecated since `0.1.0-beta8`, removed in `1.0.0-RC1`. |
| Exported route table | `route:compile` | Deprecated since `0.1.0-beta8`, removed in `1.0.0-RC1`. |

## The compiled normalizers

`serializer:compile` writes one class per `#[Dto]`: plain property reads on the way out, a plain constructor call on
the way in, no reflection. The interpreted and the compiled normalizers run every check through the same code, and the
test suite requires the same output from both, byte for byte. The switch changes how an answer is computed, never the
answer.

The step is explicit and reversible. Nothing is compiled during a request, and the files are read only when the
operator sets `WAFFLE_AOT=1`. A DTO the build missed goes through the interpreted normalizer; a build that is missing,
damaged or unprotected is left aside entirely, with a line in the log.

Two things stay the operator's job, because the framework cannot do them well:

- **Freshness.** Nothing compares the files with the current code. A detector that is wrong once serves an outdated
  answer in silence, so the loader says at every start that it did not check, and the build pipeline compiles again
  each time.
- **Protection.** A generated file is code that the worker runs at its next start. Outside `dev` and `test` the loader
  refuses files that the worker could rewrite: a flaw that writes a file must not become a flaw that runs code. The
  manifest next to the files lists their SHA-256, so a stray PHP file never runs and a half-copied build is refused;
  it is a checksum list, not a signature.

## Why the compiled container is retired

`container:compile` read the locked container and wrote a class that built each service with a literal `new`. A
snapshot test proved the compiled graph identical to the autowired one, and that part held.

It saved nothing under the kernel. The kernel boots with a `SecureContainer`, a decorator whose own checks must run, so
the generated class handed every service back to it, and each service was built as if nothing had been compiled. Making
it useful meant keeping a second copy of the autowiring rules identical to the first for ever, and a file that serves an
outdated graph when someone forgets to rebuild it, all to shorten what a worker does once.

The API freeze settled the date. What `1.0.0` ships stays until the next major version, so `0.1.0-beta8` deprecates it
and `1.0.0-RC1` removes it. [How to: Enable AOT](../how-to/enable-aot.md#4-leave-the-compiled-container) says what to
take out of a project.

## The route table stays in memory

Matching a path against each route in turn costs more as routes are added. `Waffle\Commons\Routing\Trie\RouteTrie`
indexes them by path segment instead: a static segment (`users`) is a literal key, a dynamic one (`{id}`, `{id:\d+}`) is
an edge that carries its constraint, and a catch-all (`{path:.*}`) takes the rest of the path. Matching walks as many
levels as the path has segments, whatever the number of routes.

The index must answer exactly as the sequential matcher does:

- Each route keeps the rank it had in the priority-sorted list. The lookup collects every candidate and takes the first
  in that order, so a dynamic route of higher priority still wins over a static one.
- The `Allow` header of a 405 and the rules for `HEAD` and `OPTIONS` are the same.
- A catch-all at the root (`/{path:.*}`) matches `/` too.

The router builds this index when a worker starts, from the attributes in the code. `route:compile` exported it to a
file that no framework code ever read. That is why the export goes and the index stays: the routes always match the
deployed code, and a worker starts even when the cache server is down.

> *Verified for Waffle Framework 0.1.0-beta8 running on PHP 8.5.14+.*
