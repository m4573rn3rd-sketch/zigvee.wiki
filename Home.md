# Welcome to the `zigvee` Wiki

**`zigvee`** is a native **Swift macOS GUI app (`Zigvee.app`)** and **cross-platform Swift CLI + MCP Server (`zigvee`)** powered directly in-process by `llama.cpp` (`Frameworks/llama.xcframework`) on Apple Silicon Metal — completely offline, with optional Cloud APIs, Antigravity (`agy`) CLI, AI image generation, and no external background server required.

## Animated Walkthrough

![Zigvee.app Animated Walkthrough — Dark & Light Modes, Media Mode, Media Manager, Settings & Memory](images/zigvee-walkthrough.gif)

---

## Highlights

- **Local Metal + Cloud APIs + Antigravity (`agy` CLI) + Built-in & External MCP Servers** — Runs `.gguf` models (`Qwen3.5-4B`, `Google Gemma 3n E2B/E4B`, `Microsoft Phi-4-mini`, `Llama 3`) in-process on Apple Silicon Metal (or Linux ARM64 CPU via SwiftPM), switches to **Google Gemini**, **OpenAI ChatGPT**, **Anthropic Claude**, or **Antigravity CLI (`agy`)**, or hosts/connects to a **100% Swift MCP Server** (`--serve-mcp` or Settings `⌘,`) for remote chat, MCP tools, and remote image generation.
- **Picture Studio (`⇧⌘I`), Video Studio (`⇧⌘V`) & Music Studio (`⇧⌘M`)**:
  - **Picture Studio (`⇧⌘I`)** — Toggle the **Picture** icon next to the top model picker to generate images inline in chat with live progress & ETA, or open **Tools → Media → Picture Studio… (`⇧⌘I`)** to generate, search, copy, attach, reuse prompts, and double-click images into a full-screen lightbox or macOS Preview. Supports **Nano Banana 3 / 2 / Pro**, **Local Metal Diffusion (`sd-cli`)**, and **Remote MCP Image Generation**.
  - **Video Studio (`⇧⌘V`)** — Open **Tools → Media → Video Studio… (`⇧⌘V`)** or click **Video** in the toolbar to render hardware-accelerated H.264 `.mp4` storyboards & image-to-video clips locally on Apple Silicon Metal (combining **Picture Studio** frames & **Music Studio** soundtracks), or generate via **Google Veo 3.1 / 3.0 / 2.0**, **OpenAI Sora 2 / 2 Pro**, and **External MCP Video Servers**. See **[[Video Studio|Video-Studio]]**.
  - **Music Studio (`⇧⌘M`)** — Open **Tools → Media → Music Studio… (`⇧⌘M`)** or click **Music** in the toolbar to compose vocal & instrumental tracks with selectable models (**ACE-Step v1.5 Turbo / Base / SFT**, **Stable Audio Open Small**, **MusicGen Small**, **DiffRhythm DiT** locally on Apple Silicon Metal via `mlx-swift`, plus **Google Lyria 4 / 3.5 / 3 Pro / 3 Clip** via Gemini API and **External MCP Music Servers**), customizable song length (`1s`–`5:00`), genre presets, singer profiles, lyrics editor, fade-in/out, cover art embedding, native `.m4a`/`.wav` export, and built-in playback. See **[[Music Studio|Music-Studio]]**.
- **True Multi-Window (`⌘N`), Native Sub-Conversation Windows & Workspace Memory** — Open simultaneous independent Zigvee windows (chat with Cloud/`agy` while a Local Metal or MCP image generates uninterrupted in another; shared local `.gguf` windows safely reuse a single Metal engine); double-click any assistant response to launch a resizable, minimizable, maximizable **Sub-Conversation** window that continues running in the background if closed; switch models mid-chat without losing attachments or tool outputs; and automatically restore your last conversation, open sub-chat, model, working directory, folder tab, panel layout, and draft across restarts.
- **Nested Color-Coded Folders, `#tag` Grouping & Custom Storage Locations** — Organize threads inside collapsible color-coded folders (rename & pick custom colors via double-click or right-click), add `#tags` with the **`+` Tag** button in the sidebar or status bar to group/filter conversations, and configure custom save paths in **File → Settings & Models (`⌘,`)** for LLM Models, Image Models, Generated Media, Markdown Memory, Chat History, and Working Folder.
- **Native 3-Pane macOS SwiftUI App (`Zigvee.app`)** — Collapsible left **Conversations & Folders Sidebar (`⌘\`)**, collapsible right **Adaptive Model / Media Controls & Token Usage Inspector (`⌥⌘\`)**, **100% Swift `.gguf` Trainer (`Tools → LLM → Train`, `⇧⌘T`)**, **File Attachments (`⌘U` + drag-and-drop)**, **Light / Dark / System appearance (`⇧⌘D`)**, built-in **Model Downloader (`⌘,`)**, and native **Voice Input & Spoken Responses (`⌘L`)**.
- **Persistent Markdown (`.md`) Memory & Confirmation-Gated Local Tools (`⌘Y`)** — Saves dated human-readable notes in `MEMORY.md` + custom topic `.md` files (`⌘M`), runs shell/file/media/memory tools safely with previews, truncated-call recovery, anti-cycling protection, and a full session & tool-execution audit log.
- **80 Automated Unit & Regression Tests** — `74` macOS XCTests (`zigveeTests`) + `6` Linux SwiftPM tests (`ZigveeCoreTests`) covering the engine, multi-model formatter, truncated tool-call stripping, External API & multimodal image payloads, Antigravity (`agy`) CLI streaming, Built-in & External MCP server/client + image generation, **100% Swift Web Server + SQLite JSON REST API & Protected API Docs**, **Picture Studio**, **Video Studio** (Metal H.264 `.mp4` render, Veo/Sora/MCP catalog & library), **Music Studio** (Qwen3 & T5 tokenizers, prompt builder, model catalog, `silence_latent.pt`, audio post-processing, library & live Metal synthesis tests), Sub-Conversations, Workspace State persistence, Cross-Model Handoff, nested color-coded folders, `#tags`, custom storage locations, 100% Swift `.gguf` training + Metal round-trip, file attachments, token ledger, memory store, chat history, voice sanitizer, tools, and CLI.

---

## Screenshots & GIFs

### 3-Pane Workspace — Dark & Light Mode (`⇧⌘D`) (Animated GIF)
![Zigvee.app Dark and Light Mode 3-Pane Workspace](images/zigvee-themes.gif)

### Media Generation Mode & Media Manager Studio (`⇧⌘I`) (Animated GIF)
![Zigvee.app Media Generation Mode and Media Manager](images/zigvee-media-workflow.gif)

### Native macOS App (`Zigvee.app` — Dark Mode, 3-Pane Workspace)
![Zigvee.app Dark Mode 3-Pane Workspace](images/zigvee-chat.gif)

### Native macOS App (`Zigvee.app` — Light Mode)
![Zigvee.app Light Mode](images/zigvee-chat-light.gif)

### Media Generation Mode — Inline Artwork & Adaptive Media Controls
![Zigvee.app Media Generation Mode](images/zigvee-media-mode.gif)

### Media Manager Studio (`Tools → Media → Manager…` / `⇧⌘I`)
![Zigvee Media Manager Studio](images/zigvee-media-manager.gif)

### Settings — Appearance, Storage Locations, Voice & External APIs (`⌘,`)
![Zigvee Settings, Storage Locations, Voice & External APIs](images/zigvee-settings.gif)

### Persistent Markdown (`.md`) Memory Manager (`⌘M`)
![Zigvee Markdown Memory Manager](images/zigvee-memory.gif)

### Command Line Interface (`zigvee`)
![zigvee CLI](images/zigvee-chat.gif)

---

## Wiki Pages

- **[[GUI Controls, Menus, Models & History|GUI-Menus-Models-and-History]]** — Complete reference for **every control** in `Zigvee.app` (Top Toolbar, Left Sidebar Folders & `#tags`, Chat & Sub-Conversations, Right Adaptive Model/Media Inspector, Studio Windows, External APIs, Antigravity `agy` CLI, MCP Servers, Storage Locations, Voice, History, and Keyboard Shortcuts).
- **[[Video Studio|Video-Studio]]** — Multi-model 100% Swift Metal storyboard, Image-to-Video (with Picture Studio frames & Music Studio soundtracks), Google Veo, OpenAI Sora & MCP video generator (`⇧⌘V`).
- **[[Music Studio|Music-Studio]]** — Multi-model 100% Swift Metal & Cloud song generator (`⇧⌘M`), local model setup, song length controls, presets, lyrics, singer profiles, and `.m4a`/`.wav` export.
- **[[Markdown Memory System|Markdown-Memory-System]]** — How `MEMORY.md`, topic `.md` files, AI memory tools, and the `⌘M` Memory Manager work.
- **[[Tools and Safety|Tools-and-Safety]]** — Local tool schemas, approval prompts, tool call history, and sandboxing rules.
- **[[CLI Reference|CLI-Reference]]** — Flags, piping, single-shot mode, `--serve-mcp`, and interactive slash commands.
- **[[Building and Testing|Building-and-Testing]]** — Xcode schemes, CLI/GUI installation, Linux SwiftPM builds, `llama.xcframework`, `mlx-swift`, and running all 80 automated tests.

---

**Developer:** Brandon McClain (`m4573rn3rd@gmail.com`)
