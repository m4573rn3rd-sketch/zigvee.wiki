# Markdown (`.md`) Memory System

`zigvee` gives your local LLM persistent, human-readable memory stored as plain **Markdown (`.md`)** files on your Mac. Both **`Zigvee.app`** and **`zigvee` CLI** share the exact same memory folder.

![Zigvee Markdown Memory Manager](images/zigvee-memory.gif)

## Where Memory Is Stored

- **Default Folder:** `~/Documents/Zigvee/memory/`
- **Primary Index File:** `MEMORY.md` — automatically loaded into the system prompt on every conversation turn (capped at `2,600` characters so 4B models stay comfortably inside their context window).
- **Topic Files:** Optional `.md` files such as `projects.md`, `preferences.md`, or `mac-setup.md`. Their names are listed in the system prompt so the AI knows to call `read_memory(topic)` whenever needed.
- **Environment Override:** Set `LOCAL_AI_MEMORY_DIR=/custom/path` to use a different memory folder.

Example `MEMORY.md`:

```markdown
# Zigvee Memory

- [2026-12-20] Developer: Brandon McClain (m4573rn3rd-sketch).
- [2026-12-20] Runs zigvee in-process on Apple Silicon Metal with Qwen3.5-4B.
- [2026-12-20] Prefers native Swift / SwiftUI macOS apps with XCTest coverage.
```

## Using Memory in `Zigvee.app` (GUI)

1. Click **Memory** in the toolbar or press **`⌘M`**.
2. Select **`MEMORY.md`** or any topic `.md` file from the sidebar, or type a new topic name and click **+ New .md File**.
3. Use the **Quick Note** bar to append a dated bullet, edit the full Markdown directly and click **Save .md**, or click **Open in Finder** to edit files in any external Markdown editor.
4. Toggle **Auto-approve AI memory saves** (enabled by default for sandboxed `.md` memory tools only; shell commands and arbitrary file writes still prompt for approval).

## Using Memory in `zigvee` (CLI)

| Command | Action |
| :--- | :--- |
| `/memory` | List all `.md` memory files and display `MEMORY.md` |
| `/memory <topic>` | Read `<topic>.md` (e.g. `/memory projects`) |
| `/memory open` | Open `~/Documents/Zigvee/memory/` in Finder |
| `/remember <note>` | Append a dated bullet to `MEMORY.md` |
| `/remember <topic>: <note>` | Append a dated bullet to `<topic>.md` |
| `/forget <text>` | Remove lines matching `<text>` from `MEMORY.md` |

## AI Memory Tools

When **Tools** are enabled, the model can manage `.md` memory directly during chat:

- `save_memory(entry, topic?)` — Appends `- [YYYY-MM-DD] <entry>` to `MEMORY.md` or `<topic>.md`.
- `read_memory(topic?)` — Reads `MEMORY.md` or `<topic>.md`.
- `list_memories()` — Lists all `.md` files in the memory directory.
- `forget_memory(query, topic?)` — Removes outdated lines matching `query` while preserving the `# Heading`.

## Safety & Path Sandboxing

`MemoryStore.resolveFileURL(topic:)` strictly sanitizes topic names into lowercase slugs inside the memory folder and blocks any `..`, `/`, or `\` path-traversal attempts.
