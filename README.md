<p align="center">
  <img src="assets/icon.png" width="96" alt="Vesper" />
</p>

<h1 align="center">Vesper</h1>

<p align="center">
  <b>A desktop coding agent built for long-running work.</b><br/>
  Built around <a href="https://refuseless.com/?ref=dwqxpimh">Refuseless</a>'s hosted open-weight models, and compatible with any OpenAI-compatible provider.
</p>

<p align="center">
  <a href="../../releases/latest">Download</a> ·
  <a href="#quick-start">Quick start</a> ·
  <a href="#features">Features</a> ·
  <a href="#privacy--security">Privacy &amp; security</a> ·
  <a href="#building-from-source">Build from source</a>
</p>

---

Vesper is a local agent that lives on your own machine, using real tools to read and edit files, run commands, search the web, and operate the desktop. It can also hand work off to subagents, and since it's made for long sessions, it compacts its context as it goes along and tracks token usage and cost. You can even keep talking to it while it's working.

This harness is largely composed of Refuseless AI's own open-weight abliterated models, making it an excellent choice for those interested in cybersecurity, reverse-engineering, and/or developing in a privacy-focused manner.

## Download

The installers for all releases can be found on the **[Releases page](../../releases/latest)**.

| Platform | File |
|---|---|
| Windows 10/11 (x64, ARM64) | `Vesper-<version>-win-<arch>.exe` |
| macOS 12+ (Apple Silicon, Intel) | `Vesper-<version>-mac-<arch>.dmg` |
| Linux (x64) | `Vesper-<version>-linux-x86_64.AppImage` or `.deb` |

> The builds are not code-signed yet. On Windows, SmartScreen may warn you: choose **More info → Run anyway**. On macOS, right-click the app and choose **Open** the first time. On Linux, `chmod +x` the AppImage before running it.

## Quick start

1. Install and open Vesper.
2. On the welcome screen, either:
   - **To create a Refuseless account**, you'll first need to sign up. This happens inside Vesper, in a sandboxed browser. Once you've created an API key, Vesper will spot it, validate it and then you can see your balance.
   - **Use one of the existing Refuseless keys** (they all start with `abl_`).
   - **Use a different provider:** OpenAI, Anthropic, OpenRouter, DeepSeek, Groq, Together, Mistral, Ollama, LM Studio, or any other OpenAI-compatible API endpoint.
3. Pick a model and a permission mode, select a project folder, and describe what you would like built.

## Features

### Agent
| | |
|---|---|
| **Files** | `read_file`, `write_file`, `edit_file`, atomic `multi_edit`, `list_dir`, `glob`, `grep` (uses ripgrep when installed). Every edit shows a diff and can be reverted on its own or for the whole turn. |
| **Shell** | PowerShell 7, Windows PowerShell or bash, with live output, timeouts and background jobs (`shell_output`). |
| **Web** | `web_search` (DuckDuckGo, Brave or Tavily) and `web_fetch` (pages converted to readable text). |
| **Subagents** | `task` runs parallel research or general subagents, each with a fresh context. They can use a cheaper model. Their cost counts toward the session. |
| **Computer use** | Screenshots plus mouse and keyboard control (Windows SendInput, xdotool, cliclick). Opt-in, and only with vision models. |
| **MCP** | Connect stdio MCP servers; their tools appear as `mcp__server__tool`. |
| **Interaction** | `ask_user` question cards, a live `todo_write` plan, and long-term `memory` across sessions. |
| **Multimodal** | Paste or drop images. Screenshots and `view_image` also feed images in, and they are dropped automatically for models without vision. |

### Long-running by design
- There is no limit on the number of steps in a turn; it continues until the job is completed. If the job involves repeating the same call and getting the same result, a loop detector can be used to stop the turn, and an optional step limit can be set.
- **Talk to it as it's working.** Any messages you send while it's running will be **queued** up and sent when it's done. You can edit them, or pull them back into the composer (↑ recalls the last message sent), or even hit **Send now** to send one at the agent's next step without halting it.
- **Readable transcripts.** The thinking, tool calls, intermediate replies and mid-run messages for each turn are all rolled into one collapsible **work block**, with the final answer below it.
- **Rewind and retry** - You can edit any of your earlier messages and resend from that point, even undoing changes you've made to the file since then. You can also retry a turn after switching to a different model to compare. The new model or new effort will take effect on the next step of the agent you're running.
- **Self-recovery.** If a reply is cut off due to the output limit, it will continue automatically. If the model is just thinking and not acting, it will be nudged to act. If a connection is dropped or there's an error on the provider's end, it will be retried (with backoff). If you close the app while a run is in progress, it can be resumed cleanly. If you approve something and then reload, the approval is still there. If a subagent needs approval, the approval requests will show up on its task row.
- **Context** - You can see how much context you have left with the live context meter. When it gets low you can automatically compact at some threshold you set, or manually type `/compact [focus]`. If you run out of context you can recover.

### Cost & models
- Tokens (and USD) used per request (including any cached in the input) are accounted for. This includes usage per session, per day and per model, and optionally per session budget.
- Live model catalogs, price overrides and a reasoning-effort picker (`off / low / high / max`).
- The Live Refuseless credit balance is shown in the title bar. You will receive warnings when it gets low and can top it up with one click.

### Refuseless lineup
Refuseless provides access to open-weight models via an OpenAI-compatible API. All models support a 1M token context window and variable levels of reasoning effort. Vesper includes the up-to-date list of models and their prices. The prices below (in USD per 1M tokens, for input / cached / output) are as of this writing – see refuseless.com for the latest.

| Model | Price | Good for |
|---|---|---|
| `glm-5.3-abliterated` | 1.25 / 0.25 / 2.25 | Hardest, longest agentic tasks |
| `kimi-k3.1-pro` | ~0.25 / 0.15 / 2.50 | Frontier open model with vision |
| `glm-5.3-flash-abliterated` | 0.25 / 0.15 / 0.80 | Everyday coding, sees images |
| `deepseek-v4.1-flash-abliterated` | 0.22 / 0.045 / 0.75 | Built for coding agents; Vesper's default |
| `deepseek-v4.1-flash-fast` | 0.05 / 0.003 / 0.15 | Subagents and bulk work; Vesper's default subagent model |
| `minimax-m3.1-flash` | 0.05 / 0.002 / 0.25 | Very long generations |

## Permission modes
`Plan` (read-only) → `Ask` → `Auto-edit` → `Auto` → `Full access`. Shift+Tab cycles through the modes, but never into Full access.

In all modes other than Full access, the guards will always ask before:
- risky commands include: recursive deletes and force pushes, `curl | sh`, editing the registry or firewall, `sudo`, and publishing.
- reading or writing secret files: `~/.ssh`, cloud credentials, `.env`, browser profiles, keychains;
- writing outside the workspace.

"Always allow" never overrides a guard.

## Privacy & security
- **No telemetry or analytics of any kind.** The only requests made are those to the providers you have configured, the sites the agent visits, and, once at startup, an optional request to GitHub's public releases API to check if there is a newer version of the agent.
- The API keys are encrypted using the OS keychain (via `safeStorage`).
- **All tool outputs are redacted of any secret information** - this includes API keys/tokens/private keys/connection strings/dotenv secrets/and any other keys you have configured. None of this information is shown to the model.
- **Prompt-injection fencing:** The web and MCP outputs are treated as untrusted, and the model is explicitly instructed not to follow any commands contained within them.
- Optional features include encryption of sessions at rest, incognito sessions that are never written to disk, and the ability to allow and block certain domains.
- An audit log, local to this tool, of all calls, decisions and guard hits. And, of course, a one-click wipe of all this local data.
- Electron hardening includes: sandboxed renderer processes, isolation of renderer contexts, strict Content Security Policies, validation of IPC senders, denial of all web permissions, no use of `<webview>`, and one Electron instance per browser profile.

## Keyboard
`Ctrl+K` - palette, `Ctrl+N` - new session, `Ctrl+Shift+N` - incognito, `Ctrl+J` - theme, `Ctrl+B` - sidebar, `Ctrl+.` - inspector, `Ctrl+,` - settings, `Shift+Tab` - mode, `Esc` - stop, `↑` - recall last queued message. (On macOS, use `⌘` instead of `Ctrl`.)

Slash commands: `/plan /compact /clear /incognito /fork /model /mode /init /memory /export /cost /settings`.

Vesper looks for instructions in one of `AGENTS.md`, `VESPER.md`, `CLAUDE.md` or `.cursorrules` in the root of the workspace.

## Building from source

Requires Node.js 20+.

```bash
git clone https://github.com/SummusStuprator/vesper.git
cd vesper
npm install
npm start            # run the app (npm run dev opens DevTools)
npm run check        # offline self-test: agent loop, tools, security policy (mock provider)
```

Build installers locally:

```bash
npm run dist:win     # NSIS installer (x64 + ARM64)
npm run dist:mac     # DMG (arm64 + x64), must run on macOS
npm run dist:linux   # AppImage + .deb
```

**To publish your fork**, run the `scripts/publish.ps1` script (using PowerShell on Windows, or `pwsh` on macOS/Linux). This will create the GitHub repository in your account, push the code, and tag a release. It will also strip out any AI-attribution lines from the (unpublished) commit history, so that you appear to be the only author. You can try the `-DryRun` option first. The `-PublishRelease` option will wait for the builds and then publish the release.

```bash
powershell -ExecutionPolicy Bypass -File scripts/publish.ps1 -DryRun
powershell -ExecutionPolicy Bypass -File scripts/publish.ps1 -PublishRelease
```

**Releases** - Create a new release (e.g. `v0.2.0`) by pushing a tag. The GitHub Actions workflow in `.github/workflows/release.yml` will build all three platforms and attach the installers to a draft GitHub release. You can then review and publish the draft release.

The other scripts, `npm run icons`, re-renders `assets/icon.png` and `icon.ico` from `assets/icon.svg`. `npm run shortcut` creates Desktop and Start menu shortcuts for a source checkout on Windows.

### Layout
```
main/         Electron main process: window, IPC, agent loop, providers, security, storage
main/tools/   fs, shell, web, computer use, MCP client
renderer/     UI (vanilla ES modules, no build step)
assets/       icons and logos
scripts/      self-test, publish script, icon renderer, shortcut helper, CDP dev driver
```

## Data location
Your user data (including settings, sessions, usage and the audit log) is kept in your user data folder. This is `%APPDATA%\Vesper\vesper` on Windows, `~/Library/Application Support/Vesper/vesper` on macOS and `~/.config/Vesper/vesper` on Linux. You can remove all of this data by using **Settings → Privacy & security → Wipe**.

## Supporting the project
The signup in the app and the top-up buttons both use this referral link: [refuseless.com/?ref=dwqxpimh](https://refuseless.com/?ref=dwqxpimh). Using it to sign up helps support Vesper in its development, with no additional cost to you.

## Disclaimer
Vesper is an independent, open-source project and is not associated with, supported by or sponsored by Refuseless. With the owner's permission, the Refuseless name and logo are included in Vesper's setup process, but they remain the property of Refuseless. You are responsible for your use of the models and tools that Vesper provides access to.

## License
[MIT](LICENSE)
