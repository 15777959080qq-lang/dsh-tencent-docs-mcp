# dsh-tencent-docs-mcp

A configuration-only [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness)
bundle that connects the five Tencent Docs personal-edition MCP services, so the
agent can create, read, search, and edit online Tencent Docs.

Version 1.0.0 · MIT · see [CHANGELOG.md](CHANGELOG.md) for release history.

## What it adds

Five `@deepseek-ai/dsh-mcp-client` rows, one per service, each with its own tool
namespace:

| Row id | `serverName` | Endpoint | Tools |
|---|---|---|---|
| `tdoc-mcp-docs` | `tencent-docs` | `https://docs.qq.com/openapi/mcp` | General document API |
| `tdoc-mcp-slide` | `tencent-slide` | `https://docs.qq.com/api/v6/slide/mcp` | Slide editing |
| `tdoc-mcp-doc` | `tencent-doc` | `https://docs.qq.com/api/v6/doc/mcp` | Word editing |
| `tdoc-mcp-sheet` | `tencent-sheet` | `https://docs.qq.com/api/v6/sheet/mcp` | Sheet editing |
| `tdoc-mcp-form` | `tencent-form` | `https://docs.qq.com/api/v6/form/mcp` | Form building |

Tools appear as `mcp__<serverName>__<tool>`, for example
`mcp__tencent-docs__manage_create_file` or
`mcp__tencent-sheet__sheet_set_cell_value`.

## Requirements

- DeepSeek Harness 0.2.2-rc.5 or a release exposing
  `@deepseek-ai/dsh-mcp-client` with `transport: streamable-http`.
- A Tencent Docs personal-edition token from
  <https://docs.qq.com/scenario/open-claw.html>.

## Install

Point the DSH plugin manager at this directory:

```powershell
dsh plugin --profile <profile> install <path-to-this-repo>
```

Or install from the desktop UI: **Plugins** > **Add plugin** > select this
repository directory. The bundle activates on the next Harness restart.

## Token

All five endpoints accept the same personal-edition token, read from the
`TENCENT_DOCS_TOKEN` environment variable:

```
Authorization: !!js '(process.env.TENCENT_DOCS_TOKEN || "").trim()'
```

The Loader evaluates `!!js` expressions with `process` in scope but without
`require`, so a token cannot be read from a file inside the expression. Set the
variable, then restart the Harness; a running process keeps the environment it
was started with.

An empty value resolves to an empty `Authorization` header. Because
`failOnStartupError` is `false` on every row, that only leaves the affected rows
without tools, and the rest of the Harness keeps running.

## Token rotation

Get a new token at <https://docs.qq.com/scenario/open-claw.html>, then run:

```powershell
setx TENCENT_DOCS_TOKEN "<new-token>"
```

Restart the Harness afterwards so the new environment value is picked up.

## Turning it off

Disable this bundle in **Plugins**. Every `mcp__tencent-*` tool disappears; no
files outside the package are touched.

## Notes and limitations

- Token validity is not checked at activation. Expired credentials surface as
  `400006` on the first tool call.
- These are personal-edition endpoints. The SaaS deployment uses a different
  path and is not covered here.
- Document-type routing, per-category API details, and format guidance live in
  the companion `tencent-docs` skill, not in this bundle.

## License

MIT. See [LICENSE](LICENSE).
