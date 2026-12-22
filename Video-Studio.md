# Video Studio (`⇧⌘V`)

**Zigvee Video Studio** (`Tools → Media → Video Studio…` or the **Video** toolbar icon, `⇧⌘V`) is a **100% native Swift & SwiftUI** multi-model video creation studio built directly into `Zigvee.app` — seamlessly integrated with **Picture Studio (`⇧⌘I`)** and **Music Studio (`⇧⌘M`)**.

---

## Supported Video Models

Use the **Video Model** picker at the top of Video Studio to choose between offline Apple Silicon Metal rendering and Cloud / Remote video APIs:

### Local Apple Silicon Metal (100% Offline Swift)

| Model | Length | Best For |
| :--- | :---: | :--- |
| **Zigvee Metal Storyboard** | `3s – 60s` | Multi-scene H.264 `.mp4` videos (`720p` / `1080p`, `24` / `30` / `60 fps`) rendered with CoreImage Metal camera motion, smooth crossfades, optional title overlay, Picture Studio keyframes, and Music Studio soundtrack muxing |
| **Image-to-Video Animator** | `2s – 60s` | Animate any image from **Picture Studio** or Finder with smooth Ken Burns zoom, pan, or drift camera motion + optional Music Studio soundtrack |

### Cloud & Remote Models

| Model / Backend | Configuration | Length | Best For |
| :--- | :--- | :---: | :--- |
| **Google Veo 3.1 Preview** (`veo-3.1-generate-preview`) | Gemini API key in Settings (`⌘,`) | `4s – 8s` | Flagship cloud video + audio generation (text or starting image) |
| **Google Veo 3.0** (`veo-3.0-generate-001`) | Gemini API key in Settings (`⌘,`) | `4s – 8s` | Cinematic cloud text/image-to-video |
| **Google Veo 2.0** (`veo-2.0-generate-001`) | Gemini API key in Settings (`⌘,`) | `5s – 8s` | Text/image-to-video via Gemini API |
| **OpenAI Sora 2 / Sora 2 Pro** (`sora-2`, `sora-2-pro`) | OpenAI API key in Settings (`⌘,`) | `4s – 12s` | High-resolution cloud video generation |
| **External MCP Video Server** | MCP Server in Settings (`⌘,`) | `4s – 60s` | Offload rendering to a remote MCP host (`/v1/video/generations`) |

---

## Controls & Features

- **Video Length:** Precision slider, numeric stepper, and quick preset chips tailored to the selected model.
- **Picture Studio Frames & Music Studio Soundtracks:** Pull images directly from **Picture Studio** (`~/Documents/Zigvee/media/`) as keyframes or starting frames, and attach any generated song directly from **Music Studio** (`~/Documents/Zigvee/music/`) to automatically mux into the final `.mp4`.
- **Format & Camera Motion:** Choose **Aspect Ratio** (`16:9 Landscape`, `9:16 Vertical`, `1:1 Square`), **Resolution** (`720p`, `1080p`), **Frame Rate** (`24` / `30` / `60 fps`), **Camera Motion** (`Cinematic Zoom In`, `Slow Zoom Out`, `Pan Left → Right`, `Pan Right → Left`, `Smooth Drift & Tilt`), and optional title overlay.
- **Built-in Playback & Library (`~/Documents/Zigvee/videos/`):** Native `AVKit` video player deck, searchable library, favorites, double-click to open in QuickTime Player, rename, Save Copy, Reveal in Finder, and Delete.
