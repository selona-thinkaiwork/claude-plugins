# Context Accelerator Sync (plugin)

Two-way sync between a company's Context Accelerator usecases and a local folder, run by
Claude. Sync v4: the server decides every action; the scripts here only hash files,
transfer bytes and report back.

| Piece | Path |
|---|---|
| Setup skill (one-time, reconnect) | `skills/ca-sync-setup/SKILL.md` |
| Run/explain skill | `skills/ca-sync/SKILL.md` |
| `/ca-sync`, `/ca-sync-status` | `commands/` |
| Hooks: SessionStart, PostToolUse (Write/Edit) | `hooks/hooks.json` |
| Launcher (picks the script per OS, runs hooks in the background) | `scripts/ca-sync`, `scripts/ca-sync.cmd` |
| Windows client (PowerShell 5.1, DPAPI) | `scripts/ca-sync.ps1` |
| macOS client (bash 3.2, Keychain) | `scripts/ca-sync.sh` |
| Server the scripts talk to | `scripts/server-url` |
| Connector | `.mcp.json` |

**Release checklist:** bump `VERSION`, `.claude-plugin/plugin.json`, the root
`.claude-plugin/marketplace.json` and the two client versions (`ca-sync.ps1`,
`ca-sync.sh`), and add a `CHANGELOG.md` entry. `scripts/server-url` and `.mcp.json` here
point at the dev server for local work; publishing sets the real server per channel.

**Publishing:** everyone installs from the public repo
[selona-thinkaiwork/claude-plugins](https://github.com/selona-thinkaiwork/claude-plugins)
(`claude plugin marketplace add selona-thinkaiwork/claude-plugins`).
`.github/workflows/publish-plugins.yml` (with `.github/scripts/plugin_channel.py`) publishes
two plugins from this one folder:

| Branch | Plugin | Server | For |
|---|---|---|---|
| `main` | `context-accelerator-sync` | `api.thinkaiwork.com` | clients (production) |
| `develop` | `context-accelerator-sync-dev` | `dev-api.selona.ai` | testing on dev |

Both can be installed on one computer: each synced folder keeps its own server and device.

**Debugging:** `CA_SYNC_DEBUG=1` prints a stack trace on errors (Windows);
`CA_SYNC_FOREGROUND=1` runs hooks in the foreground. Logs: `<root>/.ca-sync/sync.log`.

**Server side:** `backend/app/services/sync_v4/` (planner, engine, remote, devices),
`backend/app/api/v1/sync_v4.py`. Needs `SYNC_V4_ENABLED=true` and the organisation's
`settings.sync_v4 = true`. Only usecases switched on for the company (its
`enabled_templates` view, set in Platform Admin) are synced; switching one off sends its
folder as `removed`, and devices stop syncing it without deleting anything.

**Use the plugin's connector.** Setup and sync go through this plugin's
`context-accelerator` connector. Don't use a separately added claude.ai connector for the
same server: it can be signed in as a different account and show other companies.

**Hourly task:** the Claude desktop app's scheduled task runs either in a Linux VM (folder
under `$HOME/mnt`) or directly on the computer (Git Bash on Windows). The setup skill
writes a prompt that handles both, plus an optional narrow `Bash(...)` allow rule for the
on-computer case, where auto mode can otherwise block the run.
