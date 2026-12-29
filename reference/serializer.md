# Serializer Reference (`waffle-commons/serializer`)

> **Release:** `0.1.0-beta8` &nbsp;|&nbsp; *Compiled DTO serialization and JSON content negotiation (API-02, RFC-016)*
> **Requires:** PHP 8.5.14+, `psr/http-server-middleware`, `psr/log`. Depends only on `waffle-commons/contracts`,
> `waffle-commons/utils` (the DTO-shape reader it shares with the [OpenAPI generator](openapi.md)) and the PSR interfaces.
> Task guide: [How to Serialize DTOs](../how-to/serialize-dtos.md).

The serializer turns `#[Dto]` objects into JSON and JSON request bodies into `#[Dto]` objects, at the HTTP boundary.
It is **not** a general-purpose serializer: it handles exactly the DTO shapes that `utils`' `DtoShapeReader` reads —
the same shapes the OpenAPI document describes, so the specification and the wire format agree. `data`'s hydrator
stays inside the persistence layer.

---

## 1. The contract (`Waffle\Commons\Contracts\Serializer`)

```php
interface DtoSerializerInterface
{
    public function supports(string $class): bool;

    /** @template T of object  @param class-string<T> $class  @return T */
    public function denormalize(array $data, string $class): object;

    /** @template T of object  @param class-string<T> $class  @return T */
    public function deserialize(string $json, string $class): object;

    public function serialize(object $dto): string;
}

interface SerializerExceptionInterface extends Throwable {}
```

The framework and the other components use the serializer through this interface, without importing it: the
controller argument resolver hydrates request bodies with it, the response converter writes returned DTOs with it,
and the queue's envelope codec encodes messages with it. A DTO is always built through its constructor, so its `set`
hooks validate every value. Data that does not fit the DTO is a validation failure that names the field. Every
`SerializerExceptionInterface` carries the HTTP status the error handler renders as its exception code.

**How the kernel picks it up.** When the container holds a `DtoSerializerInterface`, `AbstractKernel` hands it to the
controller dispatcher: `#[Dto]` parameters are hydrated by the serializer and returned DTOs are written by it.
Without one, the kernel's built-in reflection hydration serves, as before beta7.

## 2. `#[ListOf]` (`Waffle\Commons\Contracts\Attribute`)

```php
#[Attribute(Attribute::TARGET_PARAMETER | Attribute::TARGET_PROPERTY)]
final readonly class ListOf
{
    /** @param 'int'|'float'|'string'|'bool'|class-string $type The element type. */
    public function __construct(
        public string $type,
    ) {}
}
```

PHP has no generics: a member declared `array` says nothing about what it holds. `#[ListOf]` declares the element
type — a builtin scalar name, or the class-string of a `#[Dto]` or of a backed enum. The shape reader reads it, the
serializer checks and (de)normalizes every element against it, and the OpenAPI generator emits it as the schema's
`items`. On a promoted constructor parameter it applies to both the parameter and the property. It describes one
level: a list of lists is not supported. Keep the `list<…>` docblock too — Mago reads the docblock, the reader
reads the attribute:

```php
#[Dto]
final readonly class OrderInput
{
    /**
     * @param list<OrderLine> $lines
     * @param list<string>    $tags
     */
    public function __construct(
        #[ListOf(OrderLine::class)] public array $lines,
        #[ListOf('string')] public array $tags = [],
    ) {}
}
```

## 3. `Serializer`

```php
final readonly class Serializer implements DtoSerializerInterface
{
    public function __construct(
        private NormalizerProviderInterface $normalizers,
        private JsonCodec $codec = new JsonCodec(),
    ) {}

    public function supports(string $class): bool;
    public function normalize(object $dto): array;
    public function denormalize(#[\SensitiveParameter] array $data, string $class): object;
    public function serialize(object $dto): string;
    public function deserialize(#[\SensitiveParameter] string $json, string $class): object;
}
```

The incoming payload is a `#[\SensitiveParameter]` on every decoding entry point (`Serializer::denormalize()` and
`deserialize()`, `JsonCodec::decodeObject()`, `DtoNormalizerInterface::denormalize()`), so a stack trace never carries
a request body and the passwords or tokens it may hold (*since `0.1.0-beta8`*). The contracts interface keeps its
plain signature; the attribute sits on the implementations.

The `new` expressions in parameter defaults are PHP 8.1+ initializers; the class itself is `final readonly`, so every
promoted property is immutable.

**Mapping rules:**

- **In:** the constructor parameters. Hydration always goes through the constructor, with named arguments, so `set`
  hooks validate every value; nothing writes a property directly.
- **Out:** every readable property — `get` hooks run, write-only virtual properties are skipped. So a credential
  never sits in a public property: a `password` that comes in is kept in a private property, or out of the DTO
  altogether, and no public `get` hook computes anything from it (a hooked property is written too). When what comes
  in and what goes out differ, give each its own DTO.
- **Types:** `int`, `float` (an integer is accepted), `string`, `bool`, backed enums (as their backing value), nested
  `#[Dto]`s and `#[ListOf]` lists, each optionally nullable.
- **Keys** are the property and parameter names, unchanged. An unknown key is ignored. An absent key takes the
  parameter's default, `null` for a nullable parameter without one, and is an error otherwise.
- `null` values are written out; a DTO without readable properties is `{}`; floats keep their fraction (`2.0`).

## 4. `Json\JsonCodec`

```php
final class JsonCodec
{
    public const int DEFAULT_MAX_BYTES = 1_048_576;
    public const int DEFAULT_MAX_DEPTH = 64;
    public const int MAX_DEPTH = 2_147_483_647;

    public function __construct(
        public private(set) int $maxBytes = self::DEFAULT_MAX_BYTES, // at least 1, else InvalidArgumentException
        public private(set) int $maxDepth = self::DEFAULT_MAX_DEPTH, // 1 to MAX_DEPTH, else InvalidArgumentException
    ) {}

    public function decodeObject(string $json): array;
    public function encode(array|stdClass $value): string;
}
```

A body longer than `$maxBytes` is refused before it is parsed (413); one that is not JSON, or nested deeper than
`$maxDepth`, is malformed (400); JSON that is not an object is an invalid payload (422).

## 5. Normalizers: compiled and interpreted

```php
interface NormalizerProviderInterface
{
    public function get(string $class): ?DtoNormalizerInterface;
}

interface DtoNormalizerInterface
{
    /** @return array<string, int|float|string|bool|array|stdClass|null> */
    public function normalize(object $dto): array;

    /** @param string $path Where `$data` sits in the payload, for error messages. */
    public function denormalize(#[\SensitiveParameter] array $data, string $path = ''): object;
}
```

These two interfaces are the component's own seam between its runtime and the code it generates (they are not in
contracts: no other component consumes them). `Normalizer\ShapeNormalizer` implements the second by reading the DTO's
shape at run time: it is the fallback without a compiled normalizer, and the reference the compiled ones are tested
against.

| Provider | When | How |
| :--- | :--- | :--- |
| The generated index (`Compiler\NormalizerCompiler`) | production | One generated `final readonly` class per DTO: plain property reads out, a plain constructor call in. No reflection at request time. |
| `Normalizer\ShapeNormalizerProvider` | development | Reads the DTO shape on demand, each DTO and enum a lookup reaches once, and normalizes by reflection. No build step. |

Both run every check through `Normalizer\Payload`, so they accept, reject and word errors identically; the test suite
requires the compiled output to match the interpreted one byte for byte.

```php
final readonly class ShapeNormalizerProvider implements NormalizerProviderInterface
{
    public function __construct(
        private DtoShapeReader $reader = new DtoShapeReader(),
    ) {}
}

final readonly class FallbackNormalizerProvider implements NormalizerProviderInterface
{
    public function __construct(
        private NormalizerProviderInterface $primary,
        private NormalizerProviderInterface $fallback,
    ) {}
}

final readonly class CompiledNormalizerLoader
{
    public const string ENV_FLAG = 'WAFFLE_AOT';
    public const string DEFAULT_DIRECTORY = 'var/cache/serializer';
    public const int MAX_MANIFEST_BYTES = 1_048_576;   // the largest manifest the loader reads
    public const string REBUILD_COMMAND = 'bin/waffle serializer:compile';

    public function __construct(
        private string $directory,
        private string $namespace = NormalizerCompiler::DEFAULT_NAMESPACE,
        private string $index = NormalizerCompiler::DEFAULT_INDEX,
        private LoggerInterface $logger = new NullLogger(),
        private NormalizerProviderInterface $interpreted = new ShapeNormalizerProvider(),
        private bool $requireWriteProtected = true,
    ) {}

    public function load(): NormalizerProviderInterface;
}
```

`bin/waffle serializer:compile` also writes `serializer-manifest.json`, the SHA-256 of each generated file, and the
loader requires only the files the manifest names, each matching its digest and carrying the generated marker: a stray
PHP file next to them never runs, and a build without a manifest (one compiled before beta8) is not loaded until it is
rebuilt. The manifest is a checksum list in the same directory, not a signature: whoever can write the directory can
rewrite it too. So compile at build time into a directory the running workers cannot write, and point the loader at
it; the default `var/cache/serializer` is writable by the workers in the skeleton's production image, so override
`--output` there. The command creates a missing directory with mode 0755; it leaves an existing one as it is.

`requireWriteProtected` (*since `0.1.0-beta8`*, on by default) makes the loader enforce that rule: a build that the
running process can write (the directory, the manifest or a listed file), or that is group- or world-writable, is
refused with a log line, and the interpreted provider serves instead. Compile at image build, into a directory the
worker user cannot write; a worker running as root can write every file, so it never loads a protected build. In
development, where one user compiles and serves, turn it off
(`requireWriteProtected: !in_array($env, ['dev', 'test'], true)`). A manifest larger than `MAX_MANIFEST_BYTES` is not
read, and the build is not loaded.

`CompiledNormalizerLoader::load()` returns the compiled index when `WAFFLE_AOT=1` and the generated files load, backed
by the interpreted provider for any DTO the build did not cover (`FallbackNormalizerProvider`). Otherwise — the flag
off, the files missing or broken — it returns the interpreted provider, with a log line saying why. Every successful
load also logs that the build is not checked against the current code: re-run `serializer:compile` after any change to
a DTO ([How to: Enable AOT](../how-to/enable-aot.md)).

```php
final readonly class NormalizerCompiler
{
    public const string DEFAULT_NAMESPACE = 'Waffle\\Generated\\Serializer';
    public const string DEFAULT_INDEX = 'CompiledNormalizers';

    public function __construct(
        private DtoShapeReader $reader = new DtoShapeReader(),
    ) {}

    /** @return array<string, string> The generated files, one class each: file name => PHP source, sorted by name. */
    public function compile(
        array $classes,
        string $namespace = self::DEFAULT_NAMESPACE,
        string $index = self::DEFAULT_INDEX,
    ): array;
}
```

The generated code is deterministic and passes Mago's linter and analyzer like hand-written code.

## 6. `serializer:compile` (`Command\CompileCommand`)

```text
serializer:compile [--source=<dir>] [--output=<dir>] [--namespace=<namespace>]
```

| Option | Default | Meaning |
| :--- | :--- | :--- |
| `--source` | `src` (`CompileCommand::DEFAULT_SOURCE`) | The directory scanned for `#[Dto]` classes. |
| `--output` | `var/cache/serializer` (`CompiledNormalizerLoader::DEFAULT_DIRECTORY`) | Where the normalizers are written. |
| `--namespace` | `Waffle\Generated\Serializer` | The namespace of the generated classes. |

It writes one file per DTO class, each atomically. A file a previous run generated for a DTO that no longer exists is
removed; any other file in the directory is left alone. Register it in `bin/waffle` next to the console commands:
`$app->add(command: new CompileCommand());`.

## 7. `Middleware\ContentNegotiationMiddleware`

```php
final readonly class ContentNegotiationMiddleware implements MiddlewareInterface
{
    public const string JSON = 'application/json';

    public function process(ServerRequestInterface $request, RequestHandlerInterface $handler): ResponseInterface;
    public static function acceptsJson(string $accept): bool;
}
```

It settles the one question a JSON-only API has: does the client accept `application/json`? It reads `Accept` as
RFC 9110 defines it — the most specific matching range decides (`application/json`, then `application/*`, then
`*/*`), and a weight of 0 excludes — and refuses a request that rules JSON out with a 406
(`NotAcceptableException`) before any controller runs. No `Accept` header accepts anything. Every response that
passes varies on `Accept`. Mount it inside the error-handler middleware, and only in front of JSON routes: it refuses
a request that asks for another type, such as a `text/event-stream` subscription or an HTML page. Other
representations are post-v1.

## 8. Errors

| Exception (`Waffle\Commons\Serializer\Exception`) | Status | When |
| :--- | :--- | :--- |
| `InvalidPayloadException` | 422 | A field is missing, mistyped, not one of an enum's values, or rejected by a `set` hook. `getField()` is its path from the root: `email`, `shipping.city`, `lines[2].quantity`. |
| `MalformedPayloadException` | 400 | The body is not JSON, or nests deeper than the codec's limit. |
| `PayloadTooLargeException` | 413 | The body is longer than the codec's limit; it is not parsed. |
| `NormalizerException` | 500 | A class has no normalizer, or is a `#[Dto]` the serializer cannot represent (a wiring mistake), or a DTO the application built holds a list element of another kind than its `#[ListOf]`, `null` included. |
| `NotAcceptableException` | 406 | The request's `Accept` header rules JSON out. |

The error handler renders them; a 422 shows the message and the field, as for any validation failure. A `set` hook or a constructor that throws a `ValidationExceptionInterface` (RFC-011) gives the 422 its message; a plain `InvalidArgumentException` gives a generic one (`Field "owner" is invalid.`, `The payload is invalid.` at the root) and stays its previous exception: the error handler's log line shows the generic message, and a logger that reads the previous chain sees the original.

## 9. Worker safety

`Serializer`, `JsonCodec`, the providers, the loader, the compiler, the command and the middleware are all
`final readonly` and keep nothing between calls; `wfl igor` reports 0 KO. The compiled index is loaded once, at boot.
