# `mustache` — Pure Blood Mustache v1.4 Template Engine

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/mustache/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/mustache/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/mustache@v0.1.0`
> **Docs & Benchmarks:** [blood-libs.github.io/mustache/](https://blood-libs.github.io/mustache/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Web, HTTP & Wire Protocols

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.295 ms | 0.674 ms | **Blood 2.29× faster** |
| WASM32 `Oz` gz | 63.7 KiB | 46.4 KiB | +37% |
| Native ELF / RSS | 303.1 KiB / 2664 KiB | 404.9 KiB / 3232 KiB | -25% ELF |
| LLVM Tests | 30/30 passed (4.38s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Clean-room, zero-allocation-render **Mustache v1.4** logic-less template engine in pure **Blood `v0.0.26`** with full semantic parity against [`nickel-org/rust-mustache`](https://github.com/nickel-org/rust-mustache) (`mustache 0.9.0`, `MIT/Apache-2.0`) and the official Mustache Specification.

## Capabilities & Scope

- **Complete Mustache v1.4 Syntax (`compiler.blood`, `bytecode.blood`):**
  - HTML-escaped interpolation `{{var}}` (`<`, `>`, `&`, `"`, `'` -> `&lt;`, `&gt;`, `&amp;`, `&quot;`, `&#39;` — exact `mustache 0.9.0` character-for-character mapping).
  - Unescaped interpolation via both triple mustache `{{{var}}}` (including alternate-delimiter `<%{var}%>`) and ampersand `{{& var}}`.
  - Sections `{{#sec}}...{{/sec}}` (truthy flags, context-pushing maps/strings, list iteration) and inverted sections `{{^inv}}...{{/inv}}`.
  - Comments `{{! ... }}` (single-line and multi-line) and set-delimiter tags `{{=<% %>=}}` (including single-byte, multi-byte, and Unicode delimiters).
  - Dotted names `a.b.c` (walking the context stack upwards for the first segment `a`, then strictly downwards for `.b.c` with no outer-scope fallback on broken chains) and implicit iterator `.`.
  - Exact Mustache standalone line stripping (`#`, `^`, `/`, `!`, `=`, `>`) across LF and CRLF line endings, start/end of input, and consecutive indented standalone lines.
  - Sans-I/O partials `{{> partial}}` via in-memory `PartialMap` or algebraic effect `service PartialLoader`, with exact standalone leading-whitespace indentation propagated to every non-empty line, independent default `{{ }}` delimiters inside partials, recursive partial support, and an anti-DoS `MaxRecursionDepth` guard (`default: 64`).
- **Flat Bytecode Arena & Zero-Allocation Render (`render.blood`, `escape.blood`):**
  - Compiles templates in a single pass into contiguous 16-byte `Instr` bytecode with byte-span slices indexing directly into the template source (no per-token `String`, `Vec<String>`, or recursive AST heap allocations).
  - SIMD-accelerated HTML escaping (`std.simd.u8x32` / `u8x16`) scanning 32 bytes per step and bulk-copying clean runs straight into `std.bytes.Bytes`.
  - Stack-allocated index-path `ScopeStack` with direct borrowed `top: Data` fast path — proven `@budget(max_heap_allocs: 0)` for `Template.render_data_into` on pre-allocated reusable `Bytes` buffers (including nested sections, dotted names, HTML escaping, custom delimiters, and indented recursive partials).
- **HashDoS-Safe Data Model & Builders (`data.blood`):**
  - `Data` (`Null`, `Bool`, `Str`, `Vec`, `Map(std.SecureMap<str, Data>)`) with structural `std.Eq`, ergonomic `from_i64` / `from_u64` / `from_f64` / `from_json` / `from_json_bytes` / `from_json_value`, and fluent `MapBuilder` / `VecBuilder`.
- **Verified & Fuzz-Hardened:**
  - All 115 official Mustache Spec tests (`comments.json`, `delimiters.json`, `interpolation.json`, `inverted.json`, `partials.json`, `sections.json`), all upstream `mustache 0.9.0` parser/compiler/builder/template unit tests, 3 `@budget(max_heap_allocs: 0)` zero-alloc proofs, and `std.Tape` property + zero-trap fuzz suites.

## Installation

Add `mustache` to your `package.blood`:

```blood
Package {
    name: "my_app"
    src: "."
    deps: [
        Dep { name: "mustache", git: "https://github.com/Blood-Libs/mustache", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

### Compile & Render with `MapBuilder` / `VecBuilder`

```blood
let tpl: mustache.Template = mustache.compile_str("""
    <h1>{{title}}</h1>
    <ul>
    {{#items}}
      <li>{{name}} — ${{price}} {{{badge}}}</li>
    {{/items}}
    {{^items}}
      <li>No items</li>
    {{/items}}
    </ul>
    """)?

let data: mustache.Data = mustache.MapBuilder.new()
    .insert_str("title", "Store & Catalog <2026>")
    .insert_vec("items") { move vb =>
        vb.push_map { move mb =>
            mb.insert_str("name", "Amp 'Pro'")
                .insert_f64("price", 49.95f64)
                .insert_str("badge", "<b>HOT</b>")
        }
    }
    .build()

let html: str = tpl.render_data_to_string(data)?
```

### Zero-Allocation Render into Reusable `std.bytes.Bytes`

```blood
let tpl: mustache.Template = mustache.compile_str("Hello, {{user.name}}!")?
let data: mustache.Data = mustache.Data.from_json("{\"user\":{\"name\":\"Alice & Bob\"}}")?
let out: std.bytes.Bytes = std.bytes.Bytes.with_capacity(256u64)

// Zero heap allocations per render (`@budget(max_heap_allocs: 0)`):
out.clear()
tpl.render_data_into(data, mut out)?
let rendered: str = out.to_str()?
```

### Partials with Indentation (`PartialMap` or `service PartialLoader`)

```blood
let partials: mustache.PartialMap = mustache.PartialMap.new()
    .with_partial("item", "- {{name}}\n")
let tpl: mustache.Template = mustache.compile_str_with_partials(
    "Items:\n{{#items}}\n  {{> item}}\n{{/items}}",
    partials,
)?
```

## Parity & Coverage vs Upstream `mustache 0.9.0` & Mustache v1.4 Spec

| Capability | Upstream `mustache 0.9.0` | `mustache` `v0.1.0` |
|---|---|---|
| `{{var}}` HTML escaping (`<`, `>`, `&`, `"`, `'` -> `&#39;`) | Yes | Yes (SIMD `u8x32`/`u8x16`, bit-identical) |
| `{{{var}}}` & `{{& var}}` unescaped interpolation | Yes | Yes (incl. alt delimiters `<%{var}%>`) |
| `{{#sec}}...{{/sec}}` & `{{^inv}}...{{/inv}}` sections | Yes | Yes (flat bytecode jump table) |
| Dotted names `a.b.c` & implicit iterator `.` | Yes | Yes (strict broken-chain rule) |
| Comments `{{! ... }}` & set-delimiter `{{=<% %>=}}` | Yes | Yes (1-byte, multi-byte & UTF-8 delims) |
| Standalone tag whitespace stripping (LF & CRLF) | Partial (skips indented standalone tag right after another standalone tag) | Full Mustache v1.4 spec compliance |
| Partials `{{> name}}` with standalone indentation | Filesystem only (`std::fs::File`) | Sans-I/O `PartialMap` + `service PartialLoader` (`caps: []`) |
| Recursive partial anti-DoS guard (`MaxRecursionDepth`) | No (stack overflow on cycles) | Yes (configurable, default `64`) |
| `Data`, `MapBuilder`, `VecBuilder` + JSON conversion | Yes (`HashMap` + `serde`) | Yes (`std.SecureMap` HashDoS-safe + `Data.from_json`) |
| Zero-allocation render hot path (`@budget(max_heap_allocs: 0)`) | No (`Vec` alloc per `{{var}}`) | Yes (`Template.render_data_into`) |
| Optional `~lambdas` (`Data::Fun` boxed `FnMut` closures) | Yes | Not included (pure logic-less core; Blood forbids capturing closures in data structs) |
| Freestanding `wasm32-unknown-unknown` (`0` host imports) | Yes (`compile_str` only) | Yes (`caps: []`, `0 unsafe`, full partials support) |

## Known Limitations

- **Logic-less core (no `Data::Fun` lambdas):** Because Blood intentionally forbids storing capturing closures in data structures and Mustache lambdas are an optional spec extension (`~lambdas.json`), dynamic callable `Data::Fun` callbacks are omitted in favor of pure logic-less templates.
- **Sans-I/O partials:** Filesystem loading (`compile_path`) is intentionally excluded so the core stays `caps: []` and freestanding on `wasm32-unknown-unknown`; callers that want disk or network partial loading can implement a `layer` for `service PartialLoader`.
- **Empty string truthiness:** `Data.Str("")` is treated consistently as falsy in both `{{#s}}` and `{{^s}}` (matching `mustache 0.9.0` for `{{#s}}` while keeping `{{^s}}` its exact logical complement).
- **Standalone line stripping parity note:** Unlike `mustache 0.9.0` (which skips stripping leading spaces on a standalone tag immediately following another standalone tag on the prior line, such as `  {{> user}}\n` inside `{{#names}}\n`), this engine implements the full Mustache v1.4 standalone specification.

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `mustache` 0.9.0 using identical fixtures, identical FNV-1a 64-bit output checksums (`4063479613809256851`), ABBA interleaving, and `5×` liveness gates. Full harness and all 330 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 320-mustache Benchmark Workload (Mustache v1.4 Compile + JSON Context + Full HTML Render)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.295 ms/call | 0.674 ms/call | **Blood 2.29× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 2664 KiB | 3232 KiB | -18% |
| **Native ELF binary** (stripped release) | 303.1 KiB | 404.9 KiB | -25% |
| **Release build time** (cold) | 2.3s | 8.9s | 3.9× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.411 ms/call | 0.771 ms/call | **Blood 1.88× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 184.6 KiB / **76.8 KiB** | 132.2 KiB / 51.3 KiB | +50% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 127.4 KiB / **63.7 KiB** | 101.0 KiB / 46.4 KiB | +37% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=30 executed=30 passed=30 failed=0 skipped=0 refused=0` (4.38s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 2.29× faster natively** (`0.295 ms` vs `0.674 ms`) and **Blood is 1.88× faster in WASM32** (+37% `Oz` gz), with `0 unsafe`, `caps: []`, -25% native ELF, and -18% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## Credits & License

- Licensed under the **MIT License** (see [`LICENSE`](LICENSE)).
- Upstream attribution and specification notes are documented in [`NOTICE.md`](NOTICE.md).
