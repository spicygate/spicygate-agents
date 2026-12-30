# Pay-As-You-Go Multimodal Video & Image APIs Without Subscriptions: Per-Second & Per-Image Cost Breakdown (2026-12)

Developers building AI media workflows or connecting coding agents (Claude Code, Cursor, Codex, Open WebUI, n8n) often run into three friction points with separate model subscriptions:

1. **Monthly seat & tier lock-in** ($20–$90/month per vendor even when batch usage is bursty).
2. **Rigid prompt filters** that false-positive on stylized art, dark fantasy, romance, or mature creative fiction.
3. **Non-standard SDK wiring** across text-to-image, async video polling, and MCP agent tools.

This technical reference compares live per-second video rates, per-image costs, and drop-in OpenAI-compatible / MCP integration patterns on [SpicyGate](https://spicygate.cc) (`1,000 credits = $1`, prepaid via USDT/USDC with 0% gateway fee or card with +5% processor fee; `$10` minimum top-up; automatic refund on failed upstream tasks).

> **Live machine-readable feed:** `GET https://spicygate.cc/api/pricing.json` (no API key required). All rates below match the live endpoint as of `2026-12-30`.

---

## 1. Per-Second AI Video API Cost Comparison

Video generation is billed per second by output resolution. For iterative prompt engineering, drafting 5-second clips at `480p` or `768p` on **MiniMax H3** (`$0.055`–`$0.075` per clip) before rendering a `2K` master (`$0.15` for 5 seconds) cuts iteration spend by over 80% compared to rendering every test at 1080p.

| Model (`id`) | Resolutions | Duration | Audio | Per-Second Rate (USD) | 5 s Clip Cost | Max-Resolution 10 s Cost |
|---|---|---|---|---|---|---|
| [**MiniMax H3 Uncensored**](https://spicygate.cc/models/minimax-h3-uncensored) (`minimax-h3-uncensored`) | 480p, 768p, 1080p, **2K** | 5–15 s | Silent | `$0.011` (480p) · `$0.015` (768p) · `$0.025` (1080p) · **`$0.030` (2K)** | **`$0.055`** (480p) / **`$0.15`** (2K) | **`$0.30`** (2K) |
| [**Wan 3.0 Spicy**](https://spicygate.cc/models/wan3-t2v) (`wan3-t2v`) | 480p, 720p, 1080p | 2–30 s | Optional | `$0.08` (480p) · `$0.16` (720p) · `$0.32` (1080p) | `$0.40` (480p) / `$0.80` (720p) | `$3.20` (1080p) |
| [**HappyWan Uncensored**](https://spicygate.cc/models/happywan-t2v) (`happywan-t2v`) | 480p, 720p, 1080p | 2–**45 s** | Optional | `$0.115` (480p) · `$0.23` (720p) · `$0.46` (1080p) | `$0.575` (480p) | `$4.60` (1080p) |
| [**Vidu Q3 Uncensored**](https://spicygate.cc/models/vidu-q3-uncensored) (`vidu-q3-uncensored`) | 540p, 720p, 1080p | 3–16 s | Optional + BGM | `$0.154` (540p) · `$0.33` (720p) · `$0.352` (1080p) | `$0.77` (540p) | `$3.52` (1080p) |
| [**Seedance 2.6 Flash Spicy**](https://spicygate.cc/models/seedance-2.6-flash-t2v) (`seedance-2.6-flash-t2v`) | 720p, 1080p | 4–30 s | Optional | `$0.20` (720p) · `$0.40` (1080p) (min `$0.80`) | `$1.00` (720p) / `$2.00` (1080p) | `$4.00` (1080p) |
| [**Seedance 2.6 Spicy**](https://spicygate.cc/models/seedance-2.6-t2v) (`seedance-2.6-t2v`) | 720p, 1080p | 4–30 s | Optional | `$0.49` (720p) · `$1.20` (1080p) (min `$1.96`) | `$2.45` (720p) / `$6.00` (1080p) | `$12.00` (1080p) |

Interactive browser estimator: [AI Video Cost Calculator](https://spicygate.cc/tools/ai-video-cost-calculator) · web studio: [Uncensored AI Video Generator](https://spicygate.cc/uncensored-ai-video-generator).

---

## 2. Per-Image Generation Cost Comparison

All text-to-image models work through both the standard OpenAI `POST /v1/images/generations` endpoint and the async `POST /v1/tasks` endpoint (as well as the `generate_image` MCP tool):

| Model (`id`) | Style & Strengths | Resolutions & Aspect Ratios | Cost Per Image (USD) | Images Per $10 |
|---|---|---|---|---|
| `cyberrealistic-pony-v9` | Realistic SDXL portraits | 0.5K / 1K / 2K (7 ratios at 1K) | `$0.007` (0.5K) · `$0.011` (1K) · `$0.014` (2K) | ~909 (at 1K) |
| `realpony-xl` | Realistic photo look (SDXL) | 0.5K / 1K / 2K (7 ratios at 1K) | `$0.007` (0.5K) · `$0.011` (1K) · `$0.014` (2K) | ~909 (at 1K) |
| `wai-illustrious-sdxl` | Anime & illustration SDXL | 1K (5 ratios) | `$0.010` | 1,000 |
| `seedream-5.5-spicy` | High-definition general & creative | 1K / 2K (8 ratios up to 21:9) | `$0.040` (1K) · `$0.070` (2K) | 250 (1K) / 142 (2K) |
| `qwen-image-3-uncensored` | Long-prompt photoreal & anime | 1K / 2K (8 ratios) | `$0.080` | 125 |

Web studio & gallery: [Uncensored AI Image Generator](https://spicygate.cc/uncensored-ai-image-generator).

---

## 3. Drop-In Code Patterns

### A. Standard OpenAI SDK (`POST /v1/images/generations`)

Any tool expecting OpenAI's image endpoint (Open WebUI, SillyTavern image generation, LangChain, Python `openai` package) works by changing `base_url` to `https://spicygate.cc/v1`:

```python
import os
from openai import OpenAI

client = OpenAI(
    base_url="https://spicygate.cc/v1",
    api_key=os.environ["SPICYGATE_API_KEY"],
)

resp = client.images.generate(
    model="seedream-5.5-spicy",
    prompt="wide cinematic shot of an orbital glass greenhouse at dusk, warm rim light, 35mm grain",
    n=1,
    size="1024x1024",
    response_format="url",
    timeout=150,
)
print(resp.data[0].url)
```

### B. Async 2K Video Generation + Agent `402` Top-Up Handling (`POST /v1/tasks`)

When an autonomous agent's balance runs below the cost of a clip, SpicyGate's `402` response includes machine-readable `topup_url`, `balance_credits`, `required_credits`, and `short_credits` fields so the agent can report the exact shortfall instead of crashing with an opaque error:

```python
import os, time, requests

API = "https://spicygate.cc/v1"
HEADERS = {"Authorization": f"Bearer {os.environ['SPICYGATE_API_KEY']}"}

# MiniMax H3 requires duration_seconds, resolution, and aspect_ratio
r = requests.post(
    f"{API}/tasks",
    headers=HEADERS,
    json={
        "model": "minimax-h3-uncensored",
        "input": {
            "prompt": "smooth tracking shot along a rain-slick cyberpunk market street, neon reflections",
            "duration_seconds": 5,
            "resolution": "2k",
            "aspect_ratio": "16:9",
        },
    },
    timeout=30,
)

if r.status_code == 402:
    err = r.json().get("error", {})
    raise SystemExit(
        f"Insufficient credits (balance={err.get('balance_credits')}, "
        f"short={err.get('short_credits')}). Top up at: {err.get('topup_url')}"
    )
r.raise_for_status()
task_id = r.json()["id"]

while True:
    poll = requests.get(f"{API}/tasks/{task_id}", headers=HEADERS, timeout=30).json()
    if poll["status"] in ("succeeded", "failed"):
        print(poll["status"], poll.get("output") or poll.get("error"))
        break
    time.sleep(4)
```

### C. Zero-Install Remote MCP Server (`https://spicygate.cc/mcp`)

For coding and research agents (Claude Code, Cursor, Codex, VS Code Copilot, Gemini CLI), register the stateless Streamable HTTP MCP server once:

```bash
claude mcp add --transport http spicygate https://spicygate.cc/mcp \
  --header "Authorization: Bearer $SPICYGATE_API_KEY" --scope user
```

Full client snippets and agent skill: [SpicyGate for AI Agents](https://spicygate.cc/agents) · [Full Pricing Table](https://spicygate.cc/pricing).

---

## Content & Safety Policy Summary

- **18+ accounts:** SpicyGate is designed for low-refusal creative, roleplay, and developer workloads (individual prompts may still be declined by model or gateway checks).
- **Strict boundaries:** Any content involving minors or identifiable real people without written consent is strictly prohibited; face-swap tools are not provided. Full rules: [Acceptable Use Policy](https://spicygate.cc/aup).
