# i18n

English | [简体中文](README.zh-CN.md)

Pure-Lin internationalization library (`v0.1.0`, `Lin >= 0.22.0`) providing BCP-47 locale parsing and fallback chains, CLDR cardinal and ordinal plural rules, safe named `{param}` interpolation with optional HTML escaping and strict/fallback modes, and JSON / TOML / `BundleSource` (KV & `@Embed`-compatible) bundle loaders.

## Features

- **BCP-47 Locale Parsing & Fallback Chains**: `Locale.Parse` normalizes tags such as `"zh_hans_cn"` to `"zh-Hans-CN"` and builds ordered fallback chains (`["zh-Hans-CN", "zh-Hans", "zh-CN", "zh"]`).
- **CLDR Cardinal & Ordinal Plurals**: `SelectCardinalPlural` and `SelectOrdinalPlural` return `PluralCategory` (`Zero`, `One`, `Two`, `Few`, `Many`, `Other`) across `en`, `zh`, `ja`, `ko`, `fr`, `de`, `es`, `ru`, `pl`, `ar`, and default fallback.
- **Safe Named Interpolation**: `Interpolate` and `Catalog.TF` substitute `{param}` placeholders with `EscapeMode.Html` (`EscapeHtml` escapes `&`, `<`, `>`, `"`, `'`) or `EscapeMode.None`, plus configurable strict mode (`SetStrict`) for missing keys/parameters.
- **Flexible Bundle Loaders**: Load message catalogs via `LoadJson`, `LoadToml` (powered by `lin-community/toml`), `AddMessages`, or any custom `BundleSource` trait implementation (KV stores, in-memory maps, or `@Embed` assets).

## Installation

Add `i18n` to your `lin.toml` (requires `lin = ">=0.22.0"`):

```toml
[dependencies]
"lin-community/i18n" = ">=0.1.0"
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

Verified on `Lin 0.22.0-dev` snapshot (native, commit `75f3b40`):

| Benchmark | Time | Memory / Allocs |
| --- | --- | --- |
| `BenchI18nTranslateInterpolate` | `3.4 us` | `639 B`, `21 allocs` |
| `BenchI18nPluralSelect` | `419.7 ns` | `96 B`, `3 allocs` |

## Cross-Target Support & Scope

- Checked with zero warnings on `native --include-tests`, `x86_64-linux`, `wasm32-wasi`, and `js-none`.
- Depends on `lin-community/toml` (`>=0.2.0`). Supports flat key-value message bundles and CLDR cardinal/ordinal integer plural rules; ICU MessageFormat nested syntax and locale-aware date/number/currency formatting are outside this package's scope.

## Verification

```bash
lin fmt --check .
lin check --deny-warnings --include-tests .
lin check --target x86_64-linux --deny-warnings .
lin check --target wasm32-wasi --deny-warnings .
lin check --target js-none --deny-warnings .
lin test --no-cache .
```

## License

Apache-2.0 — see [LICENSE](LICENSE).
