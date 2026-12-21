# Music Studio (`⇧⌘M`)

**Zigvee Music Studio** (`Tools → Media → Music Studio…` or the **Music** icon in the top toolbar, `⇧⌘M`) is a **100% native Swift & SwiftUI** multi-model song and audio generator built directly into `Zigvee.app` — zero Python runtime required.

---

## Supported Music Models

Use the **Music Model** dropdown at the top of Music Studio to switch between local Apple Silicon Metal models (`mlx-swift`) and Cloud / Remote backends:

### Local Apple Silicon Metal Models (100% Offline Swift)

| Model | RAM / Quantization | Song Length | Best For | Folder (`~/Downloads/source/llm_modles/`) |
| :--- | :--- | :--- | :--- | :--- |
| **ACE-Step v1.5 Turbo** | ~2.5 GB (4-bit on ≤12 GB Macs) | `10s – 5:00` (300s) | Fast 8-step 48 kHz stereo vocal & instrumental songs | `acestep-v15/acestep-v15-turbo/` |
| **ACE-Step v1.5 Base** | ~2.5 GB (4-bit) | `10s – 5:00` (300s) | High-detail CFG vocal & instrumental full songs | `acestep-v15/acestep-v15-base/` |
| **ACE-Step v1.5 SFT** | ~2.5 GB (4-bit) | `10s – 5:00` (300s) | Studio fine-tuned CFG vocal & instrumental songs | `acestep-v15/acestep-v15-sft/` |
| **Stable Audio Open Small** | ~0.8 GB (4-bit) | `1s – 11s` | Ultra-fast 44.1 kHz stereo loops, beats, stems & SFX | `stable-audio-open-small/` |
| **MusicGen Small** | ~1.5 GB (4-bit) | `5s – 30s` | Clean 32 kHz instrumental melodies & backing tracks | `musicgen-small/` |
| **DiffRhythm (DiT)** | ~2.5 GB (4-bit) | `10s – 1:35` (95s) | Full-length 44.1 kHz stereo latent diffusion songs | `diffrhythm/` |

> **8 GB Mac Memory Management:** Before running any local Metal music model, Zigvee automatically unloads any active local `.gguf` chat LLM (`SharedLocalMetalPool.shared.shutdownAll()`) and runs each neural stage sequentially (text encoder → unload → diffusion/transformer → unload → audio VAE → unload) with MLX cache capping so even 8 GB Apple Silicon Macs stay responsive.

### Cloud & Remote Models (Zero Local RAM)

| Model / Backend | Configuration | Song Length | Best For |
| :--- | :--- | :--- | :--- |
| **Google Lyria 4** (`lyria-4`) | Gemini API key in Settings (`⌘,`) | `15s – 5:00` (300s) | Studio-grade cloud songs with vocals & structure |
| **Google Lyria 3.5** (`lyria-3.5`) | Gemini API key in Settings (`⌘,`) | `15s – 3:00` (180s) | Full-length cloud songs via Gemini API |
| **Google Lyria 3 Pro** (`lyria-3-pro-preview`) | Gemini API key in Settings (`⌘,`) | `15s – 3:00` (180s) | Pro cloud song generation |
| **Google Lyria 3 Clip** (`lyria-3-clip-preview`) | Gemini API key in Settings (`⌘,`) | `10s – 30s` | Fast 30-second cloud music clips |
| **External MCP Music Server** | MCP Server in Settings (`⌘,`) | `10s – 5:00` (300s) | Offloading synthesis to another machine over LAN |

---

## Controls & Features

- **Song Length (`Duration`):** Set the exact length you want using the precision slider, numeric `±` stepper, or one-click length preset chips (`10s`, `30s`, `1m`, `2m`, `3m`, `5m` — automatically tailored to the active model's min/max limits).
- **Quick Style Presets:** One-click starting points including **Zigvee Electro-Pop**, **Neon Synthwave**, **Epic Orchestra**, and **Chill Lo-Fi Beats**.
- **Vocals, Lyrics & Singer Profiles:** Toggle **Instrumental Only** or write structured lyrics (`[verse]`, `[pre-chorus]`, `[chorus]`, `[bridge]`), choose vocal voice (`Auto`, `Male`, `Female`, `Duet`, `Choir`), vocal language (10+ languages), and save reusable **Singer Profiles** (default: **Zigvee (Electro-Pop Male)**).
- **Musical & Model Parameters:** Tune **BPM** (`40–220`), **Key Scale**, **Time Signature** (`4/4`, `3/4`, `2/4`, `6/8`), **Steps**, **Guidance (CFG)**, **Sampler** (`Euler` / `Heun`), **Seed**, **Fade In / Fade Out**, **Cover Art**, and output format (**M4A AAC + embedded metadata & cover art** or lossless **WAV**).
- **Soundtrack Library & Playback Deck:** Every track is saved in `~/Documents/Zigvee/music/` with its model badge, metadata, search, favorites filter, live scrubbing/volume playback (`AVAudioPlayer`), parameter reuse, rename, copy export, and Reveal in Finder.
