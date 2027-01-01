# PickHash agent plugin 🌳

Audit an existing sports model's recorded predictions from your coding agent. The plugin connects to PickHash's **anonymous, read-only** MCP server and includes an audit skill to help distinguish original predictions, outcomes, and verifiable receipt inclusion.

This is an open-source integration wrapper, not the PickHash service or prediction engine. No subscriptions, keys, personal data, local executables, hooks, wagering or write access are included.

## Install

In an Agent Plugins-compatible host, import this public repository and review the MCP connection. In Grok Build, the standard plugin manifest is at the repository root; local import is described in the [plugin docs](https://docs.grok.com/build/agents-window/plugins#test-plugins-locally). If your host does not support plugins, configure the Streamable HTTP endpoint directly: `https://pickhash.com/api/mcp`.

For Codex CLI:

```sh
codex mcp add pickhash --url https://pickhash.com/api/mcp
```

For Claude Code:

```sh
claude mcp add --transport http pickhash https://pickhash.com/api/mcp
```

## Try the audit

Ask your agent:

> Look at the public tree computer_nba_props. Inspect receipt 03b74313da7f4667cd7afe2c85565a67cda051a889c9ddfe2d38d1686e3b0371 and check its proof. Report the original quote, timestamp, recorded outcome, and the proof's actual status.

[View the live example receipt](https://pickhash.com/r/03b74313da7f4667cd7afe2c85565a67cda051a889c9ddfe2d38d1686e3b0371). It was recorded before the game started and settled as a loss. The inclusion proof was verified on Jan 1, 2027, against PickHash's stored Dec 31 root. A verified proof does not certify a model's accuracy or establish an independent timestamp witness.

The public server exposes three tools:

| Tool | Purpose |
|---|---|
| view_tree | Inspect a public creator's record |
| inspect_receipt | Inspect an exact prediction receipt and results when available |
| check_proof | Check Merkle inclusion against the stored root |

The integration requires network access to pickhash.com; no local executable is installed. Respect the host's normal trust/allowlist prompts and rate limits. Public model data can be read by anyone; do not share personal or proprietary data with the service.

The live endpoint and manifest/configuration were tested locally against the Agent Plugins 1.0.0 schemas and real MCP tool responses. Grok Build client installation itself has not yet been tested. The hosted backend and marketplace functionality are **not** included in this repository. For a separate, user-authorized model-publishing integration, see [PickHash's public API guide](https://pickhash.com/lock/docs). Paid creator features are planned rather than live; no wagers or payments are required to view proof or record predictions.

[PickHash](https://pickhash.com) · [How it works](https://pickhash.com/how-it-works) · [Official MCP Registry entry](https://registry.modelcontextprotocol.io/v0/servers/io.github.ransombydesign-cpu%2Fpickhash/versions/1.0.0)

## License

MIT applies to the integration files here, not the PickHash service, brand assets, third-party data, or trademarks.

## Service policies and support

The hosted service is governed by [PickHash Terms](https://pickhash.com/terms) and [Privacy Policy](https://pickhash.com/privacy). Report integration issues in this repository's issue tracker. The plugin does not require a PickHash account or API key.
