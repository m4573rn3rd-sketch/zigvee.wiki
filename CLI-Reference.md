# CLI Reference (`zigvee`)

`zigvee` runs your `.gguf` model directly in-process on Apple Silicon Metal with streaming tokens, optional thinking output, confirmation-gated tools, and persistent `.md` memory.

![zigvee CLI](images/zigvee-chat.gif)

## Command-Line Flags

```sh
zigvee [options] [prompt...]
```

| Flag | Description |
| :--- | :--- |
| `-m, --model <name\|path>` | Model filename, partial match, or path to `.gguf` (default: `Qwen3.5-4B-Q4_K_M.gguf`) |
| `--models-dir <dir>` | Directory containing `.gguf` models (default: `~/Downloads/source/llm_modles`) |
| `--list-models` | List available `.gguf` models and exit |
| `-c, --ctx-size <n>` | Context window size (default: `8192`) |
| `-t, --temp <0.0-2.0>` | Sampling temperature (default: `0.7`) |
| `--max-tokens <n>` | Max tokens per reply (default: `2048`) |
| `--no-think` | Disable model reasoning/thinking for faster direct answers |
| `--hide-thinking` | Keep reasoning enabled internally but hide `<think>` output |
| `--no-tools` | Disable local tool-calling (pure text chat) |
| `-y, --yes` | Auto-approve tool calls without prompting |
| `-s, --system <text>` | Override the base system prompt |
| `--url <http://...>` | Optional: connect to an external OpenAI-compatible `llama-server` instead of in-process Metal |
| `--serve-mcp` | Run the built-in 100% Swift Streamable-HTTP MCP + OpenAI-compatible server (`/mcp`, `/v1/chat/completions`, `/v1/images/generations`, `/v1/models`, `/health`) |
| `--mcp-host <ip>` | Bind host for `--serve-mcp` (default: `0.0.0.0`) |
| `--mcp-port <port>` | Bind port for `--serve-mcp` (default: `8090`) |
| `--mcp-api-key <key>` | Optional Bearer token required for MCP server endpoints |
| `--mcp-upstream <url>` | Optional upstream OpenAI/Ollama server URL to proxy |
| `--image-model <path>` | Optional diffusion model (`.gguf`/`.safetensors`) for MCP `/v1/images/generations` & `generate_image` |
| `--image-models-dir <dir>` | Optional directory containing image diffusion models for `--serve-mcp` |
| `--stats` | Show token/second timing stats after replies |
| `-v, --verbose` | Show verbose `llama.cpp` loading logs |
| `--version` | Show app version & developer metadata |
| `-h, --help` | Print CLI usage help |

## Interactive Slash Commands

| Command | Description |
| :--- | :--- |
| `/help` | Show all commands |
| `/clear` | Clear conversation history, KV cache, and session tool approvals |
| `/system [text]` | Show or update the base system prompt |
| `/tools [on\|off]` | Toggle local tool-calling |
| `/think [on\|off\|hide]` | Toggle reasoning/thinking mode |
| `/temp <0.0-2.0>` | Adjust sampling temperature |
| `/models` | List `.gguf` models in the models directory |
| `/memory [topic\|open]` | List/read `.md` memory files or open the memory folder in Finder |
| `/remember <note>` | Save a dated bullet to `MEMORY.md` (or `/remember topic: note`) |
| `/forget <text>` | Remove matching lines from `MEMORY.md` |
| `/save [file.md]` | Save the current conversation transcript to Markdown |
| `exit` / `/exit` / `/quit` | Quit (`Control+C` while generating stops just the current reply) |

## Examples

```sh
# Interactive chat with fast direct replies
zigvee --no-think

# Single-shot prompt
zigvee "Explain Apple Silicon unified memory in 3 bullets"

# Pipe file contents into a prompt
cat README.md | zigvee "Summarize this README"
```
