# Jupiter Incident AI — 2011 Jupiter Incident Meme Studio

**Live Web App:** [https://jupiterincidentai.com](https://jupiterincidentai.com)

An all-in-one browser studio for the fictional **2011 Jupiter Incident** found-footage meme. Combine local, on-device photo and crew-list editors with server-rendered AI video templates under a single one-time credit system—no monthly subscription and no site watermarks.

![Jupiter Incident AI Homepage Workbench](assets/homepage-workbench.png)

## Four Dedicated Makers

| Maker | What It Creates | Processing & Privacy | Cost |
|---|---|---|---|
| [**Crew List & Survivor Film**](https://jupiterincidentai.com/crew-list) | 1–8 friend crew/casualty list (`1920 px` PNG) + local `1280×720` 30 fps survivor reveal video (`15.0s` for 1–2 people, `+2.6s` per extra member up to `30.6s` for 8) with original fictional news audio | 100% local in-browser canvas & WebCodecs/MediaRecorder encoding (photos never leave your device) | **PNG Free (no watermark)** · Survivor film `4 credits` (~90s free slow queue or instant Fast Lane) |
| [**Golden-Key Chase Video**](https://jupiterincidentai.com/golden-key-chase) | 8-second `16:9` H.264 MP4 (`24 fps`, 480p adaptive `~864×496`) casting one consenting adult fleeing floating golden keys in a dark spacecraft corridor with original `"Help!"` to radio-cutoff audio | Private server-side AI video render (~2–5 min) stored privately in Cloudflare R2 for your signed-in account | **`10 paid credits`** |
| [**Cabin Selfie Video**](https://jupiterincidentai.com/video-generator) | 8.84-second landscape H.264 MP4 (`24–25 fps`, 480p adaptive `~752×560` to `1080×720` source tier) — swap the astronaut filming, the one eating a snack, or both, keeping original AAC 44.1 kHz stereo audio | Private server-side AI video render (~2–5 min) stored privately in Cloudflare R2 for your signed-in account | **`10 paid credits`** (same price for 1 or 2 faces) |
| [**B&W Astronaut Dossier Photo**](https://jupiterincidentai.com/photo-generator) | Vintage monochrome pressure-suit dossier card (`1500×1950`) or `4:5` portrait (`1600×2000`) keeping your actual face pixels | 100% local browser photo compositor (no server upload, no generative face distortion) | `2 credits` (~75s free slow queue or instant Fast Lane) |

![Golden-Key Chase Video Maker](assets/golden-key-chase.png)

## Pricing & Guarantees

- **No monthly subscription:** One-time USD credit packs ([view full rate table](https://jupiterincidentai.com/pricing)):
  - **10 credits — `$4.90`**: 1 AI video, 5 dossier photos, or 2 survivor films
  - **30 credits — `$12.90`**: 3 AI videos, 15 dossier photos, or 7 survivor films
  - **50 credits — `$19.90`**: 5 AI videos, 25 dossier photos, or 12 survivor films
  - Paid credits never expire.
- **Free tier included:** Unlimited watermark-free crew list PNGs (`0 credits`), plus `6` guest starter credits or `10` daily free credits when signed in (resetting at `00:00 UTC`) for local astronaut dossier photos (`2 credits`, ~75s slow queue) and local crew survivor films (`4 credits`, ~90s slow queue).
- **Automatic failure refunds:** Any confirmed server-side AI render failure automatically returns the reserved `10 paid credits` to your account balance ([Refund Policy](https://jupiterincidentai.com/refund-policy)).
- **Privacy & deletion:** Local browser tools never upload your photos. Server-rendered AI videos are stored privately for your signed-in account, are never sold or used to train our own AI models, and can be deleted anytime upon request ([Privacy Policy](https://jupiterincidentai.com/privacy-policy)).
- **No site watermarks:** Every exported PNG, JPEG, WebM, and MP4 downloads clean.

## Guides, Lore & Comparisons

- [Side-by-Side Generator Comparison](https://jupiterincidentai.com/compare) — Feature and pricing breakdown vs. MakeMeme, Jump on the Trend, Videosi, and other Jupiter Incident tools
- [Step-by-Step Studio Guide](https://jupiterincidentai.com/guide) — Photo prep rules, iPhone HEIC tips, aspect ratios, and TikTok in-app browser download fixes
- [The 2011 Jupiter Incident Explained](https://jupiterincidentai.com/jupiter-incident-2011) — Fiction disclaimer, Odyssey 9 lore, streamer cast, and real NASA Juno probe comparison
- [What Are the Keys (Kies / Keis)?](https://jupiterincidentai.com/jupiter-incident-keys) — Origin of `"The keys are chasing me"` and Keys O Algo lore
- [Full Original Video (3:12)](https://jupiterincidentai.com/original-video) — Timestamps and source attribution for AI Shenanigans' original short film
- [Copyable AI Portrait Prompts](https://jupiterincidentai.com/ai-prompt) — Ready-to-use prompts for archival monochrome astronaut portraits and dossiers
- [LLMs.txt](https://jupiterincidentai.com/llms.txt) — Machine-readable product & pricing reference

## Fiction Notice

The **2011 Jupiter Incident** is a fictional internet horror meme that went viral on TikTok in November 2026. No crewed space mission traveled to Jupiter in 2011 (NASA launched the uncrewed *Juno* probe in August 2011). All portraits must feature consenting adults only.

---

> Public showcase & documentation repository for [Jupiter Incident AI](https://jupiterincidentai.com). Private application code and proprietary video pipelines are maintained separately.
