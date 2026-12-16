# SpicyGate for AI agents

Use [SpicyGate](https://spicygate.cc) from Claude Code, Codex, Cursor, VS Code, Gemini CLI, Cline, Windsurf and any other MCP client: generate images and videos and chat with open models through one pay-as-you-go API key.

> **One-click setup:** [spicygate.cc/agents](https://spicygate.cc/agents) (for people: Cursor / VS Code install buttons, one-line commands for Claude Code, Codex and Gemini CLI) · [spicygate.cc/agents.md](https://spicygate.cc/agents.md) (for agents: read it and set SpicyGate up for your user).

- **MCP endpoint:** `https://spicygate.cc/mcp` (Streamable HTTP, stateless; MCP `2026-07-28` and earlier handshake versions)
- **Auth:** `Authorization: Bearer <your SpicyGate API key>` — create a key at [spicygate.cc/console](https://spicygate.cc/console)
- **Official MCP Registry:** `cc.spicygate/spicygate`
- **Prices:** [spicygate.cc/pricing](https://spicygate.cc/pricing) (the `list_models` tool also returns live prices)
- **Glama:** [SpicyGate on Glama](https://glama.ai/mcp/connectors/cc.spicygate/spicygate): browse the tools, check the quality score, and try the server online in the [MCP Inspector](https://glama.ai/mcp/inspector)
- **LobeHub:** [lobehub.com/mcp/spicygate](https://lobehub.com/mcp/spicygate)

Low-refusal: legal creative prompts are not blocked, but content involving minors or real people without consent is always refused, and only text prompts are accepted (no image uploads).

## Tools

| Tool | What it does | Needs a key |
|---|---|---|
| `list_models` | Models with ids, descriptions and prices (filter by `chat` / `image` / `video`) | no |
| `get_balance` | Remaining credits (1,000 credits = $1) | yes |
| `chat` | Send a prompt or an OpenAI-style `messages` array to a chat model | yes |
| `generate_image` | Text-to-image; waits for the result and returns image URLs | yes |
| `generate_video` | Text-to-video; returns a task id right away (videos take 1–5 minutes) | yes |
| `get_task` | Status and result URLs of an image/video task; can wait up to 90 s | yes |

Generation is charged up front and refunded automatically if it fails.

## Setup

Put your key in an environment variable first:

```bash
export SPICYGATE_API_KEY=sg-...
```

### Claude Code

```bash
claude mcp add --transport http spicygate https://spicygate.cc/mcp \
  --header "Authorization: Bearer $SPICYGATE_API_KEY" --scope user
```

Or install the plugin from this repo (MCP server + skill):

```bash
claude plugin marketplace add spicygate/spicygate-agents
claude plugin install spicygate@spicygate
```

### OpenAI Codex

`~/.codex/config.toml`:

```toml
[mcp_servers.spicygate]
url = "https://spicygate.cc/mcp"
bearer_token_env_var = "SPICYGATE_API_KEY"
```

### Cursor

`~/.cursor/mcp.json` (or `.cursor/mcp.json` in a project):

```json
{
  "mcpServers": {
    "spicygate": {
      "url": "https://spicygate.cc/mcp",
      "headers": { "Authorization": "Bearer ${env:SPICYGATE_API_KEY}" }
    }
  }
}
```

### VS Code / GitHub Copilot

`~/.copilot/mcp-config.json` or `.mcp.json` in the workspace root:

```json
{
  "mcpServers": {
    "spicygate": {
      "type": "http",
      "url": "https://spicygate.cc/mcp",
      "headers": { "Authorization": "Bearer ${SPICYGATE_API_KEY}" },
      "tools": ["*"]
    }
  }
}
```

### Gemini CLI

```bash
gemini mcp add --transport http --header "Authorization: Bearer $SPICYGATE_API_KEY" spicygate https://spicygate.cc/mcp
```

### Cline

```json
{
  "mcpServers": {
    "spicygate": {
      "type": "streamableHttp",
      "url": "https://spicygate.cc/mcp",
      "headers": { "Authorization": "Bearer sg-..." }
    }
  }
}
```

### Windsurf

```json
{
  "mcpServers": {
    "spicygate": {
      "serverUrl": "https://spicygate.cc/mcp",
      "headers": { "Authorization": "Bearer ${env:SPICYGATE_API_KEY}" }
    }
  }
}
```

## Agent skill

[`skills/spicygate/SKILL.md`](skills/spicygate/SKILL.md) teaches an agent how to use SpicyGate well (pick a model, confirm cost, wait for videos, save results). It works with or without MCP.

- Claude Code: install the plugin above.
- Codex and other tools that read `~/.agents/skills`: copy `skills/spicygate` there, or run `npx skills add spicygate/spicygate-agents`.

## Without MCP

The same key works with the OpenAI-compatible REST API at `https://spicygate.cc/v1`:

- `POST /v1/chat/completions` — chat (streaming supported)
- `POST /v1/tasks` then `GET /v1/tasks/{id}` — images and videos
- `GET /v1/models`, `GET /v1/balance`

Full docs: [spicygate.cc/docs](https://spicygate.cc/docs) · machine-readable summary: [spicygate.cc/llms.txt](https://spicygate.cc/llms.txt)

## Support

support@spicygate.cc · Telegram [@spicygate_chat](https://t.me/spicygate_chat)
