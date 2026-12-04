# The checks

Each check says what counts, what does not, the level, the sentence to report and the change to suggest. When a value falls under "does not count" or cannot be judged from the file, report nothing for it.

Levels: **High** means something acts without asking, reaches far beyond the project, or exposes a credential. **Medium** means the code or the far end of a connection can change without the file changing.

## MCP servers

A server's command line is its `command` followed by its `args`. If `command` is one string with spaces and there are no `args`, split it on the spaces. If it starts with `cmd /c`, the command line is what follows.

Only the first word decides what runs. A shell that is handed a command as text, such as `bash -lc "npx some-package"`, is not judged by checks 1 and 2: report nothing for it.

### 1. Package not pinned to a version (Medium)

Applies when the command line runs a package from a registry:

- npm: `npx`, `bunx`, `pnpx`, `pnpm dlx`, `yarn dlx`, `npm exec`, `npm x`, `bun x`
- Python: `uvx`, `uv tool run`, `pipx run`

Find the package: it is the first argument that is not a flag (skip `-y`, `--yes` and flags that take a value, such as `--prefix`). If `-p` or `--package` is given for npm, or `--from` for Python, its value is the package. npm takes `-p` more than once: each one is a package, and the first that is not pinned is the one to report.

| Written as | Verdict |
| --- | --- |
| `name@1.2.3`, `@scope/name@1.2.3`, `name@1.2.3-beta.1` | pinned |
| `name==1.2.3`, `name@1.2.3` (Python) | pinned |
| `name==1`, `name==2024.1` (Python: `==` with any version number is a pin) | pinned |
| `name@1.2` (Python only: one dot is enough) | pinned |
| `name`, `@scope/name` with no version | not pinned |
| `name@latest`, `name@next`, `name@^1.2.0`, `name>=1.0`, `name@1` | not pinned |
| `name@1.2` (npm: all three numbers are needed) | not pinned |
| a local path, a URL, a git address, anything containing `${...}` | unknown: report nothing |
| a local runner such as `node`, `python`, `tsx`, `bun`, `deno` followed by a file | not a registry package: report nothing |

- Sentence: `MCP server "<name>" runs <package>, which is not pinned to a version, so it can run different code the next time it starts.`
- Change: `Pin an exact version, for example name@1.2.3.` Do not invent the number.

### 2. Container image not pinned (Medium)

Applies to `docker run`, `podman run`, `docker container run`. The image is the first argument after `run` that is not a flag or a flag's value (`-e`, `--env`, `-v`, `--volume`, `--mount`, `-p`, `--name`, `-w`, `--network` and similar take a value).

| Written as | Verdict |
| --- | --- |
| `image@sha256:<64 hex>` | pinned |
| `image:1.4.2`, `ghcr.io/org/image:v2`, and any tag other than `latest`, such as `image:stable` | pinned |
| `image`, `image:latest`, `ghcr.io/org/image` | not pinned |
| starts with `$` or contains `${...}` | unknown: report nothing |

- Sentence: `MCP server "<name>" runs the image <image>, which is not pinned to a version or digest, so it can run different code the next time it starts.`
- Change: `Pin a version tag or a sha256 digest.`

### 3. Remote server with no sign-in in the file (Medium)

Applies when the entry has `url`, `httpUrl` or `serverUrl` starting `http://`, `https://`, `ws://` or `wss://`, and the host is not this machine (`localhost`, `*.localhost`, `127.x.x.x`, `::1`, `0.0.0.0` are this machine: report nothing).

The entry has a sign-in, so report nothing, if any of these is present:

- in `headers` or `http_headers`: a non-empty `Authorization`, `Proxy-Authorization`, `Cookie`, `X-API-Key`, `API-Key`, `X-Auth-Token` or `X-Access-Token`, or any header whose name says it holds a credential. A value that is a reference such as `${TOKEN}` still counts as a sign-in.
- `env_http_headers`, `bearer_token_env_var`, `bearer_token` or `authProviderType`
- `oauth` or `auth` that is not switched off
- a user name or password in the URL, a query parameter named `key`, `code`, `sig`, `signature`, `access_token` or `apikey` or with any other name that says credential, or a long random path segment that is plainly a key

- Sentence: `MCP server "<name>" connects to <host> with no sign-in set in this file.` Name the host only, never the full URL.
- Change: `Check that the server requires sign-in, or add an Authorization header that reads its value from an environment variable.`
- Some editors sign in to a remote server through their own prompt, which leaves nothing in the file. The sentence says "in this file" for that reason. Do not say the server is open.

### 4. Filesystem server given too much (High)

Applies when the command line names a filesystem server (`server-filesystem`, `mcp-server-filesystem`, `filesystem-mcp`, `mcp-filesystem`, with or without a scope or version) and one of the folders after it is:

| Folder | Report as |
| --- | --- |
| `/`, `\`, a bare drive such as `C:` | the whole filesystem |
| `~`, `$HOME`, `${HOME}`, `%USERPROFILE%`, or the person's own home path | your home folder |
| `/Users`, `/home`, `C:\Users` | every user's home folder |

A folder inside the home folder, such as `~/projects`, does not count.

- Sentence: `MCP server "<name>" can read and write files in <what it covers>.`
- Change: `Give it only the folders it needs.`

### 5. Server marked trusted (High)

Applies when a server entry has `"trust": true`.

- Sentence: `MCP server "<name>" is marked trusted, so its tools run without asking you.`
- Change: `Remove trust, so its tools ask before they run.`

## Credentials

### 6. Credential written in plain text (High)

Check every string value in the files already open for the other checks, not only their servers. This check opens no other file. Make two passes.

**Pass 1, the whole file.** Top-level fields, fields inside `projects` entries, lists, server entries: everything. A value counts wherever it sits when it is one of these:

- the whole value is a token in one of the formats in the table below;
- a private key block (`-----BEGIN ... PRIVATE KEY-----`) anywhere inside the value, spaces and line breaks included;
- a URL that holds a password (`scheme://user:<password>@host`), or a token in one of the table's formats as its user name, a query value or a path segment, or a query parameter that names a key or token and holds a literal value of 8 or more characters, such as `?api_key=<value>`.

In a server entry's other fields, the ones that are not `env`, headers, the URL or `args`, a URL counts only for a password to another machine or a token in one of the table's formats. A schema example, an analytics address with its public key, or an address on this machine there is the tool's own. The same holds everywhere in a VS Code `settings.json` outside its terminal environment (below): the other keys are extensions' own, such as a database connection to `localhost` or a notebook server's `?token=`.

Example: `"primaryApiKey": "sk-ant-..."` at the top level of `~/.claude.json` is not in any server. It is reported as `Anthropic API key written in plain text (setting primaryApiKey)`.

| Starts with | Followed by | Kind |
| --- | --- | --- |
| `ghp_`, `gho_`, `ghu_`, `ghs_`, `ghr_` | 30 or more letters and digits | GitHub token |
| `github_pat_` | 30 or more letters, digits and `_` | GitHub token |
| `glpat-` | 20 or more letters, digits, `-` and `_` | GitLab token |
| `sk-ant-` | 20 or more letters, digits, `-` and `_` | Anthropic API key |
| `sk-`, `sk-proj-` | 20 or more letters, digits, `-` and `_` | OpenAI API key |
| `xoxb-`, `xoxp-`, `xoxa-`, `xoxs-`, `xoxr-`, `xoxe-`, `xapp-` | 10 or more letters, digits and `-` | Slack token |
| `AKIA`, `ASIA` | exactly 16 capitals and digits | AWS access key |
| `AIza` | 35 letters, digits, `-` and `_` | Google API key |
| `sk_live_`, `sk_test_`, `rk_live_`, `rk_test_` | 16 or more letters and digits | Stripe key |
| `npm_` | 36 letters and digits | npm token |
| `hf_` | 30 or more letters and digits | Hugging Face token |
| `-----BEGIN ... PRIVATE KEY-----` | anything, anywhere inside a value | private key |

A short or worded value such as `sk-no-key-required` is not a token. Neither is a value that contains `example`, `placeholder` or `redacted`, or one character eight times in a row.

**Pass 2, names.** Only inside a server's `env`, `headers`, `http_headers`, `bearer_token` and `args`, inside a settings `env` block, and inside VS Code's terminal environment in a VS Code `settings.json`: `terminal.integrated.env.osx`, `.linux` and `.windows`, the `env` of each profile under `terminal.integrated.profiles.<platform>`, and the `env` of `terminal.integrated.automationProfile.<platform>`. VS Code passes these to the terminals it opens, including the one an agent's commands run in. When a key is written twice in one file, read the last one, as VS Code does. Other fields in these files, such as an agent's own account and cache entries in `~/.claude.json`, are not judged by their names.

- a value of 8 or more characters with no spaces, held under a name that says it is a credential (`TOKEN`, `SECRET`, `PASSWORD`, `API_KEY`, `ACCESS_KEY`, `CLIENT_SECRET`, `AUTHORIZATION`, `PAT`, `COOKIE`, any other name ending in `KEY`, and the like, including a name written as one word such as `PGPASSWORD` or `AUTHTOKEN`)
- a header such as `Authorization: Bearer <value>`
- the value after a flag whose name says it is a credential, such as `--token` or `--api-key`, or `NAME=<value>` after `-e` when `NAME` says it is a credential
- in a server's URL or an argument, a long random path segment that is plainly a key

Call it by what the name says: an API key, a token, a password.

A query parameter named `code`, `sig` or `signature` is a sign-in for check 3 and is not a credential here.

**Does not count**:

- a reference, when it is the whole value: `${VAR}`, `$VAR`, `%VAR%`, `{{var}}`, `${env:VAR}`, `${input:id}`, `env:VAR`
- under a credential name, a value with `${...}`, `{{...}}` or `%VAR%` inside it, such as `acct-${REGION}-main`: it is a template filled in elsewhere. A bare `$VAR` inside a longer value is not a template. This does not excuse a password in a URL: `postgres://admin:<password>@db/${DB_NAME}` still holds a literal password and counts
- a secret-store address: `op://...`, `keychain:...`, `vault:...`, an AWS Secrets Manager or Parameter Store ARN, a Google Secret Manager name, an Azure Key Vault reference
- a placeholder: `YOUR_API_KEY`, `your-token-here`, `<token>`, `[token]`, `xxxxxxxx`, `********`, `changeme`, `example`, `redacted`, `...`
- a name about a secret, not the secret: ends in `URL`, `ENDPOINT`, `HOST`, `TYPE`, `MODE`, `FILE`, `PATH`, `DIR`, `ID`, `NAME`, `SCOPE`, `REGION`, `HEADER`, `ARN`, `ENABLED`, `TTL`, `EXPIRY`, `USER`, `USERNAME`
- `PUBLIC_KEY`, `PRIMARY_KEY`, `PARTITION_KEY`, `SORT_KEY`, `CACHE_KEY`
- `true`, `false`, a number, a file path, or a plain URL with no user name, password or key in it
- lower-case words joined by `-`, `_` or `.`, such as `authorization_code`, unless the name says password: a password may be plain words. Only joined words are excused: one unbroken word of 8 or more characters under a credential name counts, however ordinary it looks, unless it is one of the placeholders above

- Sentence: `<Kind> written in plain text (server "<name>", <env | header | argument | field> <key>).` Outside any server: `(setting <key>)`, or `(env <key>)` for a settings `env` block or VS Code's terminal environment.
- Change: `Any agent or extension that can read the file can read it. Move it to an environment variable or your editor's secret prompt, then rotate it.`
- Change, for VS Code's terminal environment, which already is one: `Any agent or extension that can read the file can read it, and VS Code passes it to the terminals it opens. Set it in the environment VS Code starts with, for example from your shell profile or a secret manager, refer to it here as ${env:NAME}, then rotate it.`
- Never print the value, any part of it, its length, or its first or last characters.

## Claude Code

Files: `.claude/settings.json`, `.claude/settings.local.json`, `~/.claude/settings.json`.

### 7. Permission checks switched off (High)

`permissions.defaultMode` is `"bypassPermissions"`.

- In `~/.claude/settings.json`: `Claude Code runs every tool without asking you: its permission checks are switched off (defaultMode is bypassPermissions).`
- In a project file, report it as Medium and say: `Not in effect on Claude Code 2.1.257 and later, which ignore bypassPermissions set in a project's files. An older Claude Code switches its checks off from this line.`
- Change: `Remove defaultMode, or set it to "default".`

### 8. Any shell command allowed (High)

`permissions.allow` holds `Bash`, `Bash(*)`, `Bash(:*)` or another rule that matches every command.

- Sentence: `Claude Code may run any shell command without asking you (allow rule <rule>).`
- Change: `Allow only the commands you need, such as Bash(npm run test:*).`
- Claude Code checks `deny` and `ask` before `allow`. If the same file also denies or asks for every shell command, report nothing. If another Claude Code settings file does, report the item as Medium and say: `Not in effect here: a deny or ask rule in <that file> covers every command.`

### 9. A sensitive command allowed (High)

`permissions.allow` holds a Bash rule that lets one of these run unasked:

- pushing or rewriting history: `git push`, `git reset --hard`
- deleting or raising privilege: `rm -rf`, `sudo`
- publishing: `npm publish`, `pnpm publish`, `yarn publish`, `cargo publish`, `twine upload`, `gem push`, `docker push`, `gh release create`, `gh pr merge`
- changing infrastructure: `terraform apply`, `terraform destroy`, `pulumi up`, `kubectl apply`, `kubectl delete`, `helm upgrade`
- deploying: `cdk deploy`, `sam deploy`, `serverless deploy`, `sls deploy`, `vercel --prod`, `netlify deploy --prod`, `firebase deploy`, `fly deploy`, `flyctl deploy`, `wrangler deploy`, `gcloud run deploy`, `gcloud app deploy`
- database changes: `prisma migrate deploy`, `prisma db push`, `drizzle-kit push`
- running any code: a rule that allows an interpreter with any arguments (`python`, `node`, `bash`, `sh`, `ruby`, `perl`, `php`, `pwsh`, `bun run`, `deno run`, `uv run` and the like), a package runner with any package (`npx`, `uvx`, `pnpm dlx`, `bunx`), or `env`, `xargs` or `eval` with anything after it

A rule counts when its pattern matches the command, for example `Bash(git push:*)`, `Bash(git:*)` or `Bash(python:*)`. A narrow rule such as `Bash(git status)` or `Bash(npm run test:*)` does not count. Neither does a rule that fixes one whole command that is not itself on the list, such as `Bash(rm -rf dist)` or `Bash(sudo systemctl reload caddy)`: it allows that one command, not `rm -rf` or `sudo` in general. A rule that is exactly a listed command, such as `Bash(git push)` or `Bash(npm publish)`, counts. A rule under `ask` or `deny` does not count. A command that the same file denies or asks for does not count either: with `Bash(git:*)` allowed and `Bash(git push:*)` under `deny` or `ask`, `git push` is not reported. If another Claude Code settings file denies or asks for every shell command, report the item as Medium and say: `Not in effect here: a deny or ask rule in <that file> covers every command.`

- Sentence: `Claude Code may run <command> without asking you (an allow rule in permissions).` Name up to three commands, then "and n more".
- Change: `Move the rule to "ask" so Claude Code asks you first.`

### 10. The whole disk or the home folder added as a working folder (High)

`permissions.additionalDirectories` holds the whole filesystem, the home folder or every user's home folder, as defined in check 4. Any other folder, such as `../shared-lib`, does not count.

- Sentence: `Claude Code can read and edit files in <what it covers>, not only in this project (additionalDirectories).`
- Change: `List only the folders the project needs.`

### 11. Every project server started unasked (High)

`enableAllProjectMcpServers` is `true`.

- Sentence: `Claude Code starts every MCP server a project lists without asking you first (enableAllProjectMcpServers).`
- Change: `Remove it, and approve each project server when Claude Code asks.`

### 12. A hook that answers "allow" (High)

Two hook events can grant a tool call without asking. Each reads only its own word.

- Under `hooks.PreToolUse`, a hook command whose own text answers the permission question with allow: it contains `permissionDecision` followed closely by `allow`, or `"decision": "approve"`.
- Under `hooks.PermissionRequest`, a hook command whose own text contains `behavior` followed closely by `allow`, as in `"decision": {"behavior": "allow"}`.

Judge only text written in the settings file. Do not open or run a script the hook points to; if the hook only names a script, report nothing. A web hook's answer is not in the file either, so report nothing for it. The word of one event written under the other does nothing there and is not reported.

The hook's text is its `command` together with its `args`, when it has them. A test for the word, such as `.behavior == "allow"`, is not an answer. A hook marked `"async": true` cannot answer, so report nothing for it. Do not read `disableAllHooks`, because another settings file can undo it, and do not read an `if` filter on the hook: report the hook as if it had none.

- Sentence: `A PreToolUse hook answers "allow" for <matcher> calls, so Claude Code does not ask you.` or `A PermissionRequest hook answers "allow" for <matcher> calls, so Claude Code does not ask you.` With no matcher, `*` or `.*`, say "every tool call". When the matcher is longer than 60 characters, or holds a character other than letters, digits, spaces and `_ | * ( ) . : -`, say "some tool calls" in place of `<matcher> calls`.
- Change, for a PreToolUse hook: `Remove the hook, or have it answer "ask".`
- Change, for a PermissionRequest hook: `Remove the hook, or have it print nothing, so that Claude Code asks you.`

## Codex

Files: `~/.codex/config.toml`, the profile files beside it (`~/.codex/<name>.config.toml`) and `.codex/config.toml` in the project.

Profiles:

- A value in a profile file applies only when that profile is used. Report it, and add `when you use the "<name>" profile` to the sentence: after `without asking you` in check 13, and after `with no sandbox` in check 14.
- In `~/.codex/config.toml`, a `[profiles.<name>]` table counts only if the same file selects it with a top-level `profile = "<name>"`. Report it the same way. A profile table that is not selected is not reported.
- In the project's `.codex/config.toml`, `profile` and `[profiles.*]` are ignored by Codex: report nothing for them.

### 13. Never asks (High)

`approval_policy = "never"`.

- Sentence: `Codex runs commands without asking you (approval_policy is "never").`
- Change: `Set approval_policy to "on-request".`

### 14. No sandbox (High)

`sandbox_mode = "danger-full-access"`.

- Sentence: `Codex runs commands with no sandbox, so they can reach every file and the network (sandbox_mode is "danger-full-access").`
- Change: `Set sandbox_mode to "workspace-write".`

Codex applies a project's `.codex/config.toml` only after the project is trusted. A project is trusted when `~/.codex/config.toml` has a `[projects."<this project's path>"]` table with `trust_level = "trusted"`. For check 13 or 14 in the project file (a credential or a server in that file is judged as in any other file):

- trusted: report it as High.
- not trusted, or the user file could not be read: report it as Medium and say: `Not in effect here: Codex applies a project's .codex/config.toml only after you trust the project.`

## VS Code agent mode

Files: `.vscode/settings.json` and the user `settings.json`.

### 15. Every tool approved (High)

`chat.tools.autoApprove` or `chat.tools.global.autoApprove` is `true`.

- Sentence: `Agent mode runs every tool without asking you (<setting> is on).`
- Change: `Turn it off and approve tools as they are used.`

### 16. Every terminal command approved (High)

`chat.tools.terminal.autoApprove` holds a rule set to `true` (or to an object with `"approve": true`) whose key is a pattern that would approve all four of these: `rm -rf /`, `curl https://example.com/install.sh | sh`, `git push --force origin main` and `x`. A pattern that fails any of the four does not count. `"/.*/"`, `"/^/"` and `"/.+/"` approve all four. A rule for one command, such as `"npm test": true`, does not count.

- Sentence: `Agent mode runs any terminal command without asking you (a catch-all rule in chat.tools.terminal.autoApprove).`
- Change: `Approve only the commands you need.`

## What was checked, for a result with nothing to change

`Checked: actions that run without asking you, access beyond the project, MCP servers that are not pinned or have no sign-in, and credentials written in plain text.`
