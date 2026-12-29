# Utils Reference (`waffle-commons/utils`)

> **Release:** `0.1.0-beta8` &nbsp;|&nbsp; New: the key-material rule (`KeyMaterial`), the shared codecs and error capture (`Base64Url`, `DefaultPort`, `ErrorCapture`), CIDR parsing (`Assert::parseCidr()`), the numeric host rule (`NumericHost`)

Pure-function helper services used across the ecosystem. No I/O. No state across calls. The package is the ecosystem's lightweight standard library — small enough that every consumer can require it without bloat.

## Surface

| Class | Role |
| :--- | :--- |
| `Waffle\Commons\Utils\Service\ClassParser` | Resolves the fully-qualified class/interface/trait/enum name from a PHP file using the native tokenizer. |
| `Waffle\Commons\Utils\Service\AttributeReader` | Wraps PHP 8 `ReflectionClass::getAttributes()` with type-safe convenience helpers. |
| `Waffle\Commons\Utils\Service\ReflectionInspector` | Helper for parameter / return-type / promoted-property inspection. |
| `Waffle\Commons\Utils\Assert` | Static entry point for input validation **and** cleansing — drops straight into PHP 8.5 property-hook setters. |
| `Waffle\Commons\Utils\Validation\AssertValidator` | Injectable `ValidatorInterface` (DX-05) wrapping the static `Assert` facade: runs a `SelfValidatingInterface` object's `assertValid()` and converts the first thrown violation into a `ValidationResult` (with `Violation` entries). Mockable in tests. |
| `Waffle\Commons\Utils\Dto\Shape\DtoShapeReader` | Reads the shape of a `#[Dto]` class at build time — the keys it accepts and emits — for the serializer and the OpenAPI generator (*since `0.1.0-beta7`*). See [below](#dtoshapereader--the-shape-of-a-dto). |
| `Waffle\Commons\Utils\Clock\SystemClock` | PSR-20 `ClockInterface` on the system time, in a fixed time zone (*since `0.1.0-beta7`*). See [below](#systemclock--psr-20-clock). |
| `Waffle\Commons\Utils\Security\KeyMaterial` | The one rule for a configured secret (an HMAC or signing key), applied by auth, security, pipeline, telemetry and queue (*since `0.1.0-beta8`*). See [below](#keymaterial--the-rule-for-a-configured-secret). |
| `Waffle\Commons\Utils\Codec\Base64Url` | Unpadded base64url (RFC 4648 §5), strict decode; the one copy the token, cookie and signed-wire paths share (*since `0.1.0-beta8`*). See [below](#base64url--unpadded-base64url). |
| `Waffle\Commons\Utils\Http\DefaultPort` | The one table of a URI scheme's default port (*since `0.1.0-beta8`*). See [below](#defaultport--a-schemes-default-port). |
| `Waffle\Commons\Utils\Http\NumericHost` | Tells a dotted-quad IPv4 address from the numeric spellings a resolver would turn into one (*since `0.1.0-beta8`*). See [below](#numerichost--a-number-that-is-not-an-address). |
| `Waffle\Commons\Utils\Http\LoggedRequestTarget` | What a log line records of a request's target: its path and its query's names, never a value (*since `0.1.0-beta8`*). |
| `Waffle\Commons\Utils\Http\RequestBodyError` | How a request says that its body was not decoded (*since `0.1.0-beta8`*). See [below](#requestbodyerror--a-body-that-was-not-decoded). |
| `Waffle\Commons\Utils\File\AtomicFile` | Writes a file whole or not at all, through a temporary file renamed over the target: `write(string $path, string $contents, ?int $mode = null, bool $lock = false, ?Closure $verify = null): bool` (*since `0.1.0-beta8`*). |
| `Waffle\Commons\Utils\File\PhpLint` | Checks a generated PHP file with `php -l` before it replaces a real one: `passes(string $path, string $php = PHP_BINARY): bool` (*since `0.1.0-beta8`*). |
| `Waffle\Commons\Utils\Dto\UserRegistrationInput` | A demonstration DTO: four properties whose `set` hooks each call one `Assert` method. Read it as an example; an application writes its own. |
| `Waffle\Commons\Utils\Error\ErrorCapture` | Runs a call with its warnings and notices kept quiet, without `@`, and returns the last one (*since `0.1.0-beta8`*). See [below](#errorcapture--warnings-without-). |

The three `Service\*` classes are `final readonly`. None of them touch superglobals or filesystem state beyond what's passed to them explicitly. `Assert` has its own section below.

## `ClassParser`

```php
namespace Waffle\Commons\Utils\Service;

final readonly class ClassParser
{
    /**
     * @return string FQCN, or '' when no class/interface/trait/enum is found.
     */
    public function className(string $path): string;
}
```

Reads `$path` with `file_get_contents`, tokenises with `token_get_all`, and walks the token stream to collect:

- the namespace declaration (handles both `namespace X;` and `namespace X { … }` bracketed forms);
- the first `class` / `interface` / `trait` / `enum` declaration's name.

Returns `''` when:

- the file does not exist or is not readable;
- the contents cannot be loaded;
- no top-level class-like declaration is present.

### Why token-based, not regex

Beta-1 replaced an older regex-based scanner because:

- PHP 8.x features (`readonly` classes, enums, bracketed namespaces) confuse naive regex matchers;
- regex scanners have ReDoS surface;
- `token_get_all` is the official PHP API for this use case and handles every grammar quirk.

This is the rationale captured in the class's docblock — "audit: 'Eradicate ReflectionTrait'".

## `AttributeReader`

A thin wrapper that returns typed iterables for `#[Attribute]` discovery on classes and methods. The typical usage is in middleware that wants to inspect a controller method's attributes (e.g. `CsrfMiddleware` looking up `#[RequiresCsrfToken]`, `SecureContainer::analyze()` looking up `#[Voter]` / `#[PublicAccess]`).

```php
$attrs = $reader->onMethod(MyController::class, 'index', RequiresCsrfToken::class);
// list<RequiresCsrfToken>
```

The reader internally uses `ReflectionClass::getAttributes(Attribute::class, ReflectionAttribute::IS_INSTANCEOF)` and calls `->newInstance()`, returning a list of attribute instances ready to use.

## `ReflectionInspector`

Helpers for parameter introspection — used by the framework's `ControllerArgumentResolver` (in `waffle-commons/waffle`) and various dependency-injection strategies.

Typical operations:

- "Is parameter `$p` a `\ReflectionParameter` whose declared type is a DTO with promoted properties?"
- "Is the return type of `$method` a `ResponseInterface`?"
- "Does the parameter carry a specific attribute?"

All operations are stateless reflections — they don't cache. Callers that need caching layer it themselves.

## `Assert` — input validation & cleansing

`Assert` validates **and returns the cleansed value** in a single call, so it drops straight into a PHP 8.5 property-hook short-setter — the value is checked and normalised in one line:

```php
use Waffle\Commons\Utils\Assert;

#[Dto]
final class RegistrationInput
{
    // validates the address, then stores it trimmed + lower-cased
    public private(set) string $email {
        set => Assert::email($value);
    }
}
```

Every method is `public static`, pure and deterministic. The class is `final readonly` with a private constructor: call the methods statically, never instantiate it.

It is **complementary** to the collecting `Contracts\Validation\ValidatorInterface` (which reports a failing constraint in a `ValidationResultInterface` instead of throwing; `AssertValidator` stops at the first violation, and its `$groups` argument is reserved). `Assert` is the *fail-fast* cleanser that throws on the first bad value — exactly what a property hook wants.

### Composition (Strategy A — vertical traits)

The surface is split into four concern families, each a trait composed into `Assert`. You always call through the one entry point (`Assert::email(...)`), but each family stays small and focused:

| Family (trait) | Methods |
| :--- | :--- |
| `StringAssertionsTrait` | `email`, `uuid`, `length`, `regex`, `notEmpty` |
| `NumericAssertionsTrait` | `greaterThanOrEqual`, `lessThanOrEqual`, `range`, `positive` |
| `NetworkAssertionsTrait` | `ip`, `port`, `cidr`, `isPublicIp`, `ipInCidr`, `parseCidr`, `packedInCidr` |
| `FileAssertionsTrait` | `exists`, `readable`, `writable`, `safePath`, `within` |

### Methods

The `…` stands for the last argument of every *assertion*, `?string $message = null`, which replaces the default error text. Numeric methods return the number unchanged; string methods return the **normalised** value. The two SSRF predicates (`isPublicIp`, `ipInCidr`) instead return `bool` and never throw — they are matchers, not assertions.

| Method | Validates | Returns |
| :--- | :--- | :--- |
| `email(string $value, …): string` | RFC e-mail | trimmed + lower-cased |
| `uuid(string $value, …): string` | UUID v4 / v5 | trimmed + lower-cased |
| `length(string $value, int $min, int $max, …): string` | inclusive `mb_strlen` window | value unchanged |
| `regex(string $value, string $pattern, …): string` | PCRE match | value unchanged |
| `notEmpty(string $value, …): string` | non-blank after trim | trimmed |
| `greaterThanOrEqual(int\|float $value, int\|float $threshold, …): int\|float` | `>= threshold` | value unchanged |
| `lessThanOrEqual(int\|float $value, int\|float $threshold, …): int\|float` | `<= threshold` | value unchanged |
| `range(int\|float $value, int\|float $min, int\|float $max, …): int\|float` | inclusive window | value unchanged |
| `positive(int\|float $value, …): int\|float` | `> 0` | value unchanged |
| `ip(string $value, …): string` | IPv4 / IPv6 | trimmed + lower-cased |
| `port(int $value, …): int` | `1..65535` | value unchanged |
| `cidr(string $value, …): string` | `address/prefix`, family-bounded prefix | trimmed + lower-cased |
| `isPublicIp(string $ip): bool` | IP is publicly routable (not loopback / RFC 1918 / RFC 4193 / link-local / CGNAT / multicast / reserved) | `bool` — fail-closed: malformed ⇒ `false` |
| `ipInCidr(string $ip, string $cidr): bool` | IP falls inside a CIDR block (family-aware; v4 never matches a v6 block) | `bool` |
| `parseCidr(string $value, …): array{0: string, 1: int}` | an IP address or `address/prefix`; the prefix is decimal digits only, at most the family's bit length; the value is not trimmed (*since `0.1.0-beta8`*) | the packed network address (`inet_pton()` form, 4 or 16 bytes) and the prefix length; a bare address is a single host (32 or 128) |
| `packedInCidr(string $packed, string $network, int $prefix): bool` | a packed address lies inside a network `parseCidr()` returned (*since `0.1.0-beta8`*) | `bool` — `false` on a family mismatch or a prefix outside the family's bit length; never throws |
| `exists(string $path, …): string` | path exists | the safe (trimmed) path |
| `readable(string $path, …): string` | path readable | the safe (trimmed) path |
| `writable(string $path, …): string` | path writable | the safe (trimmed) path |
| `safePath(string $path, …): string` | no `../` / `..\` traversal segment (plus null-byte / blank) | the safe (trimmed) path |
| `within(string $base, string $path, …): string` | resolved target stays inside the existing `$base` directory | lexically-normalised absolute path |

The file methods first screen each path for the **null-byte injection** vector (`\0`) and for emptiness before touching the filesystem. `safePath()` / `within()` additionally reject **directory traversal** (`../`, `..\`) so user-supplied path fragments cannot escape their intended location (SEC-05). `isPublicIp()` / `ipInCidr()` back the HTTP client's **SSRF** defence (SEC-02) — see [http-client.md](http-client.md).

`parseCidr()` and `packedInCidr()` split the CIDR check in two, so a configured list is parsed once, at
construction, and each request only compares bytes. The prefix accepts ASCII digits and nothing else: `10.0.0.0/8`
and `10.0.0.0/08` (prefix 8) parse; `10.0.0.0/+8`, `10.0.0.0/8 ` (a trailing space), `10.0.0.0/` and a prefix
above 32 (IPv4) or 128 (IPv6) throw `ValidationException`. `ipInCidr()` is built on them and returns `false` for any
value `parseCidr()` refuses. `http`'s `TrustedProxyClientIpResolver` parses its trusted-proxy list through
`parseCidr()` ([http.md](http.md#client-ip-behind-trusted-proxies-net-01)).

```php
use Waffle\Commons\Utils\Assert;

[$network, $prefix] = Assert::parseCidr('10.0.0.0/8');          // once, at boot
Assert::packedInCidr((string) inet_pton('10.1.2.3'), $network, $prefix); // true, per request
```

### Failure: `ValidationException`

Every assertion throws `Waffle\Commons\Utils\Exception\ValidationException`, which **extends the SPL `\InvalidArgumentException`** *and* **implements `Contracts\Exception\Validation\ValidationExceptionInterface`**. One type satisfies both contracts:

- a plain `catch (\InvalidArgumentException $e)` works;
- the `JsonErrorRenderer` recognises the interface and emits an **RFC 7807 HTTP 422**;
- the code is `422`. waffle's and runtime's own `ValidationException` classes are deprecated in its favour.

`Assert` checks are *value-level*, so the thrown exception's `getField()` is `null` — the assertion does not know the property name. When you need the `field` key populated in the 422 payload, throw it with `field:` yourself inside a full hook. See [How-To: Validate & Cleanse Input](../how-to/validate-input.md).

### Worker-mode safety (`Assert`)

`Assert` and its four traits declare **no properties of any kind** — no instances, no `static` caches. Nothing survives a request, so it is safe under FrankenPHP resident-worker mode. This is enforced two ways: a reflection/determinism PHPUnit test, and a static `igor-php` audit (`composer igor`) that fails on any worker-unsafe state.

## `DtoShapeReader` — the shape of a `#[Dto]`

*Since `0.1.0-beta7` (RFC-016, CARRY-04).* `Waffle\Commons\Utils\Dto\Shape\DtoShapeReader` (`utils/src/Dto/Shape/DtoShapeReader.php`) reads a `#[Dto]` class at build time: the keys it accepts (its constructor parameters) and the keys it emits (its readable properties). The serializer's normalizer compiler ([serializer.md](serializer.md)) and the OpenAPI schema builder ([openapi.md](openapi.md)) both read DTOs through it, so the generated document describes exactly what the serializer accepts and emits.

```php
final readonly class DtoShapeReader
{
    /** @param class-string $class  @throws UnsupportedDtoShapeException */
    public function read(string $class): DtoShape;

    /**
     * Reads the given DTOs and every `#[Dto]` they reach, directly or through a
     * list, on either side. A cycle is followed once.
     *
     * @param class-string ...$roots
     * @return array<class-string, DtoShape> Keyed by class name, in discovery order.
     * @throws UnsupportedDtoShapeException
     */
    public function readGraph(string ...$roots): array;
}
```

- **Inputs** are the constructor parameters, in declaration order. A payload is hydrated through the constructor with named arguments, so the `set` hooks and the constructor body always run; nothing writes a property directly.
- **Outputs** are the readable properties: public, non-static, and not a virtual property with only a `set` hook. A virtual property with a `get` hook is a *computed* output. Asymmetric visibility (`public private(set)`) and `readonly` change nothing for reading.
- The two sides are matched **by name only**: a parameter and a property of the same name are one field, and a parameter with no readable property of its name is input only. Every readable property is an output, so a credential that comes in stays in a private property, or out of the DTO altogether.
- A field is an `int`, a `float`, a `string`, a `bool`, a backed enum, a nested `#[Dto]` (`self` included) or an `array` whose element type `#[ListOf]` declares; any of them may be nullable (`?T`, `T|null`). A default value is `null`, a scalar, a backed enum case or `[]`. Anything else throws `UnsupportedDtoShapeException`, which names the member.

The reader reflects on every call and caches nothing, so it holds no state across worker requests.

### The shape value objects

Each is a `final readonly` class whose fields use asymmetric visibility (`public private(set)`, PHP 8.4): readable everywhere, written only by the constructor.

```php
namespace Waffle\Commons\Utils\Dto\Shape;

final readonly class DtoShape
{
    /**
     * @param class-string      $class
     * @param list<InputField>  $inputs
     * @param list<OutputField> $outputs
     */
    public function __construct(
        public private(set) string $class,
        public private(set) array $inputs,
        public private(set) array $outputs,
    ) {}

    public function input(string $name): ?InputField;
    public function output(string $name): ?OutputField;

    /** @return list<class-string> The #[Dto] classes referred to, directly or as list elements, each once, in first-seen order. */
    public function dependencies(): array;
}

final readonly class InputField
{
    /** Whether the payload must carry the key: no default value and not nullable. */
    public private(set) bool $required;

    /** @param int|float|string|bool|BackedEnum|array{}|null $default The default value, when `$hasDefault`. */
    public function __construct(
        public private(set) string $name,
        public private(set) FieldType $type,
        public private(set) bool $hasDefault = false,
        public private(set) int|float|string|bool|BackedEnum|array|null $default = null,
    ) {}
}

final readonly class OutputField
{
    public function __construct(
        public private(set) string $name,
        public private(set) FieldType $type,
        public private(set) bool $computed = false,
    ) {}
}
```

An absent key falls back to the parameter's default, and a nullable parameter without a default receives `null`, so only a parameter with neither is `required`. A `computed` output has no backing value: the OpenAPI schema marks it read-only.

`FieldType` has a private constructor and four named constructors, so every instance is a valid combination: a scalar carries no class, a `#[Dto]` its class-string, a backed enum its class-string and backing kind, a list its element type (never nullable, never a list).

```php
final readonly class FieldType
{
    /** @param class-string|null $class */
    private function __construct(
        public private(set) TypeKind $kind,
        public private(set) bool $nullable,
        public private(set) ?string $class = null,
        public private(set) ?TypeKind $backing = null,
        public private(set) ?FieldType $item = null,
    ) {}

    /** @throws InvalidArgumentException When the kind is not a scalar kind. */
    public static function scalar(TypeKind $kind, bool $nullable = false): self;

    /** @param class-string $class */
    public static function dto(string $class, bool $nullable = false): self;

    /** @param class-string<BackedEnum> $class  @throws InvalidArgumentException When the backing kind is neither Int nor String. */
    public static function enum(string $class, TypeKind $backing, bool $nullable = false): self;

    /** @throws InvalidArgumentException When the element type is nullable or a list itself. */
    public static function listOf(self $item, bool $nullable = false): self;

    /** @return class-string|null The #[Dto] class this type refers to, directly or as a list element. */
    public function referencedDto(): ?string;

    /** The type in a PHP-like notation, for messages: `int`, `?string`, `list<App\Dto\Line>`, `?App\Status`. */
    public function describe(): string;
}
```

```php
namespace Waffle\Commons\Utils\Dto\Shape\Enum;

enum TypeKind: string
{
    case Int = 'int';
    case Float = 'float';
    case String = 'string';
    case Bool = 'bool';
    case Enum = 'enum';
    case Dto = 'dto';
    case List = 'list';

    /** Whether the kind is one of the four JSON scalars. */
    public function isScalar(): bool;
}
```

### Failure: `UnsupportedDtoShapeException`

```php
namespace Waffle\Commons\Utils\Exception;

final class UnsupportedDtoShapeException extends LogicException
{
    /**
     * @param string $dtoClass The class being read.
     * @param string $member   The member at fault (`constructor parameter $tags`, `property $total`), or `''` for the class itself.
     * @param string $reason   Why it is unsupported, phrased to follow the member.
     */
    public function __construct(
        public private(set) string $dtoClass,
        public private(set) string $member,
        string $reason,
    ) {}
}
```

The message reads `Cannot read the DTO shape of "App\Dto\Order": constructor parameter $tags …`. It is raised at build time, while the shape is read, and reports a mistake in the DTO, never a client error: it extends `LogicException` and maps to no HTTP status.

## `SystemClock` — PSR-20 clock

*Since `0.1.0-beta7` (CARRY-04).* `Waffle\Commons\Utils\Clock\SystemClock` (`utils/src/Clock/SystemClock.php`) implements PSR-20's `Psr\Clock\ClockInterface` on the system time. Code that needs the current time takes a `ClockInterface` by injection and receives this clock in production; tests swap in a frozen one ([testing.md](testing.md)).

```php
final readonly class SystemClock implements ClockInterface
{
    public function __construct(
        private DateTimeZone $timezone = new DateTimeZone('UTC'),
    ) {}

    #[\Override]
    public function now(): DateTimeImmutable;
}
```

The time zone is fixed at construction — UTC by default, through a `new` expression in the parameter default (PHP 8.1) — instead of being read from the ambient `date.timezone` setting, so the same code yields the same instant in every environment.

## `KeyMaterial` — the rule for a configured secret

*Since `0.1.0-beta8`.* `Waffle\Commons\Utils\Security\KeyMaterial` (`utils/src/Security/KeyMaterial.php`) is the
single rule every configured HMAC or signing key is judged by. auth applies it in `StaticKeyResolver` (HS-family keys),
`AuthBridgeSigner`, `AuthBridgeVerifier`, `ApiKeyAuthenticator`, `OauthTransactionCodec` and the `WebAuthnCeremony`
decoy secret ([auth.md](auth.md#the-key-material-rule)); security applies it in `CsrfTokenManager`
([security.md](security.md)); pipeline in `ProbeMiddleware` and telemetry in `MetricsMiddleware`, to their bearer
tokens ([pipeline.md](pipeline.md), [telemetry.md](telemetry.md)); queue in `EnvelopeCodec`, to its optional signing
key. The template apps apply it to every secret they read, `METRICS_TOKEN` included.

```php
namespace Waffle\Commons\Utils\Security;

final readonly class KeyMaterial
{
    /** The fewest bytes of key material a secret may carry by default (256 bits). */
    public const int MIN_BYTES = 32;

    /** The fewest distinct bytes the key material may hold. */
    public const int MIN_DISTINCT_BYTES = 10;

    /** The length of a byte sequence that may not appear twice. */
    public const int REPEAT_WINDOW = 8;

    /** The example-value marker refused in any case. */
    public const string PLACEHOLDER_MARKER = 'changeme';

    /** The bytes the key encodes: hex, then strict canonical base64 or base64url, else the key itself. */
    public static function decode(#[\SensitiveParameter] string $key): string;

    /** True when the key carries at least `$minBytes` bytes of key material under the rule above. */
    public static function isStrong(#[\SensitiveParameter] string $key, int $minBytes = self::MIN_BYTES): bool;

    /** The rule as an error message states it, after "weaker than"; it never names the key. */
    public static function rule(int $minBytes = self::MIN_BYTES): string;
}
```

**Decoding.** `decode()` reads the key's bytes in this order:

1. A key made entirely of hex digits, of even length, is hex-decoded.
2. Otherwise a key whose length is a multiple of 4, in strict canonical base64 or base64url (valid padding, zero
   unused trailing bits), is base64-decoded.
3. Any other key counts as its raw bytes.

**The rule.** `isStrong()` is true when the decoded material:

- holds at least `$minBytes` bytes (32 by default);
- holds at least `MIN_DISTINCT_BYTES` (10) distinct byte values;
- contains no `REPEAT_WINDOW`-byte (8) sequence twice, overlaps included;
- contains `changeme` in no letter case, and neither does the key as written.

`random_bytes(32)`, its hex (`openssl rand -hex 32`) and its base64 (`openssl rand -base64 32`) all pass; 32 hex
characters (16 bytes) do not. The rule judges the key's shape, not its entropy: it refuses the common weak shapes and
cannot prove a key was drawn at random, so generate keys rather than choose them.

**Hex is read first.** A key made only of the digits `0`–`9`, with an even length, is valid hex and is decoded as
such: a 64-digit numeric key counts as 32 bytes, all of them in the range `0x00`–`0x99`, and a 40-digit one as only
20 bytes. A numeric API key therefore needs twice the digits a raw-byte reading would suggest.

`rule()` renders the requirement for an error message, for example `32 bytes of key material (a hex or base64 key
is decoded first), with at least 10 distinct bytes, no repeated 8-byte sequence and no "changeme" placeholder`. The
consumers append it to "weaker than" and never put the key itself in the message. Every parameter that receives a key
is `#[\SensitiveParameter]`, so a stack trace never shows it. The class holds no state.

## `Base64Url` — unpadded base64url

*Since `0.1.0-beta8`.* `Waffle\Commons\Utils\Codec\Base64Url` (`utils/src/Codec/Base64Url.php`) is the one base64url
codec of the paths that put bytes in a token, a cookie or a signed wire format: CSRF tokens, anonymous session ids,
JWT, assertions, PKCE and WebAuthn. auth's `Waffle\Commons\Auth\Codec\Base64Url` is deprecated and delegates to it.

```php
final readonly class Base64Url
{
    /** The bytes in unpadded base64url. */
    public static function encode(string $binary): string;

    /**
     * The bytes an unpadded base64url value encodes, or null on anything encode() would not have written: a
     * character outside the alphabet, padding, whitespace, unused trailing bits that are not zero.
     */
    public static function decode(string $value): ?string;
}
```

One value has one spelling: `decode()` returns `null` for `YQ==`, `YR` and `"YQ\n"`, although all three carry the byte of
`YQ`. A token compared, cached or revoked as a string is therefore the token that was signed. A caller that
receives padded base64 from a third party strips the padding itself before it decodes.

## `DefaultPort` — a scheme's default port

*Since `0.1.0-beta8`.* `Waffle\Commons\Utils\Http\DefaultPort` (`utils/src/Http/DefaultPort.php`) is the one table
of default ports, shared by the PSR-7 URI, the server-request mapper, the outbound HTTP client, CORS origins and the
credentials allow-list, so they never disagree on whether `https://host:443` and `https://host` are the same origin.
Schemes compare case-insensitively.

```php
final readonly class DefaultPort
{
    public const int HTTP = 80;
    public const int HTTPS = 443;

    /** @var array<string, int> The default port of each scheme a URI omits it for. */
    public const array BY_SCHEME = [
        'http' => self::HTTP, 'https' => self::HTTPS, 'ftp' => 21, 'gopher' => 70, 'nntp' => 119, 'news' => 119,
        'telnet' => 23, 'tn3270' => 23, 'imap' => 143, 'pop' => 110, 'ldap' => 389,
    ];

    /** The scheme's default port from BY_SCHEME, or null for a scheme the table does not hold. */
    public static function of(string $scheme): ?int;

    /** True when `$port` is the scheme's default port in BY_SCHEME. */
    public static function isDefault(string $scheme, int $port): bool;

    /** 80 for `http`, 443 for `https`, null for any other scheme. */
    public static function web(string $scheme): ?int;
}
```

`of()` and `isDefault()` read the full table (the schemes a PSR-7 URI omits the port for); `web()` answers only for
the two schemes an HTTP client or server speaks.

## `NumericHost` — a number that is not an address

*Since `0.1.0-beta8`.* `Waffle\Commons\Utils\Http\NumericHost` (`utils/src/Http/NumericHost.php`) holds one rule: a
host whose last label is a number is an IPv4 address only as a dotted quad. A resolver also accepts `127.1`,
`2130706433`, `017700000001` and `0x7f000001`, which all reach `127.0.0.1` although no address rule has seen that
address. `waffle-commons/http` applies it to a `Uri` and to the `Host` header, `waffle-commons/http-client` to each
outbound target.

```php
final readonly class NumericHost
{
    /** True for a numeric host that is not a dotted-quad IPv4 address, a trailing dot included. */
    public static function isShorthand(string $host): bool;
}
```

`isShorthand('10.0.0.1')`, `isShorthand('example.com')` and `isShorthand('[::1]')` are false.

## `RequestBodyError` — a body that was not decoded

*Since `0.1.0-beta8`.* `Waffle\Commons\Utils\Http\RequestBodyError` (`utils/src/Http/RequestBodyError.php`) names the
request attribute, and its values, with which http's `GlobalsFactory` reports a JSON body it did not decode. The names
live here because the code that answers the client (the kernel's argument resolver, your middleware or controller) must
not import the factory.

```php
final readonly class RequestBodyError
{
    public const string ATTRIBUTE = 'waffle.body_error';
    public const string MALFORMED_JSON = 'malformed_json'; // not valid JSON, or too deeply nested: a 400
    public const string TOO_LARGE = 'too_large';           // longer than the factory decodes: a 413
}
```

The limits and what each value means are in the [HTTP reference](http.md#globalsfactory--building-a-psr-7-serverrequest).

## `ErrorCapture` — warnings without `@`

*Since `0.1.0-beta8`.* `Waffle\Commons\Utils\Error\ErrorCapture` (`utils/src/Error/ErrorCapture.php`) runs a call
with its PHP warnings and notices kept quiet, without the forbidden `@` operator, and returns what the call returned
together with the last warning or notice it raised.

```php
final readonly class ErrorCapture
{
    /** The levels kept quiet: the warning and notice family, PHP's and `trigger_error()`'s. */
    public const int CAPTURED = E_WARNING | E_NOTICE | E_USER_WARNING | E_USER_NOTICE;

    /**
     * @template T
     * @param Closure(): T $call
     * @return array{0: T, 1: ?CapturedError} What the call returned, and the last warning or notice it raised (null when none).
     */
    public static function run(Closure $call): array;
}

final readonly class CapturedError
{
    public function __construct(
        public int $severity,   // the E_* level PHP raised it with
        public string $message, // the message PHP raised
    ) {}
}
```

```php
use Waffle\Commons\Utils\Error\ErrorCapture;

[$created, $error] = ErrorCapture::run(static fn(): bool => mkdir($directory, 0o775, true));
if (!$created && !is_dir($directory)) {
    throw new RuntimeException(sprintf('Cannot create "%s": %s', $directory, $error?->message ?? 'unknown error'));
}
```

- Only the levels in `CAPTURED` are kept quiet. A deprecation, or any other level, is passed on to the error handler
  that was installed before the call (else PHP's own), so it is never silently eaten.
- The scoped handler is removed even when the call throws; an exception the call throws is not caught.
- The return value decides. The captured error lets the caller tell "false because of a warning" from "false as a
  result", or say why in its own message.
- The capture lives in the call's own frame: nothing survives it.

## Worker-mode safety

The three `Service\*` classes are `final readonly` with no constructor parameters and no instance state; `Assert` and its traits declare no properties at all and expose only `static` methods. Either way nothing survives a request — safe to share across worker requests, and in fact intended to be reused. `DtoShapeReader` is `final readonly` with no state and reflects on every call; `SystemClock`'s only field is its readonly time zone, and every `now()` reads the time again. `KeyMaterial`, `Base64Url`, `DefaultPort`, `NumericHost`, `LoggedRequestTarget` and `ErrorCapture` are `final readonly` classes of static methods with no properties, and `RequestBodyError` holds constants only; `ErrorCapture`'s handler lives only for the duration of one `run()`.

## What's deliberately *not* here

- **HTTP helpers** — those live in `waffle-commons/http`. `DefaultPort`, `NumericHost`, `LoggedRequestTarget` and `RequestBodyError` are the exceptions: rules and names several components must agree on, with no message handling.
- **Generic string / array manipulation** — PHP's standard library plus a recent runtime makes it unnecessary. (Input *validation & cleansing* is the deliberate exception — see [`Assert`](#assert--input-validation--cleansing).)
- **Container interaction** — DI is `waffle-commons/container`'s job.
- **Logging** — `waffle-commons/log`.

The package is small on purpose. New helpers are added only when ≥2 components would consume them.

## Related

- [core.md](core.md) — `ControllerArgumentResolver` consumes `ReflectionInspector`.
- [event-dispatcher.md](event-dispatcher.md) — `ClassParser` is used by `AppKernelFactory::discoverAndRegisterListeners()`.
- [serializer.md](serializer.md) and [openapi.md](openapi.md) — both read DTOs through `DtoShapeReader`.
- [testing.md](testing.md) — the frozen clock that replaces `SystemClock` in tests.
