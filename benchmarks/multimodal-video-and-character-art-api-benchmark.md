# Uncensored Text-to-Video & Character Art API Benchmark (2027-01-02)

Reproducible live API benchmark comparing pixel density, wall-clock generation latency, audio inclusion, and pay-as-you-go unit economics across SpicyGate's async text-to-video (`POST /v1/tasks`) and character-art text-to-image (`POST /v1/images/generations` & `POST /v1/tasks`) endpoints (`1,000 credits = $1.00`, non-expiring).

- **Episode 2 Video (Text-to-Video 2K `$0.15` vs 480p `$0.40` — EN/JA/KO/ES/RU Subtitles)**: [https://youtu.be/73QxoaQL6Is](https://youtu.be/73QxoaQL6Is)
- **Episode 3 Video (Character Art `$0.01–$0.08` Matrix — EN/JA/KO/ES/RU Subtitles, releasing 2027-01-03 20:00 UTC+8)**: [https://youtu.be/RKoFCZH8nQo](https://youtu.be/RKoFCZH8nQo)
- **Episode 1 Video & Report (Roleplay Chat Streaming TTFT & 100-Turn Cost)**: [`benchmarks/janitor-sillytavern-roleplay-api-benchmark.md`](janitor-sillytavern-roleplay-api-benchmark.md) · [https://youtu.be/PEFiOm0eSgA](https://youtu.be/PEFiOm0eSgA)

---

## 1. Async Text-to-Video Benchmark (`MiniMax H3` 2K & 768p vs `Wan 3.0 Spicy` 480p)

### Identical Test Prompt (`5s`, `16:9`, Pure Text-to-Video)
```text
Cinematic 16:9 tracking shot of a silver-haired cyberpunk bounty hunter in a dark trench coat walking purposefully toward the camera down a rain-slicked neon alley at night, glowing holographic signs reflecting in rippling puddles, steam rising from street vents, smooth natural motion, dramatic lighting
```

### Measured Results (`2027-01-02`, Live `POST https://spicygate.cc/v1/tasks`)

| Model ID | Tier | Native Output | Megapixels (vs 480p) | Audio Track | Measured Latency | Exact Cost / 5s Clip | Clips per `$2.99` Top-Up |
| :--- | :--- | :--- | :--- | :--- | ---: | ---: | ---: |
| `minimax-h3-uncensored` | `768p` | `1344 × 768` (`24 fps`) | `1.03 MP` (`2.5×`) | Included (`AAC`) | **`27.02 s`** | **`$0.075`** (`75 cr`) | **`39 clips`** |
| `minimax-h3-uncensored` | **`2k`** | **`2560 × 1440`** (`24 fps`) | **`3.69 MP` (`9.0×`)** | Included (`AAC`) | **`46.67 s`** | **`$0.150`** (`150 cr`) | **`19 clips`** |
| `wan3-t2v` | `480p` | `854 × 480` (`30 fps`) | `0.41 MP` (`1.0×`) | Optional (off) | `79.56 s` | `$0.400` (`400 cr`) | `7 clips` |

- **Key Takeaway**: `minimax-h3-uncensored` at `2k` delivers **9× the pixel count** of `854×480` in **41% less wait time** for **62.5% lower cost** (`$0.15` vs `$0.40`). Failed upstream tasks refund held credits automatically.

---

## 2. Roleplay Character Art Text-to-Image Matrix (`$0.01` to `$0.08` per Render)

### Identical Test Prompts (Pure Text-to-Image, Zero Cherry-Picking)
- **Prompt B1 (`1:1` Dark Gothic Fantasy Character Card)**:
  `"Masterpiece dark fantasy character portrait of an aristocratic silver-haired vampire empress seated on a carved obsidian throne in a candlelit cathedral, wearing an ornate crimson and black velvet gown with silver filigree armor pauldrons, holding a crystal goblet of dark red wine, piercing ruby eyes, dramatic chiaroscuro lighting, intricate lace and jewelry details, sharp focus"`
- **Prompt B2 (`16:9` Cyberpunk Noir Widescreen Scene)**:
  `"Cinematic medium shot of an adult cyberpunk femme fatale detective in a wet black leather trench coat standing in a rain-soaked neon alley at midnight, resting one gloved hand on a glowing katana hilt, vivid magenta and cyan rim lighting reflecting off raindrops and puddles, expressive intense gaze, shallow depth of field, high detail"`

### Measured Results (`2027-01-02`)

| Model ID | Aesthetic Profile | Prompt B1 (`1:1`) Output & Latency | Prompt B2 (`16:9`) Output & Latency | Exact Cost / Image | Images per `$2.99` Top-Up |
| :--- | :--- | :--- | :--- | ---: | ---: |
| `wai-illustrious-sdxl` | 2D Anime / SillyTavern Cards | `1024 × 1024` · **`9.43 s`** | `1920 × 1088` · `15.06 s` | **`$0.010`** (`10 cr`) | **`~299 images`** |
| `cyberrealistic-pony-v9` | Budget SDXL Photoreal Portrait | `1024 × 1024` · `14.43 s` | `1920 × 1088` · `10.06 s` *(specify closed attire for SFW platforms)* | **`$0.011`** (`11 cr`) | **`~271 images`** |
| `seedream-5.5-spicy` | Painterly Fantasy & Cinema | `1024 × 1024` · `14.77 s` | `1424 × 800` · `13.73 s` | **`$0.040`** (`40 cr` @ 1K) | **`~74 images`** |
| `qwen-image-3-uncensored` | Photoreal Long-Prompt Adherence | `1024 × 1024` · `12.05 s` | `1280 × 720` @ 1K *(use `2k` tier for same `$0.08` price)* | **`$0.080`** (`80 cr` @ 1K/2K) | **`~37 images`** |

---

## 3. Pay-As-You-Go vs `$20/mo` Subscription Economics

- **Free Email-Verified Trial**: Verify your email at [spicygate.cc/console](https://spicygate.cc/console) for **1 free `qwen-image-3-uncensored` image render + `$0.30` chat trial credit** (up to `$0.05` usable via API/MCP before first top-up).
- **Pay-As-You-Go from `$2.99` (`USDC / Web3`)**:
  - Top up from **`$2.99`** via **USDC / Web3** (Base or Solana; or from `$10` via USDT TRC20 with `+2%` bonus / Card).
  - **`$0/month` subscription**, credits never expire, and one unified balance works across Browser Web Studio, OpenAI-compatible REST (`https://spicygate.cc/v1`), and Remote HTTP MCP (`https://spicygate.cc/mcp`).
