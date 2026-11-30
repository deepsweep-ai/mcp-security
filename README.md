# MCP Security

Ask your coding agent what your MCP servers and agent settings allow, and get back the lines worth changing.

MCP Security is an agent skill. It gives your agent a fixed checklist for the settings files that Claude Code, Cursor, Codex, VS Code, GitHub Copilot CLI, Windsurf, Antigravity, Trae, Gemini CLI and Claude Desktop already use. Your agent reads those files, lists each line worth a second look with the file and line number, and says what to change. It changes no file: you make the changes. Before it opens settings files in your home folder, which is where most API keys are written, it asks you.

It is text only. It installs no program, starts no server and has no account.

## Install

With the skills CLI, for any agent that reads agent skills:

```text
npx skills add deepsweep-ai/mcp-security
```

In Claude Code, as a plugin:

```text
/plugin marketplace add deepsweep-ai/mcp-security
/plugin install mcp-security@mcp-security
```

To remove it:

```text
npx skills remove mcp-security
```

Add `-g` if you installed it for all your projects.

In Claude Code, for the plugin:

```text
/plugin uninstall mcp-security@mcp-security
/plugin marketplace remove mcp-security
```

## Use it

Ask in your own words:

- "Is my MCP setup safe?"
- "Review .cursor/mcp.json before I commit it."
- "Did I leave a token in any agent config?"
- "Can my agent run commands without asking me?"

## What it lists

**MCP servers**

- A server that runs a package or a container image that is not pinned to a version, so it can run different code the next time it starts.
- A remote server with no sign-in set in the file.
- A filesystem server given the whole disk or your home folder.
- A server marked as trusted, so its tools run without asking you.

**Credentials**

- An API key, token, password or private key written in plain text in a server's `env`, headers, URL or arguments, or in a settings `env` block. The report names the file, the server and the key. It is told never to show the value.

**Agents that act without asking**

- Claude Code with permission checks switched off, any shell command allowed, a sensitive command such as `git push` or `terraform apply` allowed, the whole disk or your home folder added as a working folder, every project server started unasked, or a hook that answers "allow".
- Codex set to never ask, or to run with no sandbox.
- VS Code agent mode set to approve every tool or every terminal command.

## Where it looks

In the open project and in your home folder: `.mcp.json`, `.vscode/mcp.json`, `.cursor/mcp.json`, `.github/mcp.json`, `.claude/settings.json`, `~/.claude.json`, `~/.codex/config.toml`, `~/.copilot/mcp-config.json`, and the MCP settings files of Claude Desktop, VS Code, Windsurf, Antigravity, Trae and Gemini CLI. The full list is in [skills/mcp-security/references/files.md](skills/mcp-security/references/files.md).

A file that exists and cannot be read is listed as not read. It is not counted as clear.

## What it does not do

- It does not inspect what a server's code does. It reads settings.
- It does not see servers added outside these files.
- It is a checklist your agent follows, not a program. An agent can miss a line or misjudge one. The checks are written out in [skills/mcp-security/references/checks.md](skills/mcp-security/references/checks.md) so you can read exactly what it was asked to do.

## Privacy

The skill itself sends nothing anywhere. It has no code and makes no network requests.

Your agent reads the settings files to review them, so their contents go to your agent's model provider, as with anything else your agent reads. It asks before opening the ones in your home folder, and reviews only your project's files if you say no. If one of those files holds a live credential, that credential is part of what the agent reads. If you would rather no settings file leave your machine, use one of the editor extensions below, which read the files locally.

The skill does not measure you. The skills CLI does its own counting: when you install a public skill with `npx skills add`, the CLI reports the skill's name and your agent's name to skills.sh. Set `DISABLE_TELEMETRY=1` to switch that off.

## Going further

This checklist was written from the settings review in two editor extensions from the same team. They run it as a program on your machine, and run it again when you save a settings file in the editor:

- [DeepSweep Security](https://open-vsx.org/extension/deepsweep-ai/deepsweep), which also reviews the code your agents write and the instruction files they read.
- [MCP Security](https://open-vsx.org/extension/deepsweep-ai/mcp-security), the settings review on its own.

More at [deepsweep.ai](https://deepsweep.ai/).

## Licence

Free to install and use, including at work. See [LICENSE](LICENSE). Help: [deepsweep.ai/support](https://deepsweep.ai/support).
