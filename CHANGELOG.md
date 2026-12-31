# Changelog

All notable changes to `mustache` (`Blood-Libs/mustache`) are documented here.

## [0.1.0] - 2026-12-31

### Added
- **Data Model & Builders (`data.blood`):** `Data` (`Null`, `Bool`, `Str`, `Vec`, `Map` backed by `std.SecureMap`), structural `std.Eq`, `MapBuilder`, `VecBuilder`, `PartialMap`, sans-I/O `service PartialLoader`, numeric helpers (`Data.from_i64`, `Data.from_u64`, `Data.from_f64`), and RFC 8259 JSON conversion (`Data.from_json`, `Data.from_json_bytes`, `Data.from_json_value`).
- **Flat Bytecode & Single-Pass Compiler (`bytecode.blood`, `compiler.blood`):** Contiguous 16-byte `Instr` arena referencing spans directly in the template source (`compile_str`, `compile_str_with_partials`, `compile_str_with_loader`), exact Mustache v1.4 standalone line stripping, standalone partial indentation capture, custom delimiters (`{{=<% %>=}}`), triple-mustache (`{{{...}}}`) and ampersand (`{{&...}}`) unescaped tags, comments (`{{!...}}`), dotted paths & implicit iterator `.`, strict section nesting validation (`EmptyTag`, `UnclosedTag`, `BadClosingTag`, `UnclosedSection`, `UnexpectedClose`, `UnbalancedUnescapeTag`, `MissingDelimiterClose`, `InvalidDelimiter`), and iterative transitive partial compilation.
- **SIMD HTML Escaping (`escape.blood`):** `std.simd.u8x32` / `u8x16` vectorized scanner for the exact `mustache 0.9.0` 5-character escape set (`<`, `>`, `&`, `"`, `'` -> `&lt;`, `&gt;`, `&amp;`, `&quot;`, `&#39;`), bulk clean-slice emission, and indent-aware literal writing.
- **Zero-Allocation Renderer (`render.blood`):** Stack-allocated `ScopeStack` index-path frames with borrowed `top: Data` fast path, `RenderOptions` with `MaxRecursionDepth` anti-DoS guard (default `64`), `Template.render_data_into` (`@budget(max_heap_allocs: 0)` on pre-allocated `Bytes`), `Template.render_data`, `Template.render_data_to_string`, `Template.render_json_to_string`, and `render_str`.
- **Verification Suite (`mustache_tests.blood`, `budget_property_tests.blood`):** All 115 official Mustache Spec tests (`comments`, `delimiters`, `interpolation`, `inverted`, `partials`, `sections`), all upstream `mustache 0.9.0` parser/compiler/builder/template unit tests, 3 `@budget(max_heap_allocs: 0)` zero-alloc proofs, and `std.Tape` property + zero-trap fuzz suites.
