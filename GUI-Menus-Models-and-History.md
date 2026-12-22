# GUI Controls, Menus, Models & History (`Zigvee.app`)

`Zigvee.app` is a native macOS SwiftUI desktop app with a collapsible 3-pane layout, full menu bar integration, true multi-window support, native Sub-Conversation windows, an in-app GGUF model downloader, Cloud APIs, Antigravity (`agy` CLI), Built-in & External MCP Servers, AI Image Generation & Media Manager, nested color-coded Folders & `#tags`, custom Storage Locations, voice input/spoken responses, and a complete built-in Help guide (`⌘?`).

![Zigvee.app Animated Walkthrough](images/zigvee-walkthrough.gif)

---

## Complete Controls Reference

### 1. Top Toolbar Controls (Left → Right)

| Control | Shortcut | What It Does |
| :--- | :---: | :--- |
| **Left Sidebar Toggle** (`sidebar.left`) | `⌘ \` | Shows or collapses the left Conversations, Folders & `#tags` sidebar. |
| **Model Picker** (CPU / Sparkles / Server icon) | — | **In Chat Mode:** Switches between Local Metal `.gguf` models, Cloud APIs (Google Gemini, OpenAI ChatGPT, Anthropic Claude with model submenus), **Antigravity CLI (`agy`)**, and **External MCP Servers**. **In Media Mode:** Switches between **Google Nano Banana 3 / 2 / Pro**, **Local Metal Diffusion (`sd-cli`)**, and **External MCP Image Generation**. Safely unloads the previous local model before loading another. |
| **Media Mode Toggle** (`photo.on.rectangle.angled` / sparkle photo) | — | Flips the active window between **Chat Mode** and **Media Generation Mode**, immediately updating the Model Picker, the right-side inspector (**Media Controls**), and the composer so prompts generate images straight into the chat thread with live progress & ETA. |
| **Think Toggle** (`brain`) | — | Enables or disables `<think>` chain-of-thought reasoning on supported models (e.g. Qwen3.5, Gemini 2.5 Flash). |
| **Tools Toggle** (`wrench.and.screwdriver`) | — | Enables or disables confirmation-gated local agent tools (`run_command`, `read_file`, `write_file`, `list_dir`, `generate_image`, and `.md` memory tools). |
| **Voice / Mic Button** (`mic` / `mic.fill`) | `⌘ L` | Starts or stops live macOS microphone speech-to-text dictation directly into the composer (shown when Microphone is enabled in Settings). |
| **Spoken Responses Button** (`speaker.wave.2`) | — | Toggles automatic sentence-by-sentence Text-to-Speech (`AVSpeechSynthesizer`) for assistant replies, or stops active speech. |
| **Appearance Toggle** (Sun / Moon) | `⇧ ⌘ D` | Quickly toggles between Light and Dark mode (or pick System/Light/Dark in **View** or **Settings**). |
| **Picture Studio Button** (`photo.stack`) | `⇧ ⌘ I` | Opens the dedicated **Picture Studio** window (`Tools → Media → Picture Studio…`). |
| **Video Studio Button** (`film.stack`) | `⇧ ⌘ V` | Opens the multi-model 100% Swift **Video Studio** window (`Tools → Media → Video Studio…`) for Metal Storyboard, Image-to-Video, Google Veo, OpenAI Sora & MCP video generation. |
| **Music Studio Button** (`music.note.list`) | `⇧ ⌘ M` | Opens the multi-model 100% Swift **Music Studio** window (`Tools → Media → Music Studio…`) for local Metal & Cloud Lyria song generation. |
| **Memory Manager Button** (`doc.text`) | `⌘ M` | Opens the persistent Markdown (`.md`) Memory editor (`MEMORY.md` and custom topic files). |
| **History Button** (`clock.arrow.circlepath`) | `⌘ Y` | Opens the **History Manager** (saved Conversations + chronological Tool Calls audit log). |
| **Settings Button** (`gearshape`) | `⌘ ,` | Opens **Settings & Models** (Appearance, Storage Locations, Voice, External APIs, Antigravity `agy` CLI, Built-in & External MCP Servers, and Model Downloader). |
| **New Conversation Button** (`square.and.pencil`) | `⌘ K` | Archives the active chat to History and starts a fresh chat inside the currently selected folder. |
| **Right Inspector Toggle** (`sidebar.right`) | `⌥ ⌘ \` | Shows or collapses the right-hand adaptive **Model Controls / Media Controls** inspector. |

![Zigvee.app Dark Mode 3-Pane Workspace](images/zigvee-chat.gif)

---

### 2. Left Conversations, Folders & `#tags` Sidebar (`⌘\`)

- **Header Buttons (`+ Folder` & `New Chat`):** Create a new color-coded folder tab (`⇧⌘N`) or start a fresh conversation (`⌘K`).
- **Folder Filter Strip (`All`, `Unfiled`, custom folders):** Click any colored folder pill to focus on just that folder, or stay on **All** to browse every folder nested as a collapsible section.
  - **Rename & Color a Folder:** **Double-click** any folder tab or section header (or **right-click → Rename & Color…**) to change its name, SF Symbol icon, and tab color using 10 quick color presets or the full macOS Color Picker.
  - **Drag & Drop:** Drag any conversation row onto a folder tab or folder section (or **Unfiled**) to organize it instantly.
  - **Per-Folder `+` Button:** Click `+` on any folder header to create a new conversation directly inside that folder.
- **Search & Sort Bar:** Search across titles, model names, message contents, and `#tags`; click the sort menu to sort by **Newest First**, **Oldest First**, **Title A–Z**, **Title Z–A**, or **Most Messages**.
- **`+` Tag Button & `#tag` Grouping Strip:** Click the small **`+` Tag** pill to create or assign `#tags` to the active conversation, then click any `#tag` pill in the strip (showing live chat counts) to filter and group all conversations sharing that tag.
- **Conversation Row Context Menu (Right-Click):** **Pin / Unpin to Top**, **Rename…**, **Edit Tags…**, **Quick Tag** (toggle existing tags in 1 click), **Move to Folder**, **Export…**, or **Delete**. Deleting a folder preserves all of its conversations by moving them back to **Unfiled**.

---

### 3. Center Chat Area, Status Bar & Message Composer

- **Status Bar (Top of Chat Pane):**
  - **Status Dot & Active Model Label:** Green when ready, orange while generating, spinner while loading.
  - **Active Thread `#tag` Chips & `+` Tag Button:** Click any `#tag` chip to filter the sidebar by that tag, or click **`+` Tag** to add/remove tags for the active conversation without leaving the chat.
  - **Speaking Pill (when TTS is active):** One-click **Stop Speaking**.
  - **Live Telemetry Readout:** Shows active backend (`In-process Metal`, `Cloud API`, `Antigravity (agy)`, `External MCP`), shared cross-model context turn count, **Local vs. Cloud token totals**, loaded `.md` memory file count, and Voice/Mic state.
- **Chat Message Bubbles:**
  - **Thinking Disclosure (`> Thinking`):** Expand or collapse chain-of-thought reasoning blocks.
  - **Tool Execution Chips:** Shows every tool invoked, its status/exit code, and expandable output.
  - **Inline Generated Images:** Images generated in Media Mode or via the `generate_image` tool render directly inside the assistant bubble with **Open**, **Copy Image**, and **Show in Finder** buttons (or **double-click** the image to open full-screen). While rendering, a live **"Creating image…"** progress bar shows elapsed time and an estimated countdown.
  - **Sub-Conversation Launch (`Double-Click` or `Sub-chat` pill):** Double-click any assistant bubble (or click its **Sub-chat** button, which shows the live reply count) to open a native resizable, minimizable, maximizable macOS **Sub-Conversation** window seeded with full surrounding chat context. Closing the sub-chat window returns focus to the main chat while letting any active generation or tool run finish in the background.
  - **Bubble Actions:** Replay spoken TTS (`speaker.wave.2`) or copy Markdown (`doc.on.doc`).
- **Composer Bar (Bottom):**
  - **Attachment Chips & Paperclip (`⌘U`):** Attach text, code, `.pdf` documents (text extracted via `PDFKit`), or vision images (`.png`, `.jpg`, `.webp`, `.heic`, `.gif`), or **drag and drop files directly onto the chat window**. Remove any queued attachment with its `×` button.
  - **Message Input Field:** Press **`Return`** to send (or generate an image in Media Mode), **`Shift+Return`** for a newline.
  - **Live Mic Button (`⌘L`):** Shown when Voice Input is enabled, with an animated audio level indicator.
  - **Send / Generate / Stop (`⌘.`) Button:** Sends the prompt, triggers Media generation (sparkle button in Media Mode), or turns into a red square Stop button (`⌘.`) during active streaming.

![Zigvee.app Media Generation Mode](images/zigvee-media-mode.gif)

---

### 4. Right Adaptive Inspector (`⌥⌘\`)

The right panel adapts automatically to the active mode and backend:

#### In Chat Mode — **Model Controls**
- **Active Model Card:** Shows the loaded backend & model, context window badge, **Reload / Unload** controls (Local Metal), or a live **Cloud / `agy` / MCP Model Picker** + custom model ID field.
- **Working Folder:** Displays the default working directory (`cwd`) for local shell/file tools with **Change…** and **Reveal in Finder** buttons (persisted automatically per workspace).
- **Capabilities Badges:** Live pills showing what the active model supports (`Metal GPU`, `Cloud Streaming`, `Antigravity CLI`, `MCP Server`, `Text & PDF Files`, `Image Vision`, `Reasoning`, `Local Tools`, `Remote MCP Tools`).
- **Token Usage Tracker:** Separate prompt/input and completion/output token totals for **Zigvee (Metal)** and **Cloud APIs** (broken down by **Gemini**, **ChatGPT**, **Claude**, **Antigravity**, and **MCP**), toggleable between **All-Time** and **This Session**, with a 1-click Reset button.
- **Sampling & Generation Parameters:** Sliders & controls for **Temperature**, **Top-P**, **Top-K** (Local Metal sampler), **Max Output Tokens**, **Context Window (`Auto` / `2048` / `4096` / `8192`)**, and **Thinking / Reasoning** (automatically hides unsupported parameters such as temperature on OpenAI `o4-mini`).
- **Antigravity (`agy` CLI) Controls (when `agy` is selected):** Pick `agy` Model (auto-discovered via `agy models`), **Mode** (`ask` / `agent` / `plan`), **Effort** (`low` / `medium` / `high` / `xhigh`), and optional **Conversation ID** to resume an existing `agy` session.
- **External MCP Tools (when an MCP Server is selected):** Lists discovered remote MCP tools and lets you test/refresh server status.
- **Custom System Prompt:** Edit or reset the live system prompt for the current conversation.

#### In Media Generation Mode — **Media Controls**
- **Image Backend & Model Pickers:** Choose between **Google Nano Banana 3 / 2 / Pro**, **Local Metal Diffusion (`sd-cli`)** with any installed `.gguf`/`.safetensors` image model, or any configured **External MCP Server** serving `/v1/images/generations`.
- **Generation Parameters:** **Aspect Ratio** (`1:1`, `16:9`, `9:16`, `4:3`, `3:2`), **Sampling Steps** slider, **MCP Resolution** preset (calibrated for fast remote rendering), and **Negative Prompt**.
- **Media Library Quick Actions:** Live item count, **Open Media Manager (`⇧⌘I`)**, and **Return to Chat Mode**.

---

### 5. Dedicated Studio Windows & Settings (`⌘,`)

- **Picture Studio (`Tools → Media → Picture Studio…` / `⇧⌘I`):** Full-featured image generation studio and searchable library (`~/Documents/Zigvee/media/` by default). Preview selected artwork, **double-click** to open in the full-screen lightbox or macOS Preview, **Attach** to chat, **Copy**, **Reuse** prompt, **Reveal in Finder**, **Delete**, or download local diffusion models.
- **Video Studio (`Tools → Media → Video Studio…` / `⇧⌘V`):** Multi-model 100% Swift video studio (`~/Documents/Zigvee/videos/`). Render local Apple Silicon Metal H.264 storyboards & image-to-video clips (combining Picture Studio frames & Music Studio soundtracks), or generate via **Google Veo 3.1/3.0/2.0**, **OpenAI Sora 2/2 Pro**, or **External MCP Video Servers**, with built-in `AVKit` playback. See **[[Video Studio|Video-Studio]]**.
- **Music Studio (`Tools → Media → Music Studio…` / `⇧⌘M`):** Multi-model 100% Swift vocal & instrumental song studio (`~/Documents/Zigvee/music/`). Pick between **ACE-Step v1.5 Turbo / Base / SFT**, **Stable Audio Open Small**, **MusicGen Small**, **DiffRhythm DiT** (all running natively on Apple Silicon Metal via `mlx-swift`), **Google Lyria 4 / 3.5 / 3 Pro / 3 Clip** (Gemini API), or **External MCP Music Servers** with customizable song length (`1s–5:00`), presets, singer profiles, lyrics, cover art, and `.m4a`/`.wav` export. See **[[Music Studio|Music-Studio]]**.
- **Swift `.gguf` Trainer (`Tools → LLM → Train…` / `⇧⌘T`):** Train your own custom Llama-architecture `.gguf` model 100% natively in Swift + Apple Accelerate BLAS from pasted text, `.txt`/`.md`/`.jsonl`, Markdown Memory, or Chat History, with live loss chart, live generation preview, and direct GGUF v3 export & load on Metal.
- **Settings & Models (`⌘,`):**
  - **Appearance, Chat & Memory Settings:** System/Light/Dark appearance, default Temperature, Thinking, Tool-Calling, Auto-Approve Memory Saves.
  - **Storage & Save Locations:** Choose custom folders (`Choose…`, `Reveal`, `Reset All to Defaults`) for **LLM Models**, **Image Models**, **Generated Media**, **Markdown Memory**, **Chat & Tool History**, and **Working Folder**.
  - **Voice & Audio:** Toggle **Spoken Responses** (voice picker, speed slider, **Test Voice**) and **Voice Input / Microphone** (prefer on-device Apple Silicon recognition, live level meter, **Auto-Send After Speaking Pause**).
  - **External APIs (Cloud):** Private `0600` API keys and model presets for **Google Gemini**, **OpenAI ChatGPT**, and **Anthropic Claude** (`~/Library/Application Support/Zigvee/api_keys.json`).
  - **Antigravity (`agy` CLI):** Detect installed `agy` binary path, refresh available models (`agy models`), and set default Mode/Effort.
  - **Built-in & External MCP Servers:** Start/stop the app's built-in 100% Swift MCP Server, or add external Streamable-HTTP MCP servers (URL, optional Bearer token, model, **Test** button for `initialize` / `tools/list` / `/v1/models` + image capability probe).
  - **Curated GGUF Model Downloader & Custom URL:** One-click Hugging Face downloads (`Qwen3.5-4B`, `Microsoft Phi-4-mini`, `Google Gemma 3n E2B/E4B`) or any custom `.gguf` URL with progress bars, **Cancel**, **Use**, and **Delete**.

![Zigvee Media Manager Studio](images/zigvee-media-manager.gif)

![Zigvee Settings, Storage Locations, Voice & External APIs](images/zigvee-settings.gif)

---

## Menu Bar Reference

### File Menu
- **New Window (`⌘N`)** — Opens a brand-new independent simultaneous Zigvee window (never closes existing windows; shares a single Metal engine safely via `SharedLocalMetalPool` if two windows use the same local `.gguf`).
- **New Conversation (`⌘K`)** — Archives the current chat to History and starts a new conversation in the active folder.
- **New Conversation Folder… (`⇧⌘N`)** — Creates a new color-coded folder tab.
- **Attach Files… (`⌘U`)** — Attaches text, code, PDF, or vision image files to your next message.
- **Import Conversation… (`⌘I`)** — Imports exported `.json` sessions or Markdown (`.md`) transcripts.
- **Export Conversation… (`⌘E`)** — Exports the current conversation as `.md` or `.json`.
- **Open GGUF Model… (`⌘O`)** — Loads any `.gguf` file from disk.
- **Settings & Models… (`⌘,`)** — Opens Settings, Storage Locations, Voice, External APIs, MCP & Model Downloader.

### View Menu
- **Hide / Show Conversations Sidebar (`⌘\`)** — Collapses or expands the left sidebar.
- **Hide / Show Model Controls Panel (`⌥⌘\`)** — Collapses or expands the right adaptive inspector.
- **Appearance (`System` / `Light` / `Dark`)** & **Toggle Light / Dark Mode (`⇧⌘D`)**.

### Tools Menu
- **History… (`⌘Y`)** — Browse, Resume, Export, Import, or Delete saved conversations, and inspect the chronological **Tool Calls** audit log.
- **Media → Picture Studio… (`⇧⌘I`)** — Opens the AI Image Generation & Picture Library studio window.
- **Media → Video Studio… (`⇧⌘V`)** — Opens the multi-model 100% Swift Video Studio window.
- **Media → Music Studio… (`⇧⌘M`)** — Opens the multi-model 100% Swift Music Studio window.
- **LLM → Train… (`⇧⌘T`)** — Opens the 100% Swift `.gguf` Model Trainer window.
- **Memory Files (`.md`)… (`⌘M`)** — Opens the persistent Markdown memory manager.
- **Open Memory Folder in Finder** — Reveals your configured Markdown memory folder.
- **Enable Local Tool-Calling / Enable Thinking / Auto-Approve Memory Tools** — Live session toggles.
- **Spoken Responses / Voice Input / Toggle Microphone Listening (`⌘L`) / Stop Speaking**.
- **Reset Session Tool Approvals** — Clears all "Always Allow" tool approvals for the current session.
- **Stop Generating (`⌘.`)** — Immediately cancels active generation or speech.

### Help Menu
- **Zigvee Help (`⌘?`)** — Opens the complete built-in Controls Reference & Help Guide inside `Zigvee.app`.
- **Open GitHub Wiki** — Opens this wiki in your default browser.
- **Open Zigvee Memory Folder** — Reveals your `.md` memory directory in Finder.

---

## Recommended Local Models (8 GB Apple Silicon)

| Model | Quant | Size | Notes |
| :--- | :---: | :---: | :--- |
| **Qwen3.5-4B** | `Q4_K_M` | ~2.6 GB | Default; supports `<think>` reasoning & XML tool-calling |
| **Microsoft Phi-4-mini-instruct** | `Q4_K_M` | ~2.3 GB | Fast coding, math, and logic |
| **Google Gemma 3n E2B-it** | `Q4_K_M` | ~2.8 GB | Very fast everyday chat |
| **Google Gemma 3n E4B-it** | `Q4_K_M` | ~4.2 GB | Higher quality; auto-tuned `ctx=2048` on 8 GB Macs |

---

## Keyboard Shortcuts

| Shortcut | Action |
| :--- | :--- |
| `⌘ N` | Open New Independent Zigvee Window (`File → New Window`) |
| `⌘ \` | Show / Hide Conversations, Folders & `#tags` Sidebar |
| `⌥ ⌘ \` | Show / Hide Right Adaptive Model / Media Controls Panel |
| `⇧ ⌘ I` | Open Picture Studio (`Tools → Media → Picture Studio`) |
| `⇧ ⌘ V` | Open Multi-Model Video Studio (`Tools → Media → Video Studio`) |
| `⇧ ⌘ M` | Open Multi-Model Music Studio (`Tools → Media → Music Studio`) |
| `⇧ ⌘ T` | Open Swift `.gguf` Trainer Studio (`Tools → LLM → Train`) |
| `⌘ U` | Attach Files (Text, Code, PDF, Vision Images) |
| `⇧ ⌘ N` | Create New Color-Coded Conversation Folder |
| `⇧ ⌘ D` | Toggle Light / Dark Mode |
| `⌘ K` | New Conversation (auto-saves current session) |
| `⌘ I` | Import Conversation (`.md` / `.json`) |
| `⌘ E` | Export Conversation (`.md` / `.json`) |
| `⌘ O` | Open GGUF Model |
| `⌘ ,` | Settings, Storage Locations, Voice, APIs, MCP & Model Downloader |
| `⌘ L` | Start / Stop Microphone Voice Input |
| `⌘ Y` | Tools & Conversation History |
| `⌘ M` | Persistent Markdown Memory Manager |
| `⌘ .` | Stop Generating / Stop Speaking |
| `⌘ ?` | Zigvee Help & Complete Controls Guide |
