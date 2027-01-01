# `djot` (Blood)

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/djot/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/djot/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/djot@v0.2.0`
> **Docs & Benchmarks:** [blood-libs.github.io/djot/](https://blood-libs.github.io/djot/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Web, HTTP & Wire Protocols

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.991 ms | 1.639 ms | **Blood 1.65× faster** |
| WASM32 `Oz` gz | 60.1 KiB | 52.2 KiB | +15% |
| Native ELF / RSS | 345.5 KiB / 2204 KiB | 453.0 KiB / 2264 KiB | -24% ELF |
| LLVM Tests | 36/36 passed (1.88s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Pure Blood (`v0.0.26`) implementation of **John MacFarlane's Djot markup language** — attributes parser, block parser, inline parser, streaming events, flat-arena AST, HTML5 renderer, and RFC 8259 JSON exporter, inspired by and validated against [`hellux/jotdown`](https://github.com/hellux/jotdown).

- **`caps: []` & `0 unsafe`:** 100% pure Blood with zero external dependencies (only `std`).
- **Portable:** compiles cleanly for native LLVM, the BIR VM, and freestanding `wasm32-unknown-unknown`.
- **Hardened:** `max_depth = 64` recursion/nesting guard against adversarial documents, deterministic SipHash-keyed `std.SecureMap` for untrusted labels/IDs, strict HTML escaping, and optional safe mode (`allow_raw_html: false`, `sanitize_urls: true`).

## Installation

```sh
blood pkg add github:Blood-Libs/djot@v0.2.0
```

## Quick Start

```blood
namespace example

pub fn demo() fails { std.json.Bad } {
    let src: str = "{.lead}\n# Hello *Djot*\n\nVisit [Djot][site] and check `code` or $`E = mc^2`[^1].\n\n| Name | Score |\n|:-----|------:|\n| Ada  | 100   |\n^ Results\n\n[site]: https://djot.net\n[^1]: Footnote body.\n"

    // Direct HTML5 rendering
    let _html: str = djot.render_html(src)

    // Structured AST + queries + JSON export
    let doc: djot.Document = djot.parse(src)
    let _headings: Vec<djot.HeadingInfo> = doc.headings()
    let _links: Vec<djot.LinkInfo> = doc.links()
    let _doc_html: str = djot.document_to_html(doc)
    let _json: str = djot.to_json(doc)
    let _pretty: str = djot.to_json_pretty(doc)?
}
```

### Custom Parse & HTML5 Options

```blood
namespace example

pub fn safe_demo(untrusted: str) -> str {
    let parse_opts: djot.ParseOptions = djot.ParseOptions {
        max_depth: 32u64,
        smart_punctuation: true,
        allow_underscore_thematic_break: true,
    }
    let html_opts: djot.HtmlOptions = djot.HtmlOptions {
        wrap_sections: false,
        allow_raw_html: false,
        sanitize_urls: true,
        ..djot.HtmlOptions.default()
    }
    djot.render_html_with_options(untrusted, parse_opts, html_opts)
}
```

### Presets on `HtmlOptions`

- `HtmlOptions.default()` — HTML5 with `<section id="...">`, `<thead>`/`<tbody>`, deterministic canonical attribute order (`id`, `class`, remaining keys), raw `=html` enabled.
- `HtmlOptions.jotdown_compat()` — matches `hellux/jotdown` HTML output byte-for-byte (omits `<thead>`/`<tbody>`, preserves first-seen source attribute order).
- `HtmlOptions.safe()` — disables raw `=html` pass-through and strips dangerous URI schemes (`javascript:`, `vbscript:`, `data:`) in links, images, and `href`/`src` attributes.
- `HtmlOptions.minified()` — omits inter-block newlines and indentation.
- `HtmlOptions.indented(indent_str, initial_indent)` — pretty-indented block HTML.

## Module Layout

| File | Responsibility |
|---|---|
| `attr.blood` | `Attributes`, `AttributeEntry`, `AttributeKind`, `AttributePair`, `AttrError`, state-machine parser/validator (`{#id .cls k=v k="q" % cmt %}`), backslash unescaping, `unique_pairs`, `canonical_pairs` |
| `ast.blood` | `ParseOptions`, `MAX_DEPTH`, `Span`, `Event`, `Container`, `ListKind`, `Alignment`, `LinkType`, flat-arena `Document`, `BlockNode`, `InlineNode`, `LinkDef`, `FootnoteDef` |
| `block.blood` | Block tree parser (headings & nested sections, paragraphs, thematic breaks `---`/`***`/`___`, blockquotes, fenced code/raw/div blocks, bullet/ordered/task/description lists with tight/loose & Roman/Alpha disambiguation, pipe tables with alignment & captions, link & footnote definitions, block attributes, `max_depth` guard) |
| `inline.blood` | Inline lexer & parser (`_em_`, `*strong*`, `{=mark=}`, `{+ins+}`, `{-del-}`, `^sup^`, `~sub~`, multi-backtick verbatim & raw inline, inline/display math `` $`...` ``/`` $$`...` ``, links/images/autolinks, spans & word attributes, footnotes, symbols, escapes, hard/soft breaks, smart punctuation & explicit directional quotes) |
| `html.blood` | HTML5 renderer (`HtmlOptions`, `render_html`, `document_to_html`, `events_to_html`, `escape_html_text`, `escape_html_attr`, `is_safe_url`, footnotes endnotes & `↩︎` backlinks) |
| `djot.blood` | Public parser facade (`parse`, `parse_with_options`, `parse_events`), pre-pass heading auto-ID deduplication & reference resolution, flat-arena AST builder, `Document.headings`/`Document.links`, RFC 8259 JSON exporter (`to_json`, `to_json_pretty`) via `std.json.Writer` |

## Parity & Coverage vs Upstream (`hellux/jotdown` v0.10.0)

| Feature Area | Upstream (`jotdown`) | `Blood-Libs/djot` v0.1.0 | Notes |
|---|---|---|---|
| Attributes (`#id`, `.class`, `k=v`, quoted, multiline, escapes, `% comments %`) | Supported | Supported | Preserves raw entries; provides both `unique_pairs()` (source order) and `canonical_pairs()` (`id`, `class`, rest) |
| Headings (`#`..`######`), nested `<section>`, deduplicated auto-IDs | Supported | Supported | Configurable `wrap_sections` (`true` by default); implicit `[Heading][]` links |
| Paragraphs, thematic breaks (`---`, `***`, `___`), blockquotes | Supported | Supported | `___` thematic breaks supported (configurable via `allow_underscore_thematic_break`) |
| Fenced code blocks (`` ``` ``, `~~~`), raw blocks (`=html`), fenced divs (`:::`) | Supported | Supported | Handles indent stripping and nested code fences inside fenced divs |
| Lists: bullet, ordered (`1.`/`1)`/`(1)`/`a.`/`A)`/`i.`/`I.`), task, description, tight/loose | Supported | Supported | Includes Roman/Alpha disambiguation (`i.` + `j.` → alpha `start="9"`) |
| Pipe tables (alignments, captions, verbatim pipes, escaped pipes) | Supported | Supported | Emits `<thead>`/`<tbody>` by default; `HtmlOptions.jotdown_compat()` matches jotdown |
| Inline formatting (`_`, `*`, `{=...=}`, `{+...+}`, `{-...-}`, `^`, `~`, braced variants) | Supported | Supported | Bidirectional whitespace rules + braced explicit overrides |
| Verbatim, raw inline (`=html`), inline & display math (`` $`...` `` / `` $$`...` ``) | Supported | Supported | Multi-backtick matching, symmetric space stripping, backslash safety |
| Links, images, autolinks, emails, link reference defs with attributes, spans, word attrs | Supported | Supported | Merges definition attributes before inline attributes; optional `sanitize_urls` |
| Footnotes (references, nested defs, chained refs, endnotes + `↩︎` backlinks) | Supported | Supported | Cycle-safe against self-referential footnotes |
| Smart punctuation (`"`, `'`, `{"`/`"}`/`{'`/`'}`, `---`, `--`, `...`) | Supported | Supported | Configurable via `ParseOptions.smart_punctuation` |
| Flat-arena AST, streaming events, JSON exporter | Events only | Events + Flat-Arena AST + JSON | `to_json` / `to_json_pretty` via `std.json.Writer` |
| CLI binary (`jotdown` bin) | Included | Out of scope (pure library) | Pure `caps: []` library crate; zero OS/stdio dependencies |

## Known Limitations

- **Math syntax follows the official Djot specification:** inline math uses `` $`...` `` and display math uses `` $$`...` `` (so currency like `$5 and $10` stays literal text, matching `jotdown` and `djot.js`).
- **Pull-iterator vs materialized events:** `parse_events` materializes a `Vec<Event>` in one pass rather than exposing a lazy Rust `Iterator` (since Blood has no streaming borrow-lifetime iterator trait).
- **CLI binary:** not included; this package is a pure `caps: []` library compatible with native, BIR VM, and `wasm32-unknown-unknown`.

## Verification

```sh
blood check
blood test --engine vm
blood lint
```

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.2.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `jotdown` 0.10.0 using identical fixtures, identical FNV-1a 64-bit output checksums (`14045693433146193206`), ABBA interleaving, and `5×` liveness gates. Full harness and all 340 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 79-djot Benchmark Workload (Djot Markup Parse & HTML5 Render)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.991 ms/call | 1.639 ms/call | **Blood 1.65× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 2204 KiB | 2264 KiB | -3% |
| **Native ELF binary** (stripped release) | 345.5 KiB | 453.0 KiB | -24% |
| **Release build time** (cold) | 3.3s | 5.0s | 1.5× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 1.467 ms/call | 2.183 ms/call | **Blood 1.49× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 234.1 KiB / **77.2 KiB** | 161.4 KiB / 61.8 KiB | +25% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 146.9 KiB / **60.1 KiB** | 113.5 KiB / 52.2 KiB | +15% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=36 executed=36 passed=36 failed=0 skipped=0 refused=0` (1.88s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 1.65× faster natively** (`0.991 ms` vs `1.639 ms`) and **Blood is 1.49× faster in WASM32** (+15% `Oz` gz), with `0 unsafe`, `caps: []`, -24% native ELF, and -3% Peak RSS.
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

## License & Credits

Licensed under the [MIT License](./LICENSE). See [`NOTICE.md`](./NOTICE.md) for full upstream attribution (`hellux/jotdown` @ `5c0d252ccb8ac9bf351759e0833d90a06d068991`).
