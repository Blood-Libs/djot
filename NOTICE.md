# Notice and Attribution

`Blood-Libs/djot` is an independent pure-Blood implementation of **John MacFarlane's Djot markup language** — including its attributes parser, block parser, inline parser, streaming event model, flat-arena AST, HTML5 renderer, and RFC 8259 JSON exporter — inspired by and validated against the upstream Rust reference implementation:

- **Upstream repository:** `https://github.com/hellux/jotdown`
- **Exact commit SHA studied:** `5c0d252ccb8ac9bf351759e0833d90a06d068991`
- **Upstream license:** `MIT`
- **Upstream copyright & author:**
  ```text
  Copyright (c) 2022 Noah Hellman
  ```

Additional specifications referenced during implementation:
- John MacFarlane, *Djot Markup Language Syntax Specification* (`https://djot.net` / `jgm/djot`, MIT) — block and inline grammar, attribute syntax, smart punctuation rules, heading auto-ID generation, pipe tables, footnotes, and HTML5 output conventions.

All `.blood` source code in this repository was written from scratch in pure Blood (`v0.0.26`) with `caps: []`, `deps: []`, and zero `unsafe`, and is distributed under the MIT License (see [`LICENSE`](./LICENSE)).
