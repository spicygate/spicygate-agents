# SpicyGate for AI agents

Use [SpicyGate](https://spicygate.cc) from Claude Code, Codex, Cursor, VS Code, Gemini CLI, Cline, Windsurf and any other MCP or OpenAI-compatible client: generate 2K videos, high-definition images, and low-refusal chat with open models through one pay-as-you-go API key (no monthly subscription; prepaid credits via USDT/USDC or card).

> **One-click setup:** [spicygate.cc/agents](https://spicygate.cc/agents) (for people: Cursor / VS Code install buttons, one-line commands for Claude Code, Codex and Gemini CLI) · [spicygate.cc/agents.md](https://spicygate.cc/agents.md) (for agents: read it and set SpicyGate up for your user).

- **MCP endpoint:** `https://spicygate.cc/mcp` (Streamable HTTP, stateless; supports MCP `2026-07-28` `server/discover` and earlier `initialize` handshake versions)
- **OpenAI-compatible REST Base URL:** `https://spicygate.cc/v1` (`/v1/chat/completions`, `/v1/images/generations`, `/v1/tasks`, `/v1/models`, `/v1/balance`)
- **Auth:** `Authorization: Bearer <your SpicyGate API key>` — create a key at [spicygate.cc/console](https://spicygate.cc/console)
- **x402 Base USDC (`eip155:8453`, keyless HTTP 402):** `POST https://spicygate.cc/x402/images/generations` (keyless pay-per-image at `$0.07`–`$0.08`, gasless EIP-3009 USDC settlement) · `POST https://spicygate.cc/x402/topup` (mint or top up a reusable `sg-...` API key from `$2.99` USDC) — guide: [spicygate.cc/x402](https://spicygate.cc/x402)
- **Official MCP Registry:** `cc.spicygate/spicygate` (`1.1.0`)
- **Live machine-readable prices:** [spicygate.cc/api/pricing.json](https://spicygate.cc/api/pricing.json) · human table: [spicygate.cc/pricing](https://spicygate.cc/pricing)
- **Glama:** [SpicyGate on Glama](https://glama.ai/mcp/connectors/cc.spicygate/spicygate) (online [MCP Inspector](https://glama.ai/mcp/inspector))
- **LobeHub:** [lobehub.com/mcp/spicygate](https://lobehub.com/mcp/spicygate)
- **Cost & API Benchmark Guide:** [`docs/multimodal-api-cost-breakdown.md`](docs/multimodal-api-cost-breakdown.md)

Accounts are for adults (18+). Models are tuned for low refusal on creative work (though individual prompts may still be declined); content involving minors or identifiable real people without written consent is strictly prohibited, and face swaps are not offered.

## Featured Models & Pay-As-You-Go Pricing

Call `list_models` (no API key required) or fetch `GET https://spicygate.cc/api/pricing.json` for the live catalog. Representative rates (checked 2026-12-30; 1,000 credits = $1):

| Modality | Model ID | Highlights | Price (USD) |
|---|---|---|---|
| **Video** | `minimax-h3-uncensored` | 480p / 768p / 1080p / **2K**, 5–15 s, 6 aspect ratios, text- or first-frame-to-video | `$0.011/s` (480p) · `$0.015/s` (768p) · `$0.025/s` (1080p) · **`$0.03/s` (2K)** |
| **Video** | `seedance-2.6-flash-t2v` | Fast 720p / 1080p, 4–30 s, optional audio, text- or image-to-video | `$0.20/s` (720p) · `$0.40/s` (1080p) |
| **Video** | `seedance-2.6-t2v` | Flagship Seedance 2.6, 720p / 1080p, 4–30 s, optional audio | `$0.49/s` (720p) · `$1.20/s` (1080p) |
| **Video** | `wan3-t2v` | Wan 3.0 Spicy, 2–30 s, optional audio, first/last frame support | `$0.08/s` (480p) · `$0.16/s` (720p) · `$0.32/s` (1080p) |
| **Video** | `happywan-t2v` | Long continuous shots up to **45 s**, optional audio | `$0.115/s` (480p) · `$0.23/s` (720p) · `$0.46/s` (1080p) |
| **Image** | `seedream-5.5-spicy` | 1K / 2K high-definition text-to-image, 8 aspect ratios | `$0.04` (1K) · `$0.07` (2K) per image |
| **Image** | `qwen-image-3-uncensored` | Photoreal or anime, long prompt adherence, 1K / 2K | `$0.08` per image |
| **Image** | `cyberrealistic-pony-v9` / `realpony-xl` | Realistic SDXL portraits & photos, 7 aspect ratios | `$0.007` (0.5K) · `$0.011` (1K) · `$0.014` (2K) |
| **Image** | `wai-illustrious-sdxl` | Anime illustration SDXL | `$0.01` per image |
| **Chat** | `deepseek-v4.1-flash` | Low-refusal chat & roleplay, 1M context, 262K max output | `$0.12` in / `$0.48` out per 1M tokens |
| **Chat** | `glm-5.4-uncensored` | Reasoning + tool calling, 1M context | `$1.12` in / `$3.52` out per 1M tokens |
| **Chat** | `glm-5.3-uncensored` | Long-form creative writing & roleplay, 1M context | `$1.10` in / `$2.80` out per 1M tokens |

Generation is charged up front and **refunded automatically** if an upstream task fails.

## MCP Tools

| Tool | What it does | Needs a key |
|---|---|---|
| `list_models` | Models with ids, capabilities, accepted parameters, and live prices (filter by `chat` / `image` / `video`) | no |
| `get_balance` | Remaining credits (1,000 credits = $1) | yes |
| `chat` | Send a prompt or an OpenAI-style `messages` array to a chat model | yes |
| `generate_image` | Text-to-image; waits for completion (default 60 s) and returns long-term image URLs | yes |
| `generate_video` | Text-to-video; returns a `task_id` right away (videos take 1–5 minutes) | yes |
| `get_task` | Status and result URLs of an image/video task; can long-poll up to 90 s | yes |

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

[`skills/spicygate/SKILL.md`](skills/spicygate/SKILL.md) teaches an agent how to pick models, check per-second video costs before spending, handle strict-parameter models (`minimax-h3-uncensored`), poll video tasks, and surface machine-readable `402` top-up hints.

- Claude Code: install the plugin above.
- Codex and tools reading `~/.agents/skills`: copy `skills/spicygate` there, or run `npx skills add spicygate/spicygate-agents`.

## Without MCP (OpenAI-Compatible REST API)

The same Bearer key works directly against `https://spicygate.cc/v1`:

- `POST /v1/chat/completions` — OpenAI format chat & streaming (`deepseek-v4.1-flash`, `glm-5.4-uncensored`, `glm-5.3-uncensored`, `roleplay-chat`, `uncensored-chat`)
- `POST /v1/images/generations` — standard OpenAI image generation (`model`, `prompt`, `n: 1`, `size`, `quality`, `response_format: "url" | "b64_json"`)
- `POST /v1/tasks` then `GET /v1/tasks/{id}` — async video & image generation (including 2K video, first/last frame image-to-video, and image editing where supported in `/v1/models`)
- `GET /v1/models`, `GET /v1/balance`
- **Agent-friendly `402` responses:** when credits run short, `402` JSON includes `topup_url`, `balance_credits`, `required_credits`, and `short_credits` so agents can report the exact shortfall and top-up link.

Full docs: [spicygate.cc/docs](https://spicygate.cc/docs) · agent integration guide: [spicygate.cc/agents](https://spicygate.cc/agents) · OpenAPI 3.1: [spicygate.cc/openapi.json](https://spicygate.cc/openapi.json) · summary: [spicygate.cc/llms.txt](https://spicygate.cc/llms.txt)

### Quickstart: OpenAI SDK & Roleplay Frontends (SillyTavern / JanitorAI / RisuAI)

```python
from openai import OpenAI

client = OpenAI(base_url="https://spicygate.cc/v1", api_key="sg-...")

# 1. Low-refusal chat / roleplay (streaming supported)
chat = client.chat.completions.create(
    model="deepseek-v4.1-flash",  # or "glm-5.3-uncensored", "glm-5.4-uncensored"
    messages=[{"role": "user", "content": "Write the opening scene of a dark cyberpunk thriller."}],
)

# 2. Text-to-image (standard OpenAI Images format)
img = client.images.generate(
    model="seedream-5.5-spicy",  # or "qwen-image-3-uncensored", "wai-illustrious-sdxl"
    prompt="Neon rain alley at midnight, cinematic lighting",
    size="1024x1024",
)
```

- **SillyTavern / JanitorAI / RisuAI / Open WebUI**: Select **Chat Completion → Custom (OpenAI-compatible)**, set Base URL to `https://spicygate.cc/v1` (or `https://spicygate.cc/v1/chat/completions` where full path is required), paste your `sg-...` key, and pick `deepseek-v4.1-flash`, `glm-5.3-uncensored`, or `roleplay-chat`.
- **Billing & Trial Summary**: Pay-as-you-go (`1,000 credits = $1`, credits never expire, no monthly subscription). Top up from `$10` via USDT (TRC20, no KYC, +2% bonus) or card (+5% processing fee). Verified new accounts get 1 free image + `$0.30` web/Telegram chat trial credit (up to `$0.05` usable via API/MCP before first top-up). Failed media tasks refund automatically.
  - **`$2.99` Minimum Top-Up ([spicygate.cc/console](https://spicygate.cc/console))**: Top up from **`$2.99`** (**USDC / Web3** on Base or Solana; USDT TRC20 +2% bonus or card from `$10`). Topping up `$2.99` unlocks full paid image and video generation (~299 `wai-illustrious-sdxl` anime images at `$0.01`/image, or 19 `minimax-h3-uncensored` 5s 2K video clips).

- **Live Roleplay Benchmark (Latency, Persona Fidelity & 100-Turn Cost)**: [`benchmarks/janitor-sillytavern-roleplay-api-benchmark.md`](benchmarks/janitor-sillytavern-roleplay-api-benchmark.md) · [48s Recorded SSE Video](https://youtu.be/PEFiOm0eSgA)
- **Live Video & Character Art Benchmark (`MiniMax H3` 2K `$0.15` vs 480p `$0.40` & `$0.01–$0.08` Image Matrix)**: [`benchmarks/multimodal-video-and-character-art-api-benchmark.md`](benchmarks/multimodal-video-and-character-art-api-benchmark.md) · [Voiced Video Benchmark](https://youtu.be/73QxoaQL6Is)

### Keyless Base USDC Payments via x402 (`HTTP 402`)

Autonomous agents with Base Mainnet USDC (`eip155:8453`, `0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913`) can pay per image or mint a reusable `sg-...` API key in a single HTTP round-trip—no browser signup, no email, and zero ETH gas required from the agent wallet (SpicyGate relays EIP-3009 `transferWithAuthorization` on-chain; compatible with both x402 v2 `PAYMENT-REQUIRED` / `PAYMENT-SIGNATURE` and v1 `X-PAYMENT`):

- **`POST https://spicygate.cc/x402/images/generations`** (`GET` returns the live `402` quote): OpenAI Images format for eligible tiers (`seedream-5.5-spicy` at `$0.07`, `qwen-image-3-uncensored` at `$0.08`). Parameters and safety rules are validated *before* on-chain settlement (`4xx` never settles); if an upstream generation fails after settlement, credits are preserved in a returned `voucher_api_key` (`sg-...`) usable on `/v1/*` and `/mcp`.
- **`POST https://spicygate.cc/x402/topup`** (`$2.99`–`$500`, default `$2.99`): Mints a fresh `sg-...` API key with `1,000 credits = $1` (or credits an existing account when `Authorization: Bearer sg-...` is included), unlocking all chat, image, 2K video, and `/mcp` tools.

```typescript
import { wrapFetchWithPayment, x402Client } from "@x402/fetch";
import { ExactEvmScheme } from "@x402/evm/exact/client";
import { privateKeyToAccount } from "viem/accounts";

const signer = privateKeyToAccount(process.env.AGENT_EVM_PRIVATE_KEY as `0x${string}`);
const client = new x402Client().register("eip155:8453", new ExactEvmScheme(signer));
const fetchWithPay = wrapFetchWithPayment(fetch, client);

// 1) Keyless pay-per-image ($0.07 Base USDC, 0 ETH gas needed)
const imgRes = await fetchWithPay("https://spicygate.cc/x402/images/generations", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({
    model: "seedream-5.5-spicy",
    prompt: "Neon rain alley at midnight, cinematic 35mm film lighting",
    size: "2048x2048",
  }),
});
console.log(await imgRes.json());

// 2) Mint a reusable sg-... API key ($2.99 Base USDC -> 2,990 credits for chat, video & /mcp)
const keyRes = await fetchWithPay("https://spicygate.cc/x402/topup", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ amount_usd: 2.99 }),
});
const { api_key, balance_credits } = await keyRes.json();
```

Full specification & cURL / Python / TypeScript examples: [spicygate.cc/x402](https://spicygate.cc/x402) · OpenAPI 3.1: [spicygate.cc/openapi.json](https://spicygate.cc/openapi.json)

## Multilingual Docs & Regional Access (EN · JA · KO · ES · RU)

- **English**: [spicygate.cc](https://spicygate.cc) · [API Docs](https://spicygate.cc/docs) · [Pricing](https://spicygate.cc/pricing) — Uncensored OpenAI-compatible `/v1` & remote `/mcp` gateway (Chat, Text-to-Image, Text-to-Video; `$10` min top-up, non-expiring credits).
- **日本語 (JA)**: [spicygate.cc/ja](https://spicygate.cc/ja) — 低拒否・無検閲の OpenAI 互換マルチモーダル API & MCP サーバー（SillyTavern / Claude Code / Cursor 対応・月額不要の従量課金・`$10` からチャージ可能）。
- **한국어 (KO)**: [spicygate.cc/ko](https://spicygate.cc/ko) — 검열 없는 롤플레잉 및 멀티모달 OpenAI 호환 API 게이트웨이 (채팅·이미지·비디오 단일 키 지원, 만료 없는 크레딧, `$10`부터 충전).
- **Español (ES)**: [spicygate.cc/es](https://spicygate.cc/es) — Pasarela API multimodal sin censura compatible con OpenAI y servidor MCP remoto (chat, imagen y video con una sola clave, pago por uso desde `$10`).
- **Русский (RU — Developer Docs in EN)**: [spicygate.cc/docs](https://spicygate.cc/docs) · Telegram [@spicygate_bot](https://t.me/spicygate_bot) — OpenAI-совместимый мультимодальный API (`/v1` и `/mcp`) без цензуры: чат (`deepseek-v4.1-flash`, `glm-5.4-uncensored`), генерация изображений и видео по одному ключу. Пополнение в **USDT (TRC20)** от `$10` (+2% бонус, кредиты не сгорают).

## Official ComfyUI Nodes, SDKs & Machine-Readable Feeds

- **ComfyUI Cloud Custom Nodes (`comfyui-spicygate`)**: [Comfy Registry (`@spicygate/comfyui-spicygate`)](https://registry.comfy.org/nodes/comfyui-spicygate) · [GitHub (`spicygate/ComfyUI-SpicyGate`)](https://github.com/spicygate/ComfyUI-SpicyGate) — 4 text-only cloud generation nodes (`SpicyGateTextToImage` returning native ComfyUI `IMAGE` tensors, `SpicyGateTextToVideo` saving MP4s to local output, `SpicyGatePromptEnhancer`, and `SpicyGateBalance`). Install via `comfy node install comfyui-spicygate`.
- **Zero-Dependency Python & TypeScript/JS SDK + CLI**: [GitHub (`spicygate/spicygate-sdk`)](https://github.com/spicygate/spicygate-sdk) — Typed clients (`SpicyGate`, `AsyncSpicyGate`, dual ESM/CJS `SpicyGate` client) and `spicygate` CLI built purely on Python `urllib` and Web `fetch`.
- **Single-File LLM & Agent Reference (`/llms-full.txt` & `.md` routes)**:
  - Complete plain-text reference: [`https://spicygate.cc/llms-full.txt`](https://spicygate.cc/llms-full.txt)
  - Live installable Agent Skill: [`https://spicygate.cc/skill.md`](https://spicygate.cc/skill.md) (`/.well-known/skills/default/SKILL.md`)
  - Pure Markdown docs, pricing & model specs: [`/docs.md`](https://spicygate.cc/docs.md) · [`/pricing.md`](https://spicygate.cc/pricing.md) · [`/models.md`](https://spicygate.cc/models.md) · `/models/<id>.md`
  - Migration & comparison guides: [fal.ai alternative](https://spicygate.cc/alternatives/fal-ai) ([`.md`](https://spicygate.cc/alternatives/fal-ai.md)) · [Novita AI alternative](https://spicygate.cc/alternatives/novita-ai) ([`.md`](https://spicygate.cc/alternatives/novita-ai.md)) · [Civitai alternative](https://spicygate.cc/alternatives/civitai) ([`.md`](https://spicygate.cc/alternatives/civitai.md)) · [OpenRouter alternatives](https://spicygate.cc/alternatives/openrouter)
- **20% Recurring Developer & Creator Referral Program**: [spicygate.cc/referral](https://spicygate.cc/referral) ([`.md`](https://spicygate.cc/referral.md)) — Earn 20% recurring commission on referred top-ups (from `$2.99` USDC / Web3, no 180-day cutoff), usable immediately as API credits or withdrawable in USDC / USDT from `$50`.

## Support

[spicygate.cc/contact](https://spicygate.cc/contact) · support@spicygate.cc · Telegram [@spicygate_chat](https://t.me/spicygate_chat)
