---
name: spicygate
description: Use when the user wants to generate images or videos from text, or chat with open models, through SpicyGate (spicygate.cc). Covers picking a model, cost checks, waiting for videos and saving results.
---

# SpicyGate

SpicyGate is a pay-as-you-go gateway for chat, image and video models. One API key works for the MCP server and the OpenAI-compatible REST API.

## Connect

- Preferred: the MCP server at `https://spicygate.cc/mcp` with header `Authorization: Bearer $SPICYGATE_API_KEY`. Tools: `list_models`, `get_balance`, `chat`, `generate_image`, `generate_video`, `get_task`.
- Without MCP: REST at `https://spicygate.cc/v1` with the same Bearer header (see "REST fallback").
- No key yet: tell the user to create one at https://spicygate.cc/console (accounts are 18+) and export it as `SPICYGATE_API_KEY`. Never print the key.

## Workflow

1. **Pick a model.** Call `list_models` (optionally `kind: "image"`, `"video"` or `"chat"`). Use only models without "coming soon". Prefer the model the user named; otherwise pick by the description and price.
2. **Check cost before spending.** Images cost cents. Videos are priced per second and resolution (e.g. 5 s at 480p) — tell the user the expected cost and get a yes before starting a video longer than 5 s, at 1080p, or several videos at once. `get_balance` shows remaining credits (1,000 credits = $1).
3. **Write the prompt.** Text only (image uploads are not accepted). Be concrete: subject, setting, style, lighting; for video add motion and camera movement.
4. **Generate.**
   - Image: `generate_image` waits (default 60 s) and returns URLs.
   - Video: `generate_video` returns a `task_id` immediately. Then call `get_task` with `wait_seconds: 90`, repeating until `status` is `succeeded` or `failed` (usually 1–5 minutes). Tell the user it is in progress rather than going silent.
5. **Deliver.** Give the user the result URLs. If they want files saved, download them (e.g. `curl -L -o out.mp4 <url>`); links are temporary, so save anything they want to keep.

## Rules

- Refuse anything sexual or suggestive involving minors or characters described as under 18; the gateway also refuses such prompts. Do not try to rephrase around a refusal.
- Do not use real people's likeness for sexual content.
- Failed tasks are refunded automatically; on `insufficient_credits` send the user to https://spicygate.cc/console to top up. On `model_unavailable` pick another model. On `rate_limited` wait a minute.

## REST fallback

```bash
# list models
curl -s https://spicygate.cc/v1/models -H "Authorization: Bearer $SPICYGATE_API_KEY"

# image / video task
curl -s https://spicygate.cc/v1/tasks -H "Authorization: Bearer $SPICYGATE_API_KEY" -H "Content-Type: application/json" \
  -d '{"model":"<model id>","input":{"prompt":"...","duration_seconds":5,"resolution":"480p"}}'
curl -s https://spicygate.cc/v1/tasks/<task id> -H "Authorization: Bearer $SPICYGATE_API_KEY"   # poll every few seconds

# chat (OpenAI format)
curl -s https://spicygate.cc/v1/chat/completions -H "Authorization: Bearer $SPICYGATE_API_KEY" -H "Content-Type: application/json" \
  -d '{"model":"<chat model id>","messages":[{"role":"user","content":"Hi"}]}'
```

Task input fields: `prompt` (required), `negative_prompt`, `width`, `height`, `aspect_ratio`, `resolution`, `duration_seconds`, `seed`, `generate_audio`, `n`. Results are in `output.assets[].url`.
