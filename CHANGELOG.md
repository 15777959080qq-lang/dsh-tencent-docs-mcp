# Changelog

All notable changes to this project are documented in this file.

The format follows [Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/),
and this project adheres to
[Semantic Versioning 2.0.0](https://semver.org/spec/v2.0.0.html).

Version sections are ordered newest first. `Added`, `Changed`, `Deprecated`,
`Removed`, `Fixed`, and `Security` are the only category headings used.

## [Unreleased]

## [1.0.0] - 2026-11-26

First public release. Configuration-only bundle; no runtime JavaScript is
shipped, so DSH loads it without a build step.

### Added

- Five `@deepseek-ai/dsh-mcp-client` rows covering the Tencent Docs
  personal-edition services, each under its own tool namespace:

  | Row id | `serverName` | Endpoint |
  |---|---|---|
  | `tdoc-mcp-docs` | `tencent-docs` | `https://docs.qq.com/openapi/mcp` |
  | `tdoc-mcp-slide` | `tencent-slide` | `https://docs.qq.com/api/v6/slide/mcp` |
  | `tdoc-mcp-doc` | `tencent-doc` | `https://docs.qq.com/api/v6/doc/mcp` |
  | `tdoc-mcp-sheet` | `tencent-sheet` | `https://docs.qq.com/api/v6/sheet/mcp` |
  | `tdoc-mcp-form` | `tencent-form` | `https://docs.qq.com/api/v6/form/mcp` |

- Token resolution through `TENCENT_DOCS_TOKEN`, evaluated by the Loader's
  `!!js` expression, with documented rotation steps.
- `locale/en.json` and `locale/zh.json` display metadata, an original SVG icon,
  and bilingual detail documents with a shared text-free feature image.

### Changed

- Token plumbing uses the environment variable alone. The Loader evaluates
  `!!js` with `process` in scope but **without** `require`, so every
  file-reading fallback returned an empty string in practice and was dropped
  rather than left in place as dead code. Rotate a token with `setx` followed by
  a Harness restart.
- `failOnStartupError` stays `false` on all five rows: a missing or expired token
  removes only those tools, and the rest of the profile keeps starting.

### Security

- No credential is stored in this repository. The patch contains only
  `process.env.TENCENT_DOCS_TOKEN` references; an unresolved value produces an
  empty `Authorization` header.

[Unreleased]: https://github.com/15777959080qq-lang/dsh-tencent-docs-mcp/compare/v1.0.0...HEAD
[1.0.0]: https://github.com/15777959080qq-lang/dsh-tencent-docs-mcp/releases/tag/v1.0.0
