---
name: spicygate
description: Use when the user wants to generate 2K/HD videos or images, or chat with low-refusal open models, through SpicyGate (spicygate.cc) via MCP or OpenAI-compatible REST. Covers model selection, per-second cost checks, strict video parameters, polling, and 402 top-up handling.
---

# SpicyGate

SpicyGate is a pay-as-you-go gateway for video, image and chat models (`1,000 credits = $1`). One API key works across the stateless remote MCP server (`https://spicygate.cc/mcp`) and the OpenAI-compatible REST API (`https://spicygate.cc/v1`).

## Connect

- **Preferred (MCP):** `https://spicygate.cc/mcp` with header `Authorization: Bearer $SPICYGATE_API_KEY`. Tools: `list_models` (no key needed), `get_balance`, `chat`, `generate_image`, `generate_video`, `get_task`.
- **Without MCP (REST):** `https://spicygate.cc/v1` with the same Bearer header (`/v1/chat/completions`, `/v1/images/generations`, `/v1/tasks`, `/v1/models`, `/v1/balance`).
- **No key yet:** ask the user to create one at https://spicygate.cc/console (18+ accounts) and export `SPICYGATE_API_KEY`. Never print the key.
- **Keyless x402 (Base USDC, `eip155:8453`):** if the agent has an EVM wallet funded with Base USDC (`0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913`), pay per image directly via `POST https://spicygate.cc/x402/images/generations` (`seedream-5.5-spicy` `$0.07`, `qwen-image-3-uncensored` `$0.08`; gasless EIP-3009, no signup) or mint a reusable `sg-...` API key via `POST https://spicygate.cc/x402/topup` (`{"amount_usd": 2.99}`, `$2.99`–`$500`; pass `Authorization: Bearer sg-...` to top up an existing key). Guide: https://spicygate.cc/x402.

## Workflow

1. **Pick a model from live metadata.** Call `list_models` (`kind: "video"`, `"image"` or `"chat"`). Always check accepted resolutions, aspect ratios, and required fields in the returned text:
   - Budget & 2K video: `minimax-h3-uncensored` (`$0.011/s` at 480p up to `$0.03/s` at 2K, 5–15 s; requires `duration_seconds`, `resolution`, and `aspect_ratio`).
   - Audio-capable HD video: `seedance-2.6-flash-t2v` (`$0.20/s` 720p, `$0.40/s` 1080p), `seedance-2.6-t2v` (`$0.49/s` 720p, `$1.20/s` 1080p), `wan3-t2v` (`$0.08–$0.32/s`), or `happywan-t2v` (up to 45 s).
   - Text-to-image: `seedream-5.5-spicy` (`$0.04` 1K / `$0.07` 2K), `qwen-image-3-uncensored` (`$0.08`), `cyberrealistic-pony-v9` / `realpony-xl` (`$0.007–$0.014`), `wai-illustrious-sdxl` (`$0.01`).
   - Chat: `deepseek-v4.1-flash` (`$0.12 / $0.48` per 1M, 1M context) or `glm-5.4-uncensored` (`$1.12 / $3.52` per 1M, reasoning + tool calling).
2. **Confirm cost before expensive runs.** Images cost `$0.007–$0.08`. Videos are billed per second by resolution — tell the user the expected cost and get confirmation before starting a clip over `$0.50` or multiple videos. Use `get_balance` to check remaining credits.
3. **Write concrete prompts.** Specify subject, setting, framing, and lighting; for video add subject motion and camera movement. MCP `generate_image` / `generate_video` take text prompts (`REST /v1/tasks` also accepts image inputs on models whose `/v1/models` schema lists `image` / `images`).
4. **Generate & poll.**
   - Image: `generate_image` waits (default 60 s) and returns URLs, or call `POST /v1/images/generations` (allow up to 150 s).
   - Video: `generate_video` returns a `task_id` immediately. Poll `get_task` with `wait_seconds: 90` until `status` is `succeeded` or `failed` (typically 1–5 minutes).
5. **Deliver.** Return the result URLs and download locally (`curl -L -o out.mp4 <url>`) when the user wants files saved in their workspace.

## Rules & Error Handling

- Strictly refuse anything involving minors (or characters depicted as under 18) and identifiable real people without written consent; do not attempt to rephrase around a safety refusal.
- Failed upstream tasks are refunded automatically.
- On HTTP `402` (`insufficient_credits` or `trial_api_limit`), read `topup_url`, `balance_credits`, `required_credits`, and `short_credits` from the error payload and share `topup_url` with the user.
- On x402 routes (`/x402/images/generations` and `/x402/topup`), unpaid requests return an x402 v2 `PAYMENT-REQUIRED` header (and v1-compatible JSON body); parameters are checked before settlement, and any upstream generation failure after settlement returns a credited `voucher_api_key` (`sg-...`) so zero funds are lost.

## REST fallback

```bash
# 1) OpenAI-compatible image generation (waits and returns URL)
curl -s https://spicygate.cc/v1/images/generations \
  -H "Authorization: Bearer $SPICYGATE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model":"seedream-5.5-spicy","prompt":"cinematic neon alley in rain, 35mm film","n":1,"size":"1024x1024","response_format":"url"}'

# 2) Async 2K video task (MiniMax H3 requires duration_seconds, resolution, aspect_ratio)
curl -s https://spicygate.cc/v1/tasks \
  -H "Authorization: Bearer $SPICYGATE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model":"minimax-h3-uncensored","input":{"prompt":"slow dolly shot through a sunlit atrium, dust motes drifting","duration_seconds":5,"resolution":"2k","aspect_ratio":"16:9"}}'

# Poll task status
curl -s https://spicygate.cc/v1/tasks/<task_id> -H "Authorization: Bearer $SPICYGATE_API_KEY"

# 3) OpenAI-compatible chat
curl -s https://spicygate.cc/v1/chat/completions \
  -H "Authorization: Bearer $SPICYGATE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model":"deepseek-v4.1-flash","messages":[{"role":"user","content":"Hello"}]}'
```
