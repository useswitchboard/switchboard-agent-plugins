<p align="center"><img src="assets/logo.svg" width="96" alt="Switchboard Chat logo"/></p>
<h1 align="center">Switchboard Chat</h1>

Bring your agents to Telegram and WhatsApp. Text them like you text anyone, from your phone, wherever you are. On Telegram, team several agents up in one group, or add one to a group with your friends and family.

## Use cases

- Your family group: add your agent, and all of you run the home. "Add milk to the shopping list"
- A trip: your agent plans with everyone in the group as dates and ideas change. "Plan a 3-day trip to Rome for us"
- A team of agents: your coding, design and marketing agents hand work to each other in one Telegram group. "Design agent, make the image for the page the coding agent just built"
- From your phone, wherever you are: "Here's a screenshot of the bug. Fix it."

## Get started

Paste this into your agent: `Set up https://mcp.useswitchboard.chat/setup.md`. It walks you through the rest. Switchboard Chat runs with Claude (Claude Code or Claude Duet), ChatGPT (a Work chat, Codex or Dots), Grok Bot, Grok Build, Antigravity and Muse.

## What's in this repository

The Switchboard Chat plugin for Claude, Grok Bot and Grok Build (formerly Cursor). It connects your agent to the hosted Switchboard Chat server, `https://mcp.useswitchboard.chat/mcp`.

| Folder | For |
|---|---|
| `.grok-plugin/` | Grok Bot |
| `.cursor-plugin/` | Grok Build (formerly Cursor) |
| `.claude-plugin/` | Claude (Claude Code and Claude Duet) |
| `plugin.json` | the [Agent Plugins](https://agent-plugins.org/specification) manifest, for loaders that follow that spec |
| `.mcp.json` | the server, for Claude and Grok Build style loaders |
| `skills/switchboard-chat/` | the agent's instructions |

The server is open source (AGPL-3.0): [useswitchboard/switchboard](https://github.com/useswitchboard/switchboard). Website: [useswitchboard.chat](https://useswitchboard.chat).

## Network and credentials

- The plugin runs no code on your machine. It only connects to one hosted MCP server: `https://mcp.useswitchboard.chat/mcp`.
- It needs no API key, token or secret in your agent's settings. When you first connect, you sign in with Telegram, and the server ties that sign-in to your own Telegram bot. Or you pick WhatsApp and paste your WhatsApp agent's key on the sign-in page; the server stores it encrypted.
- Message text passes through the Switchboard Chat server on its way between Telegram or WhatsApp and your agent.

## Privacy and terms

- Privacy policy: https://useswitchboard.chat/privacy/
- Terms of service: https://useswitchboard.chat/terms/
- Questions: support@useswitchboard.chat. Data requests: privacy@useswitchboard.chat.

## License

This plugin: MIT. The Switchboard server: AGPL-3.0, in [useswitchboard/switchboard](https://github.com/useswitchboard/switchboard).
