# i18n

[English](README.md) | 简体中文

纯 Lin 国际化（i18n）库（`v0.1.0`，`Lin >= 0.22.0`）：支持 BCP-47 语言标签解析与回退链、CLDR 基数/序数复数规则、支持可选 HTML 转义与严格/回退模式的安全命名 `{param}` 插值，以及 JSON / TOML / `BundleSource`（兼容 KV 与 `@Embed`）资源包加载。

## 核心特性

- **BCP-47 语言标签解析与回退链**：`Locale.Parse` 可将 `"zh_hans_cn"` 等输入规范化为 `"zh-Hans-CN"`，并生成有序回退链（`["zh-Hans-CN", "zh-Hans", "zh-CN", "zh"]`）。
- **CLDR 基数与序数复数规则**：`SelectCardinalPlural` 与 `SelectOrdinalPlural` 返回 `PluralCategory`（`Zero`、`One`、`Two`、`Few`、`Many`、`Other`），覆盖 `en`、`zh`、`ja`、`ko`、`fr`、`de`、`es`、`ru`、`pl`、`ar` 及默认回退规则。
- **安全命名插值**：`Interpolate` 与 `Catalog.TF` 支持 `{param}` 占位符替换，提供 `EscapeMode.Html`（`EscapeHtml` 转义 `&`、`<`、`>`、`"`、`'`）与 `EscapeMode.None`，并可通过 `SetStrict` 切换缺键/缺参严格报错模式。
- **多种资源包加载方式**：支持 `LoadJson`、`LoadToml`（复用 `lin-community/toml`）、`AddMessages`，以及自定义 `BundleSource` Trait 实现（对接 KV 存储、内存字典或 `@Embed` 静态资源）。

## 安装

在 `lin.toml` 中添加依赖（要求 `lin = ">=0.22.0"`）：

```toml
[dependencies]
"lin-community/i18n" = ">=0.1.0"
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

在 `Lin 0.22.0-dev` 快照（native，commit `75f3b40`）上实测：

| 基准项 | 耗时 | 内存 / 分配次数 |
| --- | --- | --- |
| `BenchI18nTranslateInterpolate` | `3.4 us` | `639 B`，`21 allocs` |
| `BenchI18nPluralSelect` | `419.7 ns` | `96 B`，`3 allocs` |

## 跨目标支持与说明

- 已通过 `native --include-tests`、`x86_64-linux`、`wasm32-wasi`、`js-none` 零警告检查。
- 依赖 `lin-community/toml`（`>=0.2.0`）。面向扁平键值翻译包与 CLDR 整数基数/序数复数规则；不包含 ICU MessageFormat 嵌套语法及区域化日期/数字/货币格式化。

## 验证

```bash
lin fmt --check .
lin check --deny-warnings --include-tests .
lin check --target x86_64-linux --deny-warnings .
lin check --target wasm32-wasi --deny-warnings .
lin check --target js-none --deny-warnings .
lin test --no-cache .
```

## 许可证

Apache-2.0 — 详见 [LICENSE](LICENSE)。
