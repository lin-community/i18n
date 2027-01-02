# i18n

[English](README.md) | 简体中文

纯 Lin 国际化（i18n）库（`v0.1.4`，`Lin >= 0.22.0`）：支持零分配 BCP-47 语言标签解析与回退链、HTTP `Accept-Language` 语言协商、零分配 CLDR 基数/序数复数规则、安全命名 `{param}` 插值（`Interpolate`/`InterpolateInto`、`Catalog.TF`/`TFInto`/`TPluralInto`/`TOrdinalInto`，支持可选 HTML 转义与严格/回退模式），以及 JSON / TOML / `BundleSource`（兼容 KV 与 `@Embed`）资源包加载。

## 核心特性

- **BCP-47 语言标签解析、回退链与语言协商**：`Locale.Parse` 可将 `"zh_hans_cn"` 等输入规范化为 `"zh-Hans-CN"`（规范标签零分配）并生成有序回退链（`["zh-Hans-CN", "zh-Hans", "zh-CN", "zh"]`）；`ParseAcceptLanguage` / `NegotiateLocale` / `Catalog.Negotiate` 实现带 DoS 上限保护的 RFC 9110 `Accept-Language` 协商。
- **零分配 CLDR 基数与序数复数规则**：`SelectCardinalPlural` 与 `SelectOrdinalPlural` 返回 `PluralCategory`（`Zero`、`One`、`Two`、`Few`、`Many`、`Other`），覆盖 `en`、`zh`、`ja`、`ko`、`fr`、`de`、`es`、`ru`、`pl`、`ar` 及默认回退规则，达到 `0 B / 0 allocs`。
- **安全命名插值与零分配 `*Into` API**：`Interpolate` / `InterpolateInto`、`EscapeHtml` / `EscapeHtmlInto` 与 `Catalog.TF` / `TFInto` / `TPlural` / `TPluralInto` / `TOrdinal` / `TOrdinalInto` 采用单遍替换（免疫递归占位符炸弹），支持可选 HTML 转义与严格模式（`SetStrict`）。
- **多种资源包加载方式**：支持 `LoadJson`、`LoadToml`（复用 `lin-community/toml`）、`AddMessages`，以及自定义 `BundleSource` Trait 实现（对接 KV 存储、内存字典或 `@Embed` 静态资源）。

## 安装

在 `lin.toml` 中添加依赖（要求 `lin = ">=0.22.0"`）：

```toml
[dependencies]
"lin-community/i18n" = ">=0.1.4"
```

## 快速上手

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

## 基准测试

测于官方 `Lin 0.22.0`（`aarch64-macos`，`v0.1.5`，`lin bench --opt speed --samples 3 --time 150ms .`，`0 unsafe`，`0 FFI`）：

| 基准项 | 中位数 | 均值 | B/op | allocs/op |
| --- | ---: | ---: | ---: | ---: |
| `BenchI18nTranslateInterpolate` | `833.5 ns` | `864.9 ns` | `97 B` | `2` |
| `BenchI18nTranslateInterpolateInto`（`TFInto`，复用 `StringBuilder`） | `622.6 ns` | `615.9 ns` | `0 B` | `0` |
| `BenchI18nTranslatePlain`（`T`，BCP-47 回退查找） | `316.8 ns` | `332.9 ns` | `0 B` | `0` |
| `BenchI18nPluralSelect` | `77.9 ns` | `77.8 ns` | `0 B` | `0` |

## 跨目标支持与说明

- 已通过 `native --include-tests`、`x86_64-linux`、`x86_64-windows`、`wasm32-wasi`、`js-none` 零警告检查。
- 依赖 `lin-community/toml`（`>=0.2.0`）。面向扁平键值翻译包与 CLDR 整数基数/序数复数规则；不包含 ICU MessageFormat 嵌套语法及区域化日期/数字/货币格式化。

## 验证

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

## 许可证

Apache-2.0 — 详见 [LICENSE](LICENSE)。
