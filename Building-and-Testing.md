# Building & Testing

## Requirements

- **macOS:** macOS 14+ on Apple Silicon (Metal GPU), Xcode 16+ (Swift 6)
- **Linux ARM64 (CLI & MCP Server):** Swift 6 toolchain (`swift build` / `swift test`), `libllama` built from `llama.cpp`, optional `sd-cli` (`stable-diffusion.cpp`) for remote MCP image generation
- **Models:** At least one `.gguf` model in your configured LLM Models folder (default: `~/Downloads/source/llm_modles/`, default model: `Qwen3.5-4B-Q4_K_M.gguf`)

## Opening in Xcode

```sh
open ~/Code/zigvee/Zigvee.xcodeproj
```

Choose a scheme:
- **`ZigveeGUI` + `⌘R`** — Build & launch **`Zigvee.app`** (SwiftUI GUI).
- **`zigvee` + `⌘R`** — Build **`zigvee`** CLI and launch it in a clean macOS Terminal window.
- **`zigvee (LLDB)` + `⌘R`** — Debug the CLI directly inside Xcode with breakpoints.
- **`⌘U` (any scheme)** — Run all **74 macOS XCTest** unit & regression tests.

## Building & Installing from Terminal (macOS)

```sh
cd ~/Code/zigvee

# 1. Run all 74 macOS unit & regression tests
xcodebuild test -project Zigvee.xcodeproj -scheme zigvee -destination 'platform=macOS,arch=arm64'

# 2. Build & install Zigvee.app
xcodebuild -project Zigvee.xcodeproj -scheme ZigveeGUI -configuration Release -destination 'platform=macOS,arch=arm64' -derivedDataPath build build
rm -rf ~/Applications/Zigvee.app
cp -R build/Build/Products/Release/Zigvee.app ~/Applications/Zigvee.app

# 3. Build & install zigvee CLI + Built-in MCP Server
xcodebuild -project Zigvee.xcodeproj -scheme zigvee -configuration Release -destination 'platform=macOS,arch=arm64' -derivedDataPath build build
mkdir -p ~/.local/bin ~/.local/lib
rm -rf ~/.local/lib/llama.framework
cp -R Frameworks/llama.xcframework/macos-arm64_x86_64/llama.framework ~/.local/lib/llama.framework
install -m 755 build/Build/Products/Release/zigvee ~/.local/bin/zigvee
rm -rf build
```

## Building & Testing on Linux ARM64 (SwiftPM)

```sh
cd ~/zigvee
swift test
swift build -c release
.build/release/zigvee --serve-mcp --port 8090 --ctx-size 4096
```

## Test Suite Overview (80 Automated Tests)

### macOS XCTest Suite (`zigveeTests` — 74 Tests)
- **`MusicStudioTests` (15 tests)** — Multi-model Music Studio catalog & duration bounds (`ACE-Step Turbo/Base/SFT`, `Stable Audio Open Small`, `MusicGen Small`, `DiffRhythm`, `Google Lyria 4/3.5/3 Pro/3 Clip`, `MCP`), Qwen3 BPE & T5 Unigram tokenizers, `silence_latent.pt` ZIP loader, fade/normalize audio DSP, Zigvee presets & Singer Profile persistence, **Video Studio** catalog, persistence & live 1280×720 H.264 Metal `.mp4` render verification, plus opt-in live Apple Silicon Metal music generation tests (`ZIGVEE_RUN_LIVE_MUSIC_TEST=1`, `ZIGVEE_RUN_LIVE_STABLE_AUDIO=1`, `ZIGVEE_RUN_LIVE_MUSICGEN=1`).
- **`CLIOptionsTests` (9 tests)** — Argument parsing, `--` passthrough, `--serve-mcp`, temperature/URL/context validation, version metadata.
- **`ToolsTests` (9 tests)** — `write_file` (including parent-is-a-file guard), `read_file` line ranges, `list_dir` sorting, `run_command` stdout/stderr/exit codes, previews, confirmation prompts.
- **`MemoryStoreTests` (19 tests)** — `MEMORY.md` & topic `.md` creation, path-traversal blocking (`../`), `forget_memory`, context truncation guard, full tool workflow, `ChatHistoryStore` session/tool-log persistence & `.md`/`.json` import/export, nested color-coded folders (`FolderTabColorPreset` / `colorHex`), `#tag` persistence & filtering, `StorageLocations` persistence, `SubConversation` & `WorkspaceStateStore` persistence, Cross-Model context handoff, `MediaLibraryStore` & Media Mode, `VoiceController` speech sanitizer & streaming sentence buffer, `ExternalAPISettingsStore` (`0600` key storage) & Gemini/OpenAI/Claude/Nano Banana payload builders, `AgyCLIClient` NDJSON streaming & `agy models` parser, `ChatAttachment` & multimodal payload encoding, `TokenUsageLedger`, `MCPSettingsStore` & JSON-RPC / `/v1/images/generations` endpoints, plus full Swift `.gguf` training → GGUF v3 export → `NativeLlamaActor` Metal load & inference round-trip.
- **`QwenChatFormatterTests` (7 tests)** — Multi-model chat template auto-detection & rendering (`Qwen/ChatML`, `Google Gemma`, `Microsoft Phi-4`, `Llama 3`), thinking mode, streaming `<think>` splitter, XML & JSON `<tool_call>` parsing, truncated `<tool_call>` stripping.
- **`ChatClientTests` (4 tests)** — SSE streaming, chunked tool-call reassembly, HTTP & SSE error surfacing.
- **`AgentAndServerTests` (9 tests)** — `ModelStore`, `ConversationStore`, stats formatting, multi-round `TurnRunner` tool loops, and **Web Server SQLite JSON REST API** (Basic Auth, Bearer login, PBKDF2 hashing, CRUD, and password-protected `/api-docs`).

### Linux SwiftPM Suite (`ZigveeCoreTests` — 6 Tests)
- Cross-platform CLI parsing, Markdown memory & tool execution, 100% Swift MCP Server JSON-RPC / OpenAI-compatible HTTP routes, static web server rendering, and **SQLite JSON REST API + protected `/api-docs`** authentication & CRUD.
