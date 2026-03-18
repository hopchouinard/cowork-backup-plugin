# cowork-backup-plugin

Cross-platform **Cowork session backup & restore**, packaged as a Claude Code skill and plugin.

## The problem

Cowork stores conversation history locally — it is NOT cloud-synced. App reset, reinstall, or drive failure = sessions gone.

## What this does

Detects your OS and installs the appropriate backup system:

| Platform | Backup script | Scheduler |
|----------|--------------|-----------|
| macOS | `backup-cowork-mac.sh` | LaunchAgent (WatchPaths + daily 11pm) |
| Linux | `backup-cowork-linux.sh` | systemd user timer (daily 11pm) |
| Windows | `backup-cowork-win.ps1` | Task Scheduler (daily + on login) |

Also installs a one-command interactive restore script for each platform.

## Install via plugin marketplace

```
/plugin marketplace add hopchouinard/patchoutech-plugins
/plugin install cowork-backup
```

## Session path reference

- **macOS:** `~/Library/Application Support/Claude/local-agent-mode-sessions/`
- **Windows:** `%APPDATA%\Claude\local-agent-mode-sessions\`
- **Linux:** `~/.config/Claude/local-agent-mode-sessions/` (auto-detects, falls back to `~/.local/share/Claude/`)
