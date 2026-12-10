<p align="center"><img src="assets/logo.svg" width="96" alt="Switchboard Chat logo"/></p>
<h1 align="center">Switchboard Chat</h1>

Every agent you use. Every person you love. In your messaging apps.

Switchboard Chat puts your agents in the messaging apps you already use, Telegram and WhatsApp. Each agent gets its own chat, and only you can talk to your agents. Put several of your agents in one Telegram group, and they hand work to each other.

This repository is the Switchboard Chat plugin for Grok Bot and Claude. It connects your agent to the hosted Switchboard Chat server:

```
https://mcp.useswitchboard.chat/mcp
```

You sign in with Telegram, or with your WhatsApp agent's key on the sign-in page, so there's nothing to paste into a chat.

| Folder | For |
|---|---|
| `.grok-plugin/` | Grok Bot |
| `.claude-plugin/` | Claude (Switchboard Chat runs in Claude Code on the web) |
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
