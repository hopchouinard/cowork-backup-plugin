# Skill: cowork-backup

Set up automated backup and restore for Cowork conversation sessions on this machine.

---

## What this skill does

Cowork stores conversation history locally — it is NOT cloud-synced. If the app resets, reinstalls, or a drive fails, sessions are gone. This skill installs a backup system that:

- Incrementally backs up all Cowork sessions to a safe local folder
- Installs a scheduler so backups run automatically (daily + on change)
- Provides a one-command interactive restore

---

## Instructions for Claude

When this skill is invoked, execute the following steps in order. Do not skip steps. Do not improvise script content — use the verbatim templates provided below.

---

### STEP 1 — Detect the operating system

Run:
```bash
uname -s 2>/dev/null || echo "Windows"
```

- `Darwin` → macOS. Follow the **macOS** section below.
- `Linux` → Linux. Follow the **Linux** section below.
- Anything else → Windows. Follow the **Windows** section below.

---

### STEP 2 — Detect the user's home directory

Run:
```bash
echo $HOME
```

Store this value. You will substitute it for `{{HOME}}` in all templates below before writing any file.

---

### STEP 3 — Verify the Cowork session directory exists

**macOS:**
```bash
ls "$HOME/Library/Application Support/Claude/local-agent-mode-sessions/" 2>/dev/null && echo "found" || echo "not found"
```

**Linux:**
```bash
ls "$HOME/.config/Claude/local-agent-mode-sessions/" 2>/dev/null \
  || ls "$HOME/.local/share/Claude/local-agent-mode-sessions/" 2>/dev/null \
  && echo "found" || echo "not found"
```

**Windows:**
```powershell
Test-Path "$env:APPDATA\Claude\local-agent-mode-sessions"
```

If not found: tell the user to launch Cowork at least once to initialize the session directory, then re-run the skill.

---

### STEP 4 — Write scripts and install scheduler

Use the verbatim templates in the section matching the detected OS. Replace `{{HOME}}` with the actual home directory path detected in Step 2 before writing each file.

---

## macOS templates

### File 1 of 3 — Write to: `{{HOME}}/Claude Cowork/backups/backup-cowork-mac.sh`

```bash
#!/usr/bin/env bash
# ============================================================
# backup-cowork-mac.sh
# Mac-native Cowork session backup script.
# Runs OUTSIDE the VM (via LaunchAgent), with full Mac
# filesystem access. Incrementally copies all Cowork session
# folders into the workspace backup dir so Time Machine
# picks them up automatically.
# ============================================================

set -euo pipefail

SESSIONS_SRC="$HOME/Library/Application Support/Claude/local-agent-mode-sessions"
BACKUP_DEST="$HOME/Claude Cowork/backups/sessions/cowork-sessions"
LOG_FILE="$HOME/Claude Cowork/backups/backup.log"
TIMESTAMP=$(date +"%Y-%m-%d_%H-%M-%S")

log() { echo "[$TIMESTAMP] [mac] $*" | tee -a "$LOG_FILE"; }

log "=============================="
log "Mac backup started"

if [ ! -d "$SESSIONS_SRC" ]; then
    log "ERROR: Sessions dir not found — is Cowork installed? ($SESSIONS_SRC)"
    exit 1
fi

mkdir -p "$BACKUP_DEST"

copied=0
skipped=0

while IFS= read -r -d '' session_folder; do
    session_name=$(basename "$session_folder")
    dest="$BACKUP_DEST/$session_name"

    if [ -d "$dest" ]; then
        src_mod=$(stat -f %m "$session_folder" 2>/dev/null || echo 0)
        dest_mod=$(stat -f %m "$dest" 2>/dev/null || echo 0)
        if [ "$src_mod" -le "$dest_mod" ]; then
            skipped=$((skipped + 1))
            continue
        fi
    fi

    rsync -a --delete "$session_folder/" "$dest/"
    copied=$((copied + 1))
done < <(find "$SESSIONS_SRC" -mindepth 3 -maxdepth 3 -type d -name "local_*" -print0)

log "Sessions: $copied backed up, $skipped already current"
log "Backup complete"
log "=============================="
```

### File 2 of 3 — Write to: `{{HOME}}/Claude Cowork/backups/restore-cowork-session.sh`

```bash
#!/usr/bin/env bash
# ============================================================
# restore-cowork-session.sh
# One-command Cowork session restore.
# Usage:
#   bash restore-cowork-session.sh
#   bash restore-cowork-session.sh 2026-03-16
# ============================================================

BACKUP_DIR="$HOME/Claude Cowork/backups/sessions/cowork-sessions"
SESSIONS_DIR="$HOME/Library/Application Support/Claude/local-agent-mode-sessions"
DATE_FILTER="${1:-}"

echo ""
echo "╔══════════════════════════════════════════════╗"
echo "║       Cowork Session Restore                 ║"
echo "╚══════════════════════════════════════════════╝"
echo ""

if [ ! -d "$BACKUP_DIR" ]; then
    echo "ERROR: No backups found at $BACKUP_DIR"
    echo "Run backup-cowork-mac.sh first."
    exit 1
fi

sessions=()
labels=()

while IFS= read -r -d '' session_dir; do
    mod_date=$(stat -f "%Sm" -t "%Y-%m-%d %H:%M" "$session_dir" 2>/dev/null || echo "unknown")

    if [ -n "$DATE_FILTER" ] && [[ "$mod_date" != "$DATE_FILTER"* ]]; then
        continue
    fi

    session_name=$(basename "$session_dir")

    title=$(find "$session_dir" -name "*.jsonl" -not -name "audit.jsonl" 2>/dev/null \
        | head -1 \
        | xargs grep -m1 '"role":"user"' 2>/dev/null \
        | python3 -c "import sys,json; d=json.loads(sys.stdin.read()); c=d.get('message',{}).get('content',''); print((c[0].get('text','') if isinstance(c,list) else c)[:60])" 2>/dev/null \
        || echo "(title unavailable)")

    sessions+=("$session_dir")
    labels+=("$mod_date — $title")
done < <(find "$BACKUP_DIR" -maxdepth 1 -type d -name "local_*" -print0 | sort -z -r)

if [ ${#sessions[@]} -eq 0 ]; then
    echo "No backed-up sessions found${DATE_FILTER:+ matching '$DATE_FILTER'}."
    exit 1
fi

echo "Backed-up sessions (newest first):"
echo ""
for i in "${!sessions[@]}"; do
    printf "  [%d] %s\n" "$((i+1))" "${labels[$i]}"
    printf "       %s\n" "$(basename "${sessions[$i]}")"
    echo ""
done

read -rp "Enter number to restore (or q to quit): " choice
[[ "$choice" == "q" || -z "$choice" ]] && exit 0

if ! [[ "$choice" =~ ^[0-9]+$ ]] || [ "$choice" -lt 1 ] || [ "$choice" -gt "${#sessions[@]}" ]; then
    echo "Invalid selection."
    exit 1
fi

selected="${sessions[$((choice-1))]}"
session_name=$(basename "$selected")

target_parent=$(find "$SESSIONS_DIR" -mindepth 2 -maxdepth 2 -type d 2>/dev/null | head -1)

if [ -z "$target_parent" ]; then
    echo "ERROR: Cannot find active sessions directory under $SESSIONS_DIR"
    exit 1
fi

dest="$target_parent/$session_name"

echo ""
echo "Restoring:  $session_name"
echo "From:       $selected"
echo "To:         $dest"
echo ""

if [ -d "$dest" ]; then
    echo "⚠️  A session with this ID already exists at the destination."
    read -rp "Overwrite it? (y/n): " overwrite
    [[ "$overwrite" != "y" ]] && echo "Aborted." && exit 0
fi

rsync -a "$selected/" "$dest/"

echo ""
echo "✅ Restored successfully."
echo "   Quit and relaunch Cowork to see the session in your history."
echo ""
```

### File 3 of 3 — Write to: `{{HOME}}/Library/LaunchAgents/com.patchou.cowork-backup.plist`

**Important:** Replace `{{HOME}}` with the actual absolute home path (e.g. `/Users/jane`) — NOT `$HOME` — because launchd does not expand shell variables.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>com.patchou.cowork-backup</string>

    <key>ProgramArguments</key>
    <array>
        <string>/bin/bash</string>
        <string>{{HOME}}/Claude Cowork/backups/backup-cowork-mac.sh</string>
    </array>

    <key>StartCalendarInterval</key>
    <dict>
        <key>Hour</key>
        <integer>23</integer>
        <key>Minute</key>
        <integer>0</integer>
    </dict>

    <key>WatchPaths</key>
    <array>
        <string>{{HOME}}/Library/Application Support/Claude/local-agent-mode-sessions</string>
    </array>

    <key>ThrottleInterval</key>
    <integer>300</integer>

    <key>RunAtLoad</key>
    <false/>

    <key>StandardOutPath</key>
    <string>{{HOME}}/Claude Cowork/backups/launchagent.log</string>
    <key>StandardErrorPath</key>
    <string>{{HOME}}/Claude Cowork/backups/launchagent-error.log</string>
</dict>
</plist>
```

### macOS install commands (run after writing all 3 files)

```bash
chmod +x "$HOME/Claude Cowork/backups/backup-cowork-mac.sh"
chmod +x "$HOME/Claude Cowork/backups/restore-cowork-session.sh"
launchctl load "$HOME/Library/LaunchAgents/com.patchou.cowork-backup.plist"
bash "$HOME/Claude Cowork/backups/backup-cowork-mac.sh"
```

---

## Linux templates

### File 1 of 4 — Write to: `{{HOME}}/Claude Cowork/backups/backup-cowork-linux.sh`

```bash
#!/usr/bin/env bash
# ============================================================
# backup-cowork-linux.sh
# Linux Cowork session backup script.
# Probes XDG_CONFIG_HOME first, falls back to XDG_DATA_HOME.
# ============================================================

set -euo pipefail

XDG_CONFIG="${XDG_CONFIG_HOME:-$HOME/.config}"
XDG_DATA="${XDG_DATA_HOME:-$HOME/.local/share}"
CONFIG_PATH="$XDG_CONFIG/Claude/local-agent-mode-sessions"
DATA_PATH="$XDG_DATA/Claude/local-agent-mode-sessions"

if [ -d "$CONFIG_PATH" ]; then
    SESSIONS_SRC="$CONFIG_PATH"
elif [ -d "$DATA_PATH" ]; then
    SESSIONS_SRC="$DATA_PATH"
else
    echo "[$(date +"%Y-%m-%d_%H-%M-%S")] [linux] WARNING: Could not find Cowork session directory."
    echo "  Tried: $CONFIG_PATH"
    echo "  Tried: $DATA_PATH"
    exit 1
fi

BACKUP_DEST="$HOME/Claude Cowork/backups/sessions/cowork-sessions"
LOG_FILE="$HOME/Claude Cowork/backups/backup.log"
TIMESTAMP=$(date +"%Y-%m-%d_%H-%M-%S")

log() { echo "[$TIMESTAMP] [linux] $*" | tee -a "$LOG_FILE"; }

log "=============================="
log "Linux backup started"
log "Source: $SESSIONS_SRC"

mkdir -p "$BACKUP_DEST"

copied=0
skipped=0

while IFS= read -r -d '' session_folder; do
    session_name=$(basename "$session_folder")
    dest="$BACKUP_DEST/$session_name"

    if [ -d "$dest" ]; then
        src_mod=$(stat -c %Y "$session_folder" 2>/dev/null || echo 0)
        dest_mod=$(stat -c %Y "$dest" 2>/dev/null || echo 0)
        if [ "$src_mod" -le "$dest_mod" ]; then
            skipped=$((skipped + 1))
            continue
        fi
    fi

    rsync -a --delete "$session_folder/" "$dest/"
    copied=$((copied + 1))
done < <(find "$SESSIONS_SRC" -mindepth 3 -maxdepth 3 -type d -name "local_*" -print0)

log "Sessions: $copied backed up, $skipped already current"
log "Backup complete"
log "=============================="
```

### File 2 of 4 — Write to: `{{HOME}}/Claude Cowork/backups/restore-cowork-linux.sh`

```bash
#!/usr/bin/env bash
# ============================================================
# restore-cowork-linux.sh
# One-command Cowork session restore for Linux.
# Usage:
#   bash restore-cowork-linux.sh
#   bash restore-cowork-linux.sh 2026-03-16
# ============================================================

BACKUP_DIR="$HOME/Claude Cowork/backups/sessions/cowork-sessions"

XDG_CONFIG="${XDG_CONFIG_HOME:-$HOME/.config}"
XDG_DATA="${XDG_DATA_HOME:-$HOME/.local/share}"
CONFIG_PATH="$XDG_CONFIG/Claude/local-agent-mode-sessions"
DATA_PATH="$XDG_DATA/Claude/local-agent-mode-sessions"

if [ -d "$CONFIG_PATH" ]; then
    SESSIONS_DIR="$CONFIG_PATH"
elif [ -d "$DATA_PATH" ]; then
    SESSIONS_DIR="$DATA_PATH"
else
    SESSIONS_DIR="$CONFIG_PATH"
fi

DATE_FILTER="${1:-}"

echo ""
echo "╔══════════════════════════════════════════════╗"
echo "║       Cowork Session Restore (Linux)         ║"
echo "╚══════════════════════════════════════════════╝"
echo ""

if [ ! -d "$BACKUP_DIR" ]; then
    echo "ERROR: No backups found at $BACKUP_DIR"
    echo "Run backup-cowork-linux.sh first."
    exit 1
fi

sessions=()
labels=()

while IFS= read -r -d '' session_dir; do
    mod_date=$(stat -c "%y" "$session_dir" 2>/dev/null | cut -c1-16 || echo "unknown")

    if [ -n "$DATE_FILTER" ] && [[ "$mod_date" != "$DATE_FILTER"* ]]; then
        continue
    fi

    session_name=$(basename "$session_dir")

    title=$(find "$session_dir" -name "*.jsonl" -not -name "audit.jsonl" 2>/dev/null \
        | head -1 \
        | xargs grep -m1 '"role":"user"' 2>/dev/null \
        | python3 -c "import sys,json; d=json.loads(sys.stdin.read()); c=d.get('message',{}).get('content',''); print((c[0].get('text','') if isinstance(c,list) else c)[:60])" 2>/dev/null \
        || echo "(title unavailable)")

    sessions+=("$session_dir")
    labels+=("$mod_date — $title")
done < <(find "$BACKUP_DIR" -maxdepth 1 -type d -name "local_*" -print0 | sort -z -r)

if [ ${#sessions[@]} -eq 0 ]; then
    echo "No backed-up sessions found${DATE_FILTER:+ matching '$DATE_FILTER'}."
    exit 1
fi

echo "Backed-up sessions (newest first):"
echo ""
for i in "${!sessions[@]}"; do
    printf "  [%d] %s\n" "$((i+1))" "${labels[$i]}"
    printf "       %s\n" "$(basename "${sessions[$i]}")"
    echo ""
done

read -rp "Enter number to restore (or q to quit): " choice
[[ "$choice" == "q" || -z "$choice" ]] && exit 0

if ! [[ "$choice" =~ ^[0-9]+$ ]] || [ "$choice" -lt 1 ] || [ "$choice" -gt "${#sessions[@]}" ]; then
    echo "Invalid selection."
    exit 1
fi

selected="${sessions[$((choice-1))]}"
session_name=$(basename "$selected")

target_parent=$(find "$SESSIONS_DIR" -mindepth 2 -maxdepth 2 -type d 2>/dev/null | head -1)

if [ -z "$target_parent" ]; then
    echo "ERROR: Cannot find active sessions directory under $SESSIONS_DIR"
    exit 1
fi

dest="$target_parent/$session_name"

echo ""
echo "Restoring:  $session_name"
echo "From:       $selected"
echo "To:         $dest"
echo ""

if [ -d "$dest" ]; then
    echo "⚠️  A session with this ID already exists at the destination."
    read -rp "Overwrite it? (y/n): " overwrite
    [[ "$overwrite" != "y" ]] && echo "Aborted." && exit 0
fi

rsync -a "$selected/" "$dest/"

echo ""
echo "✅ Restored successfully."
echo "   Quit and relaunch Cowork to see the session in your history."
echo ""
```

### File 3 of 4 — Write to: `{{HOME}}/.config/systemd/user/cowork-backup.service`

```ini
[Unit]
Description=Cowork Session Backup
After=network.target

[Service]
Type=oneshot
ExecStart=%h/Claude Cowork/backups/backup-cowork-linux.sh
StandardOutput=append:%h/Claude Cowork/backups/backup.log
StandardError=append:%h/Claude Cowork/backups/backup.log
```

### File 4 of 4 — Write to: `{{HOME}}/.config/systemd/user/cowork-backup.timer`

```ini
[Unit]
Description=Cowork Session Backup — daily at 23:00
Requires=cowork-backup.service

[Timer]
OnCalendar=*-*-* 23:00:00
Persistent=true

[Install]
WantedBy=timers.target
```

### Linux install commands (run after writing all 4 files)

```bash
mkdir -p "$HOME/.config/systemd/user"
chmod +x "$HOME/Claude Cowork/backups/backup-cowork-linux.sh"
chmod +x "$HOME/Claude Cowork/backups/restore-cowork-linux.sh"
systemctl --user daemon-reload
systemctl --user enable --now cowork-backup.timer
bash "$HOME/Claude Cowork/backups/backup-cowork-linux.sh"
```

---

## Windows templates

All Windows files are PowerShell scripts. Write them using the Write tool or by running a PowerShell here-string. Replace `{{HOME}}` with `$env:USERPROFILE` expanded at write time.

### File 1 of 3 — Write to: `{{HOME}}\Claude Cowork\backups\backup-cowork-win.ps1`

```powershell
# ============================================================
# backup-cowork-win.ps1
# Windows Cowork session backup script.
# ============================================================

Set-StrictMode -Version Latest
$ErrorActionPreference = "Stop"

$SessionsSrc = Join-Path $env:APPDATA "Claude\local-agent-mode-sessions"
$BackupDest  = Join-Path $env:USERPROFILE "Claude Cowork\backups\sessions\cowork-sessions"
$LogFile     = Join-Path $env:USERPROFILE "Claude Cowork\backups\backup.log"
$Timestamp   = Get-Date -Format "yyyy-MM-dd_HH-mm-ss"

function Write-Log {
    param([string]$Message)
    $line = "[$Timestamp] [windows] $Message"
    Add-Content -Path $LogFile -Value $line
    Write-Host $line
}

Write-Log "=============================="
Write-Log "Windows backup started"

if (-not (Test-Path $SessionsSrc)) {
    Write-Log "ERROR: Sessions dir not found — is Cowork installed? ($SessionsSrc)"
    exit 1
}

New-Item -ItemType Directory -Force -Path $BackupDest | Out-Null

$copied  = 0
$skipped = 0

Get-ChildItem -Path $SessionsSrc -Depth 3 -Directory -Filter "local_*" | ForEach-Object {
    $sessionFolder = $_.FullName
    $sessionName   = $_.Name
    $dest          = Join-Path $BackupDest $sessionName

    if (Test-Path $dest) {
        $srcMod  = (Get-Item $sessionFolder).LastWriteTimeUtc
        $destMod = (Get-Item $dest).LastWriteTimeUtc
        if ($srcMod -le $destMod) {
            $skipped++
            return
        }
    }

    $null = robocopy $sessionFolder $dest /E /PURGE /NJH /NJS /NFL /NDL
    $copied++
}

Write-Log "Sessions: $copied backed up, $skipped already current"
Write-Log "Backup complete"
Write-Log "=============================="
```

### File 2 of 3 — Write to: `{{HOME}}\Claude Cowork\backups\restore-cowork-win.ps1`

```powershell
# ============================================================
# restore-cowork-win.ps1
# One-command Cowork session restore for Windows.
# Usage:
#   .\restore-cowork-win.ps1
#   .\restore-cowork-win.ps1 -DateFilter "2026-03-16"
# ============================================================

param(
    [string]$DateFilter = ""
)

$BackupDir   = Join-Path $env:USERPROFILE "Claude Cowork\backups\sessions\cowork-sessions"
$SessionsDir = Join-Path $env:APPDATA "Claude\local-agent-mode-sessions"

Write-Host ""
Write-Host "╔══════════════════════════════════════════════╗"
Write-Host "║       Cowork Session Restore (Windows)       ║"
Write-Host "╚══════════════════════════════════════════════╝"
Write-Host ""

if (-not (Test-Path $BackupDir)) {
    Write-Host "ERROR: No backups found at $BackupDir"
    Write-Host "Run backup-cowork-win.ps1 first."
    exit 1
}

$sessions = @()
$labels   = @()

Get-ChildItem -Path $BackupDir -Directory -Filter "local_*" |
    Sort-Object LastWriteTime -Descending |
    ForEach-Object {
        $sessionDir  = $_.FullName
        $sessionName = $_.Name
        $modDate     = $_.LastWriteTime.ToString("yyyy-MM-dd HH:mm")

        if ($DateFilter -ne "" -and -not $modDate.StartsWith($DateFilter)) { return }

        $jsonlFile = Get-ChildItem -Path $sessionDir -Recurse -Filter "*.jsonl" |
            Where-Object { $_.Name -ne "audit.jsonl" } |
            Select-Object -First 1

        $title = "(title unavailable)"
        if ($jsonlFile) {
            try {
                $firstUserLine = Get-Content $jsonlFile.FullName |
                    Where-Object { $_ -match '"role"\s*:\s*"user"' } |
                    Select-Object -First 1
                if ($firstUserLine) {
                    $parsed  = $firstUserLine | ConvertFrom-Json
                    $content = $parsed.message.content
                    if ($content -is [array]) {
                        $title = ($content[0].text ?? "(title unavailable)").Substring(0, [Math]::Min(60, ($content[0].text ?? "").Length))
                    } elseif ($content -is [string]) {
                        $title = $content.Substring(0, [Math]::Min(60, $content.Length))
                    }
                }
            } catch { $title = "(title unavailable)" }
        }

        $sessions += $sessionDir
        $labels   += "$modDate — $title"
    }

if ($sessions.Count -eq 0) {
    $filterMsg = if ($DateFilter) { " matching '$DateFilter'" } else { "" }
    Write-Host "No backed-up sessions found$filterMsg."
    exit 1
}

Write-Host "Backed-up sessions (newest first):"
Write-Host ""
for ($i = 0; $i -lt $sessions.Count; $i++) {
    Write-Host "  [$($i+1)] $($labels[$i])"
    Write-Host "       $(Split-Path $sessions[$i] -Leaf)"
    Write-Host ""
}

$choice = Read-Host "Enter number to restore (or q to quit)"
if ($choice -eq "q" -or $choice -eq "") { exit 0 }

if (-not ($choice -match '^\d+$') -or [int]$choice -lt 1 -or [int]$choice -gt $sessions.Count) {
    Write-Host "Invalid selection."
    exit 1
}

$selected    = $sessions[[int]$choice - 1]
$sessionName = Split-Path $selected -Leaf

$targetParent = Get-ChildItem -Path $SessionsDir -Depth 2 -Directory -ErrorAction SilentlyContinue |
    Select-Object -First 1

if (-not $targetParent) {
    Write-Host "ERROR: Cannot find active sessions directory under $SessionsDir"
    exit 1
}

$dest = Join-Path $targetParent.FullName $sessionName

Write-Host ""
Write-Host "Restoring:  $sessionName"
Write-Host "From:       $selected"
Write-Host "To:         $dest"
Write-Host ""

if (Test-Path $dest) {
    Write-Host "⚠️  A session with this ID already exists at the destination."
    $overwrite = Read-Host "Overwrite it? (y/n)"
    if ($overwrite -ne "y") { Write-Host "Aborted."; exit 0 }
}

$null = robocopy $selected $dest /E /NJH /NJS /NFL /NDL

Write-Host ""
Write-Host "✅ Restored successfully."
Write-Host "   Quit and relaunch Cowork to see the session in your history."
Write-Host ""
```

### File 3 of 3 — Write to: `{{HOME}}\Claude Cowork\backups\cowork-backup-task.xml`

```xml
<?xml version="1.0" encoding="UTF-16"?>
<Task version="1.2" xmlns="http://schemas.microsoft.com/windows/2004/02/mit/task">
  <RegistrationInfo>
    <Description>Backup Cowork conversation sessions daily and on login.</Description>
    <Author>Patchoutech</Author>
  </RegistrationInfo>
  <Triggers>
    <CalendarTrigger>
      <StartBoundary>2026-01-01T23:00:00</StartBoundary>
      <Enabled>true</Enabled>
      <ScheduleByDay>
        <DaysInterval>1</DaysInterval>
      </ScheduleByDay>
    </CalendarTrigger>
    <LogonTrigger>
      <Enabled>true</Enabled>
      <Delay>PT2M</Delay>
    </LogonTrigger>
  </Triggers>
  <Principals>
    <Principal id="Author">
      <LogonType>InteractiveToken</LogonType>
      <RunLevel>LeastPrivilege</RunLevel>
    </Principal>
  </Principals>
  <Settings>
    <MultipleInstancesPolicy>IgnoreNew</MultipleInstancesPolicy>
    <DisallowStartIfOnBatteries>false</DisallowStartIfOnBatteries>
    <StopIfGoingOnBatteries>false</StopIfGoingOnBatteries>
    <ExecutionTimeLimit>PT10M</ExecutionTimeLimit>
  </Settings>
  <Actions Context="Author">
    <Exec>
      <Command>powershell.exe</Command>
      <Arguments>-NonInteractive -WindowStyle Hidden -ExecutionPolicy Bypass -File "{{HOME}}\Claude Cowork\backups\backup-cowork-win.ps1"</Arguments>
    </Exec>
  </Actions>
</Task>
```

### Windows install commands (run after writing all 3 files)

```powershell
Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned
& "$env:USERPROFILE\Claude Cowork\backups\backup-cowork-win.ps1"
schtasks /Create /XML "$env:USERPROFILE\Claude Cowork\backups\cowork-backup-task.xml" /TN "CoworkBackup"
```

---

### STEP 5 — Report to user

After the initial backup completes, tell the user:
- How many sessions were backed up
- Where the backups are stored (`~/Claude Cowork/backups/sessions/cowork-sessions/`)
- What scheduler was installed and when it runs
- How to restore: run the restore script for their platform

---

## Restore only

If the user already has the backup system installed and just wants to restore a session:

**macOS:** `bash "$HOME/Claude Cowork/backups/restore-cowork-session.sh"`
**Linux:** `bash "$HOME/Claude Cowork/backups/restore-cowork-linux.sh"`
**Windows:** `& "$env:USERPROFILE\Claude Cowork\backups\restore-cowork-win.ps1"`

---

## Troubleshooting

| Issue | Fix |
|-------|-----|
| "Sessions dir not found" | Launch Cowork at least once, then retry |
| Linux path probe fails | Check both `~/.config/Claude/` and `~/.local/share/Claude/` manually |
| No sessions listed in restore | Check `backup.log` for errors |
| macOS LaunchAgent not firing | `launchctl list \| grep patchou` |
| Linux timer not running | `systemctl --user status cowork-backup.timer` |
| Windows task not running | `schtasks /Query /TN "CoworkBackup" /FO LIST` |
