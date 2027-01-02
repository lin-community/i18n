# i18n

English | [简体中文](README.zh-CN.md)

Pure-Lin internationalization library (`v0.1.4`, `Lin >= 0.22.0`) providing zero-allocation BCP-47 locale parsing & fallback chains, HTTP `Accept-Language` negotiation, zero-allocation CLDR cardinal/ordinal plural rules, safe named `{param}` interpolation (`Interpolate`/`InterpolateInto`, `Catalog.TF`/`TFInto`/`TPluralInto`/`TOrdinalInto`) with optional HTML escaping and strict/fallback modes, and JSON / TOML / `BundleSource` (KV & `@Embed`-compatible) bundle loaders.

## Features

- **BCP-47 Locale Parsing, Fallback Chains & Negotiation**: `Locale.Parse` normalizes tags such as `"zh_hans_cn"` to `"zh-Hans-CN"` (zero-allocation for canonical tags), builds ordered fallback chains (`["zh-Hans-CN", "zh-Hans", "zh-CN", "zh"]`), and `ParseAcceptLanguage` / `NegotiateLocale` / `Catalog.Negotiate` implement RFC 9110 `Accept-Language` negotiation with DoS ceilings.
- **Zero-Allocation CLDR Cardinal & Ordinal Plurals**: `SelectCardinalPlural` and `SelectOrdinalPlural` return `PluralCategory` (`Zero`, `One`, `Two`, `Few`, `Many`, `Other`) across `en`, `zh`, `ja`, `ko`, `fr`, `de`, `es`, `ru`, `pl`, `ar`, and default fallback with `0 B / 0 allocs`.
- **Safe Named Interpolation & Zero-Alloc `*Into` APIs**: `Interpolate` / `InterpolateInto`, `EscapeHtml` / `EscapeHtmlInto`, and `Catalog.TF` / `TFInto` / `TPlural` / `TPluralInto` / `TOrdinal` / `TOrdinalInto` substitute `{param}` placeholders in a single pass (immune to recursive placeholder bombs) with optional HTML escaping and configurable strict mode (`SetStrict`).
- **Flexible Bundle Loaders**: Load message catalogs via `LoadJson`, `LoadToml` (powered by `lin-community/toml`), `AddMessages`, or any custom `BundleSource` trait implementation (KV stores, in-memory maps, or `@Embed` assets).

## Installation

Add `i18n` to your `lin.toml` (requires `lin = ">=0.22.0"`):

```toml
[dependencies]
"lin-community/i18n" = ">=0.1.4"
```

## Quick Start

```lin
import i18n

var catalog = try i18n.Catalog.New("en")
catalog.SetEscapeMode(.Html)

try catalog.LoadToml("en", """
[messages]
greeting = "Hello, {name}!"
items_one = "{count} item"
items_other = "{count} items"
""")

var params: Map[String, String] = [:]
params.Set("name", "<b>Lin</b>")
let msg = try catalog.TF("en-US", "greeting", params)
// "Hello, &lt;b&gt;Lin&lt;/b&gt;!"

let plural = try catalog.TPlural("en-US", "items", 3, [:])
// "3 items"
```

## Benchmarks

Measured with the official `Lin 0.22.0` toolchain (`lin bench --opt speed --samples 3 --time 150ms .`) on `aarch64-macos` (`v0.1.5`, `0 unsafe`, `0 FFI`):

| Benchmark | Median | Mean | B/op | allocs/op |
| --- | ---: | ---: | ---: | ---: |
| `BenchI18nTranslateInterpolate` | `833.5 ns` | `864.9 ns` | `97 B` | `2` |
| `BenchI18nTranslateInterpolateInto` (`TFInto`, reusable `StringBuilder`) | `622.6 ns` | `615.9 ns` | `0 B` | `0` |
| `BenchI18nTranslatePlain` (`T`, BCP-47 fallback lookup) | `316.8 ns` | `332.9 ns` | `0 B` | `0` |
| `BenchI18nPluralSelect` | `77.9 ns` | `77.8 ns` | `0 B` | `0` |

## Cross-Target Support & Scope

- Checked with zero warnings on `native --include-tests`, `x86_64-linux`, `x86_64-windows`, `wasm32-wasi`, and `js-none`.
- Depends on `lin-community/toml` (`>=0.2.0`). Supports flat key-value message bundles and CLDR cardinal/ordinal integer plural rules; ICU MessageFormat nested syntax and locale-aware date/number/currency formatting are outside this package's scope.

## Verification

```bash
lin fmt --check .
lin check --deny-warnings --include-tests .
lin check --target x86_64-linux --deny-warnings .
lin check --target x86_64-windows --deny-warnings .
lin check --target wasm32-wasi --deny-warnings .
lin test --no-cache .
lin test --no-cache --opt speed .
lin test --no-cache --race .
lin test --no-cache --ubsan .
lin bench --opt speed --samples 3 --time 150ms .
```

## License

Apache-2.0 — see [LICENSE](LICENSE).
