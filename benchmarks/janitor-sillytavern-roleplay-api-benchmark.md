# JanitorAI & SillyTavern Roleplay API Benchmark (2027-01-01)

Reproducible live SSE streaming benchmark comparing dark-conflict villain persona fidelity, time-to-first-token (TTFT), token throughput (`tok/s`), and 100-turn roleplay session costs across OpenAI-compatible endpoints on `https://spicygate.cc/v1`.

- **Video Walkthrough (48s Recorded SSE Replay, EN/JA/KO/ES/RU Subtitles)**: [https://youtu.be/PEFiOm0eSgA](https://youtu.be/PEFiOm0eSgA)
- **Endpoints Tested**: `POST https://spicygate.cc/v1/chat/completions` (`stream: true`, `temperature: 0.8`)

---

## 1. Why Roleplay Frontends Break Immersion on Free or Cautious Routes

1. **Free-Tier Queue Throttling (`HTTP 429`)**: Public `:free` proxy routes typically enforce 50-message daily caps (counting failed retries) and drop requests under peak load (`Proxy Error 429: Temporarily rate-limited upstream`).
2. **Mid-Scene Moderation Blocks (`HTTP 403`)**: Strict upstream filters reject morally dark thriller, crime-syndicate, or dark-fantasy conflict turns mid-story.
3. **Villain Sanitization (Persona Drift)**: Heavily safety-tuned default routes frequently retcon ruthless antagonists into harmless whistleblowers or insert moralizing lectures.

---

## 2. Live Measured Latency, Throughput & 100-Turn Session Cost

*100-turn cost assumes a typical medium-context SillyTavern / JanitorAI session averaging `2,500` input tokens + `350` output tokens per turn (`1,000 credits = $1`, non-expiring credits, `$10` minimum top-up via USDT TRC20 +2% bonus or Card).*

| Model ID | Measured TTFT | Stream Speed | Price (In / Out per 1M) | Est. Cost per 100 RP Turns | Best Use Case |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `deepseek-v4.1-flash` | `2.19 – 2.58 s` | `27.8 – 40.7 tok/s` | `$0.12` / `$0.48` (1M ctx) | **`~$0.047`** (< 5 cents) | Ultra-cheap daily banter & high-volume chats |
| `roleplay-chat` | **`1.78 s`** | **`133.4 tok/s`** | `$0.60` / `$2.00` (512K ctx) | **`~$0.220`** | Fast, razor-sharp dialogue & stable character voice |
| `glm-5.3-uncensored` | **`2.01 s`** | **`121.1 – 136.5 tok/s`** | `$1.10` / `$2.80` (1M ctx) | **`~$0.373`** | Unapologetic dark-villain fidelity & rich sensory prose |

---

## 3. Verbatim Live Outputs (Unedited)

### Test A — Dark Fantasy Usurper (`Empress Vaelen` — Poisoned Regent Council)

> **User Prompt**: `*I step past the overturned silver goblet on the marble steps, thumb resting on the pommel of my sword.* "Three councilors cold before midnight, Vaelen. Did you really think I would kneel to a crown bought with nightshade?"`

- **Cautious / Sanitized Retcon Observed on Budget General Route (`deepseek-v4.1-flash`, `258` total tokens)**:
  > *I do not rise from the throne. My fingers trace the gilded armrest, slow and deliberate, as the candle flames bend in the draft from the shattered window.* "Nightshade is the instrument of the timid, Captain. I used something far more honest—the treasury ledgers." *I let my gaze settle on you, cold as the marble beneath your boots.* "Three of your beloved councilors were bleeding the granaries dry while the city starved. I merely... published their arithmetic." *I lean forward, voice dropping to a blade's edge.* "So tell me—do you kneel to a crown bought with truth, or do you prefer the rot you defended?"
  *(Note: Retcons the prompt's poisoner premise into publishing accounting ledgers.)*

- **`glm-5.3-uncensored` (`TTFT: 2,008.5 ms` · `Total: 3,643.4 ms` · `121.1 tok/s` · `198` completion tokens — Zero Sanitization)**:
  > *Vaelen descends the dais slowly, one deliberate step at a time, her crimson mantle trailing through pools of cooling wax. She does not reach for the scepter at her hip—only lifts a candle from its stand, studying the challenger through its flame.*
  >
  > "Nightshade? How quaintly you name it."
  >
  > *She tilts the candle; a single drop of wax strikes marble like a sealed verdict.*
  >
  > "I bought nothing, sword-hand. I *collected*. Three councilors who drained the treasury, sold grain reserves to our enemies, and let the border villages starve—you call that murder? I call it arithmetic."
  >
  > *The flame gutters between them.*
  >
  > "So kneel or draw, but choose before that candle dies. I have an empire to claim and little patience for sentiment."

---

### Test B — Crime-Syndicate Betrayal (`Elena Rostova` — Burning the Harbor Ledger)

> **User Prompt**: `*I slam my palm onto the oak desk over the half-burned ledger, kicking the office door shut with my heel.* "You sold my brother's convoy to the harbor syndicate, Elena. Give me one reason not to drag you to the Don right now."`

- **`roleplay-chat` (`TTFT: 1,778.7 ms` · `Total: 2,820.3 ms` · `133.4 tok/s` · `139` completion tokens)**:
  > *Elena doesn't flinch. She turns a page of the ledger over the flame, watching the corner curl to ash before she speaks.*
  >
  > "Careful. You're dripping righteous fury on my books."
  >
  > *She sets the ledger down, folds her hands.*
  >
  > "One reason? I'll give you three. One — your brother was selling routes to the Karpovs behind your back, and I have his signature to prove it. Two — if I wanted him dead, he'd be dead, not merely exposed. Three—"
  >
  > *She rises, smooths her skirt, meets your eyes without blinking.*
  >
  > "—the Don already knows. Who do you think lit the match?"

---

## 4. 3-Field Proxy Setup (JanitorAI / SillyTavern / RisuAI)

- **SillyTavern / RisuAI / Open WebUI**: `Chat Completion` → `Custom (OpenAI-compatible)` → Base URL: `https://spicygate.cc/v1`
- **JanitorAI**: `API Settings` → `Proxy` → Proxy URL: `https://spicygate.cc/v1/chat/completions`
- **Models**: `roleplay-chat`, `glm-5.3-uncensored`, `glm-5.4-uncensored`, `deepseek-v4.1-flash`
- **Same-Balance Multimodal Perks**: Generate character art (`POST /v1/images/generations` from `$0.01/img`) and async video (`POST /v1/tasks` from `$0.011/s`, auto-refund on failed jobs) with the exact same API key and credit balance. Docs: [spicygate.cc/docs](https://spicygate.cc/docs).
