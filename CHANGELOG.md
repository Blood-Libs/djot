# Changelog

All notable changes to `Blood-Libs/djot` will be documented in this file.

## [0.1.0] - 2026-12-30

### Added
- Pure Blood (`v0.0.26`, `caps: []`, `0 unsafe`, `deps: []`) implementation of John MacFarlane's Djot markup language inspired by `hellux/jotdown` (`5c0d252ccb8ac9bf351759e0833d90a06d068991`).
- **Attributes parser (`attr.blood`):** full state-machine parser for `{#id .class key=val key="quoted \"val\"" % comment %}` including multi-line quoted values, multi-line comments, consecutive attribute blocks, class accumulation, last-write-wins for `id`/keys, ASCII punctuation backslash unescaping, and both source-order (`unique_pairs`) and canonical (`canonical_pairs`) iteration.
- **Block parser (`block.blood`):** headings (`#`..`######`) with nested `<section>` and deduplicated auto-IDs, paragraphs, thematic breaks (`---`, `***`, `___`), blockquotes, fenced code/raw blocks (`` ``` ``, `~~~`), fenced divs (`:::`), bullet/ordered/task/description lists (tight/loose + Roman/Alpha disambiguation), pipe tables with alignment and captions, link reference definitions with attachable attributes, footnote definitions, block attributes, and `max_depth = 64` recursion guard.
- **Inline parser (`inline.blood`):** emphasis, strong, highlight, insert, delete, superscript, subscript (bare and braced), multi-backtick verbatim with symmetric space stripping and raw inline (`{=html}`), inline/display math (`` $`...` `` / `` $$`...` ``), inline/reference/collapsed links and images, autolinks and emails, spans and word attributes, footnote references, symbols, escapes, hard/soft breaks, and smart punctuation (directional/implicit quotes, em/en dashes, ellipsis).
- **AST, Events & JSON (`ast.blood`, `djot.blood`):** flat-arena `Document` AST, streaming `Event` vector, `Document.headings()` / `Document.links()`, and RFC 8259 JSON serialization (`to_json`, `to_json_pretty`) via `std.json.Writer`.
- **HTML5 Renderer (`html.blood`):** `render_html`, `document_to_html`, `events_to_html`, configurable `HtmlOptions` (`wrap_sections`, `table_sections` for `<thead>`/`<tbody>`, `canonical_attr_order`, `allow_raw_html`, `sanitize_urls`, `minified`, `indented`, plus `jotdown_compat` and `safe` presets), strict `& < > "` escaping, and footnote endnotes with `↩︎` backlinks.
- **Tests (`djot_tests.blood`, `property_tests.blood`):** 36 tests covering upstream `jotdown` conformance suites, HTML5/compat/safe modes, `max_depth` adversarial nesting, and `std.Tape` property/fuzz tests for determinism, XSS escaping, and trap-free parsing on arbitrary byte streams.
