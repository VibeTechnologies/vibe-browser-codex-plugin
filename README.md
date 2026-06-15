# Vibe Browser Codex Plugin

[![HOL Guard Scanner](https://img.shields.io/badge/HOL%20Guard-passing-00a67e)](https://github.com/hashgraph-online/hol-guard)
[![License: Apache 2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](./LICENSE)

This repository wraps [`@vibebrowser/mcp`](https://github.com/VibeTechnologies/vibe-mcp) as a Codex plugin that is ready for one-click installation in the Codex app.

It keeps the runtime thin on purpose:

- MCP server: `npx -y @vibebrowser/mcp@latest start`
- Plugin metadata: `.codex-plugin/plugin.json`
- Codex MCP wiring: `.mcp.json`
- A focused skill for driving the user's real browser

## What this plugin gives you

- A Codex-native plugin manifest for the Vibe Browser MCP server.
- A zero-code wrapper around the published `@vibebrowser/mcp` package.
- A skill that teaches Codex to drive the user's **real, already-logged-in Chrome** — not a throwaway headless profile.
- Multi-agent friendly: the Vibe relay lets several agents share one browser session.

## How it works

```text
Codex -> vibe-browser MCP server (@vibebrowser/mcp) -> Vibe relay -> Vibe Chrome extension -> your real browser
```

The MCP server connects to the user's browser through the Vibe extension and relay (local or the public `wss://relay.api.vibebrowser.app`). Tools include navigate, accessibility snapshot, click, fill, type, screenshot, and tab management.

## Requirements

- Node.js 20.19+ (or a newer maintenance LTS) and `npx`.
- Google Chrome with the [Vibe browser extension](https://vibebrowser.app) installed and external AI agent control enabled.

## Install

Add this repository as a Codex marketplace source, then install the `vibe-browser` plugin from it. See the upstream project for MCP and relay details: <https://github.com/VibeTechnologies/vibe-mcp>.

## Security

This wrapper ships no credentials and executes no bundled code; it only declares how Codex should launch the published MCP server. See [SECURITY.md](./SECURITY.md). The plugin is validated in CI with the [HOL AI Plugin Scanner](https://github.com/hashgraph-online/hol-guard).

## License

[Apache-2.0](./LICENSE).
