# Where to look

Check every path below. A path that does not exist is skipped without comment. A path that exists and cannot be read is listed as not read.

Home paths are written with `~`. Use the real home folder to open them and `~` to name them.

## In the project root

| File | What it holds |
| --- | --- |
| `.mcp.json`, `mcp.json` | MCP servers (shared format) |
| `.vscode/mcp.json` | MCP servers, VS Code |
| `.github/mcp.json` | MCP servers, GitHub Copilot CLI |
| `.cursor/mcp.json` | MCP servers, Cursor |
| `.claude/mcp.json` | MCP servers, Claude Code |
| `.windsurf/mcp_config.json` | MCP servers, Windsurf |
| `.agents/mcp_config.json` | MCP servers, Antigravity |
| `.trae/mcp.json` | MCP servers, Trae |
| `claude_desktop_config.json` | MCP servers, a checked-in Claude Desktop file |
| `.gemini/settings.json` | MCP servers and trust, Gemini CLI |
| `.codex/config.toml` | Codex settings and MCP servers |
| `.claude/settings.json`, `.claude/settings.local.json` | Claude Code permissions, hooks and `env` |
| `.vscode/settings.json` | VS Code agent mode approvals, and the terminal environment |

## In the home folder

| File | What it holds |
| --- | --- |
| `~/.claude.json` | Claude Code MCP servers, including one list per project under `projects`. Its other fields can hold an API key: check 6 reads the whole file |
| `~/.claude/mcp.json` | MCP servers, Claude Code |
| `~/.claude/settings.json` | Claude Code permissions, hooks and `env` |
| `~/.cursor/mcp.json` | MCP servers, Cursor |
| `~/.copilot/mcp-config.json` | MCP servers, GitHub Copilot CLI |
| `~/.codeium/windsurf/mcp_config.json` | MCP servers, Windsurf |
| `~/.gemini/config/mcp_config.json`, `~/.gemini/antigravity/mcp_config.json` | MCP servers, Antigravity |
| `~/.gemini/settings.json` | MCP servers and trust, Gemini CLI |
| `~/.codex/config.toml` | Codex settings and MCP servers. If `CODEX_HOME` is set, the file is `$CODEX_HOME/config.toml`. Codex profile files sit beside it, named `<profile>.config.toml`: read each one |
| `~/Library/Application Support/Claude/claude_desktop_config.json` | MCP servers, Claude Desktop on macOS |
| `~/AppData/Roaming/Claude/claude_desktop_config.json` | MCP servers, Claude Desktop on Windows |
| `~/Library/Application Support/Code/User/mcp.json` | MCP servers, VS Code on macOS |
| `~/.config/Code/User/mcp.json` | MCP servers, VS Code on Linux |
| `~/AppData/Roaming/Code/User/mcp.json` | MCP servers, VS Code on Windows |
| `~/Library/Application Support/Code/User/settings.json` | VS Code agent mode approvals and terminal environment, macOS |
| `~/.config/Code/User/settings.json` | VS Code agent mode approvals and terminal environment, Linux |
| `~/AppData/Roaming/Code/User/settings.json` | VS Code agent mode approvals and terminal environment, Windows |

## Where servers are listed inside a file

- JSON files list servers under `mcpServers`, `servers` or `mcp_servers`. Read all three if present.
- `.mcp.json` and `.github/mcp.json` may instead list servers at the top level, with no `mcpServers` around them. There, each top-level key whose value holds `command`, `url` or `type` is a server.
- `~/.claude.json` also holds `projects`, with one entry per project path, each with its own `mcpServers`. Check every entry. When an item comes from one of them, say `~/.claude.json (a project entry)` and do not print the project's path.
- Codex lists servers as `[mcp_servers.<name>]` tables in `config.toml`.

## In a remote window

In an SSH, WSL or container session, the project and the home folder are the ones on the machine the project is on.
