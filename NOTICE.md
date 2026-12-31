# NOTICE

`mustache` (`Blood-Libs/mustache`) is an independent, clean-room pure Blood
implementation of the Mustache v1.4 logic-less template engine.

## Upstream Reference & Specifications Studied

- **Rust Reference Crate:** `nickel-org/rust-mustache` (`mustache` `0.9.0`, crates.io)
  - **Repository:** <https://github.com/nickel-org/rust-mustache>
  - **Crate Version Studied:** `mustache 0.9.0`
  - **Original Authors / Copyright:** Erick Tryzelaar (`<erick.tryzelaar@gmail.com>`) and `rust-mustache` contributors (inspired by `vspy/mustache`, Copyright (c) 2010 Victor Bilyk)
  - **Original License:** Dual-licensed under MIT / Apache-2.0 (`MIT/Apache-2.0`)
- **Official Mustache Specification:** Mustache v1.4 specification test suites (`comments.json`, `delimiters.json`, `interpolation.json`, `inverted.json`, `partials.json`, `sections.json`).

## Semantics Implemented

- **Data Model & Builders (`data.blood`):** `Data` (`Null`, `Bool`, `Str`, `Vec`, `Map` backed by HashDoS-safe `std.SecureMap`), `MapBuilder`, `VecBuilder`, `PartialMap`, sans-I/O `PartialLoader` effect service, structural `std.Eq` for `Data`, and RFC 8259 JSON conversion (`Data.from_json` / `Data.from_json_bytes` / `Data.from_json_value`).
- **Single-Pass Bytecode Compiler (`compiler.blood`, `bytecode.blood`):** Flat contiguous 16-byte `Instr` arena with literal/segment/indent spans indexing directly into the single owned template `source`, exact Mustache standalone tag whitespace stripping, partial indentation propagation, set-delimiter tags (`{{=<% %>=}}`), triple-mustache (`{{{...}}}`) and ampersand (`{{&...}}`) unescaped tags, comments (`{{!...}}`), dotted names, implicit iterator (`.`), strict section nesting validation, and iterative transitive partial compilation (supporting recursive partials with isolated default `{{ }}` delimiters).
- **SIMD HTML Escaping (`escape.blood`):** 32-byte (`u8x32`) and 16-byte (`u8x16`) SIMD scan for the exact 5-character `mustache 0.9.0` escape set (`<`, `>`, `&`, `"`, `'` -> `&lt;`, `&gt;`, `&amp;`, `&quot;`, `&#39;`), bulk clean-slice writes, and indent-aware literal output.
- **Zero-Allocation Renderer (`render.blood`):** Stack-allocated `ScopeStack` index-path frame table with direct borrowed `top: Data` fast path, O(1) section/inverted skips, inline 256-byte indentation buffer with automatic overflow fallback, anti-DoS `MaxRecursionDepth` guard, and `@budget(max_heap_allocs: 0)` rendering via `Template.render_data_into`.

This repository contains no source code copied verbatim from any upstream crate;
all Blood source files are original implementations written in Blood `v0.0.26` and
licensed under the MIT License (see `LICENSE`).
