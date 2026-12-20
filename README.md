<p align="center">
  <img src="media/logo.svg" width="88" alt="UnifiedForge logo">
</p>

<h1 align="center">UnifiedForge</h1>

<p align="center"><b>An AI film studio that runs on your Mac.</b><br>
Talking characters that keep their face, outfits that don't drift, 4 MP photos and 4K upscale —<br>
generated locally on Apple Silicon. No cloud, no credits, no upload.</p>

<p align="center">
  <a href="https://unifiedforge.dev"><b>🌐 unifiedforge.dev</b></a> ·
  <a href="https://unifiedforge.dev/#join"><b>Join the beta</b></a> ·
  <a href="../../issues/new/choose">Report a bug</a>
</p>

<p align="center">
  <img src="media/demo.gif" width="648" alt="Three AI-generated clips of the same character made with UnifiedForge">
  <br><sub>Every frame on this page is AI-generated on a Mac. The character, Sofia, is made from 3 reference photos.</sub>
</p>

---

## What it does

| | |
|---|---|
| 🗣️ **Talking characters** | 2–3 photos and a voice → video where your character speaks your lines, with sound and lip-sync. |
| 👗 **Fitting room** | Drop in photos of clothes and accessories; the outfit stays the same from photo to video. |
| 📸 **4 MP photos** | Carousel-ready portraits of your character, with natural skin instead of plastic. |
| 🎬 **Director & editor** | Storyboard a film shot by shot with the same character in every shot, then cut, subtitle and export for Reels, TikTok or YouTube. |
| ⬆️ **Finish & upscale** | Draft fast, finish the takes you like, upscale to 2K or 4K. |
| 🤖 **Works with AI agents** | A built-in MCP connector lets Claude and other agents plan, generate and check videos for you. |

<p align="center">
  <img src="media/photo_1.jpg" height="200"> <img src="media/photo_2.jpg" height="200"> <img src="media/photo_3.jpg" height="200"> <img src="media/photo_4.jpg" height="200"> <img src="media/fitting_photo.jpg" height="200">
</p>

## Why it's fast

UnifiedForge runs MiniMax H3 on its own engine written directly for **Metal**, the GPU language of Apple Silicon — not through a general-purpose Python layer. LoRAs are merged at load time, so they don't slow down every step.

| Same video, same settings | Popular MLX-based H3 app | UnifiedForge |
|---|---|---|
| One generation step | 43–51 s | **27–29 s** (~1.5× faster) |
| 5 s clip, fast preset | 3.2 min | **~1.6 min** (~2× faster) |
| Memory used | 47–52 GB | **~22 GB** |
| 6-shot film with one character | text only — 6 different people | **from 3 photos — the same person in every shot** |

<sub>Measured by us on a MacBook Pro M5 Max 128 GB, Nov–Dec 2026, 576×1024, 5 s clips. The other app ran H3 in BF16 without its optional Q8 add-on. On M1–M4 we have only measured our own app.</sub>

## Which Mac

| Memory | What you get |
|---|---|
| **16 GB** (MacBook Air, Mac mini) | Talking characters and text-to-video up to 544×960, 4 s per clip; 2 MP photos; fast ×2 upscale |
| **24–32 GB** | Everything above + finishing to 736×1312, 2K/4K upscale, face fix, character swap |
| **64 GB +** (MacBook Pro, Mac Studio) | Everything at full quality, fastest |

Apple Silicon M1–M5 · macOS 15 or newer · up to ~300 GB free disk with all models installed (less if you skip some).

## Status

**Closed beta.** We're letting people in by small waves and picking a mix of Macs for each wave — [leave your email and your Mac](https://unifiedforge.dev/#join).
There will be a free version and a Pro version.

## About this repository

The UnifiedForge app is **closed source**. This repository is the public home of the project:

- **[Issues](../../issues)** — bug reports and feature requests from beta testers;
- **Releases** — builds and changelogs (coming with the beta);
- **[NOTICE](NOTICE.md)** — credits and open-source licenses.

## Models and licenses

Powered by **MiniMax-H3** and other open models. UnifiedForge is the studio and engine around them; it does not ship model weights. Each model's license is shown in the app and accepted by the user when the model is downloaded. All people shown here are AI-generated.

## Contact

[hello@unifiedforge.dev](mailto:hello@unifiedforge.dev) · [unifiedforge.dev](https://unifiedforge.dev)
