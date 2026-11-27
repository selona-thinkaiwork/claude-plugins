# Context Accelerator Sync: changes

## 4.1.4

- Setup now uses only this plugin's own `context-accelerator` connector. If the Claude
  account also has another Context Accelerator connector (for example one added at
  claude.ai), Claude could pick its same-named tools. That connector may talk to another
  server or be signed in as another login, so setup failed with "This setup code is
  invalid or has expired" or showed the wrong companies.
- Setup explains how to sign in again in `/mcp` when the expected companies aren't listed,
  and mentions that any other Context Accelerator connector isn't used for sync.

## 4.1.3

- The hourly task prompt from setup now works when the Claude desktop app runs the task
  directly on the computer (Git Bash on Windows), not only in its Linux VM. The old prompt
  searched only `$HOME/mnt`, which doesn't exist on the computer, so the run failed with
  exit 127. Setup now fills in the real folder path as a fallback.
- Setup offers to add one narrow allow rule for the sync command to your Claude settings,
  so auto mode doesn't block the on-computer hourly run as a possibly destructive command.
- With the matching server update, usecases switched off for your company are no longer
  synced. A folder you already have stops syncing; its files stay on your computer and
  nothing is deleted on the platform.

## 4.1.2

- The hourly task in the Claude desktop app no longer needs permission to delete files.
  The app asked for it on every run, even with automatic approval on, so the hourly sync
  stopped until someone clicked Allow. The new task prompt asks only for folder access.
- Without delete permission, the sync still works: files are moved and overwritten (removed
  files still go to `.ca-sync/trash`), the run lock is emptied instead of deleted, and each
  run's working files live in the system temp folder. An empty lock counts as free on both
  Windows and macOS.
- The hash cache and folder list are saved by overwriting them in place, because moving a
  file in from the temp folder would delete the old one first.

## 4.1.1

- The scheduled task now finds the sync script when you connect the parent of your
  sync folder (for example `ContextAccelerator` instead of `ContextAccelerator/<company>`).
  The setup prompt looked only four folder levels deep and missed it.
- `sync.log` times are now in UTC, marked with `Z`. Runs from the Claude desktop app's
  virtual machine logged UTC and runs on the computer logged local time, so the log
  looked out of order.

## 4.1.0

The hourly sync now works from the Claude desktop app's scheduled tasks, on Windows and
macOS. Those tasks run in a Linux virtual machine that sees only the folders you connect,
so 4.0.0's hourly task couldn't find the script, the settings or the token.

- Setup puts a copy of the sync script and a separate scheduled-run token in the sync
  folder's hidden `.ca-sync` folder. Connecting the sync folder to the task is enough.
  The copy updates itself when the plugin does.
- The scheduled-run token syncs as this computer but can't create tokens. Revoke it on
  its own (`disable-scheduled`, or from the web app); disconnecting the computer revokes
  both. Unlike the computer's own token it's stored as a plain file in the folder,
  because the virtual machine can't read the Keychain or Windows' protected storage.
- `run --scan <dir>` syncs every sync folder found under a directory, using the same
  device details the computer wrote.
- Runs on the computer and in the virtual machine share one lock, so they never overlap.
- New setup steps for the scheduled task (connect the folder, require this computer,
  allow deletes, automatic approval).

## 4.0.0

A new sync that needs nothing but Claude and this plugin. No installer, no background
program of our own, no password stored on your computer.

- Every usecase of your company is a folder on your computer, and it works both ways:
  edit, add or delete files there and the platform follows; platform changes come down.
- Subfolders sync, and so do `context/`, `CLAUDE.md` and `.claude/settings.json`.
- Nothing is lost: if both sides changed a file you get both copies, deleted files go to
  a trash folder for 30 days, and large batches of deletes wait for approval.
- Syncs every hour through a Claude scheduled task, when a session starts, and right
  after Claude edits a file in the folder. `/ca-sync` syncs now.
- Files up to 250 MB.
