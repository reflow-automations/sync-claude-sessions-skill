---
name: sync-claude-sessions
description: >
  Sets up Syncthing to sync Claude Code Desktop conversation history between two Windows
  machines, so the user can access their full chat history from any computer.
  Use this skill whenever the user wants to sync Claude Code Desktop chats between
  computers, access their Claude desktop app sessions from multiple devices, set up
  cross-device Claude history, share Claude conversations between desktop and laptop,
  or asks why their Claude chats don't show up on another machine. Also trigger if the
  user mentions missing sessions, wanting cloud sync for Claude, or setting up Claude
  on a new PC while keeping old chats.
  Scope: Claude Code Desktop (the Claude desktop app) on Windows. The standalone
  Claude Code CLI uses a different on-disk format and is not covered by the merge script.
  This skill handles the full setup end-to-end: Syncthing installation, correct folder
  identification, UUID merge script, autostart, and device pairing.
---

# Sync Claude Code Desktop Sessions with Syncthing

This skill sets up [Syncthing](https://syncthing.net/) — a free, open-source, peer-to-peer
sync tool — to keep **Claude Code Desktop** (the Claude desktop app) conversation history
in sync across Windows machines. No cloud account needed; devices sync directly over the
local network (or remotely).

> **Scope:** This skill targets the Claude desktop app's session folder
> (`%APPDATA%\Claude\claude-code-sessions\`). The standalone **Claude Code CLI**
> (`claude` in terminal) stores conversations in `~/.claude\projects\` as `.jsonl` files —
> a different format. The Syncthing pairing steps work the same, but the merge script in
> Step 5 would need to be rewritten for CLI files. If the user is using the CLI, tell
> them this skill doesn't fully cover their setup and point them at the README's
> "Contributing" section.

---

## ⚠️ CRITICAL — Read this before you run any commands

**The Claude desktop app installs from the Microsoft Store and runs inside an MSIX
sandbox.** When you (Claude) execute PowerShell inside a Claude Code Desktop session,
file writes to `%LOCALAPPDATA%`, `%APPDATA%`, and similar user-profile paths are
**silently redirected** to a per-app sandbox folder:

```
C:\Users\<user>\AppData\Local\Packages\Claude_pzs8sxrjxfjjc\LocalCache\...
```

If you blindly run the install commands from inside a Claude Code Desktop session, this
happens:

1. Syncthing extracts to the sandbox path, not `%LOCALAPPDATA%\Syncthing\`
2. The startup shortcut you create points to the sandbox `syncthing.exe`
3. On the next Windows login, Windows starts the **sandbox** Syncthing — empty config,
   new Device ID, no folders, not paired with anything
4. The user sees the web UI on `localhost:8384` looking blank and confused

**How to avoid this — pick one:**

- **Best:** tell the user to run the PowerShell commands themselves in a regular
  PowerShell window outside Claude Code Desktop (Win+R → `powershell`). This bypasses
  the sandbox entirely.
- **If running inside Claude Code Desktop:** use **hardcoded absolute paths**
  (`C:\Users\<user>\AppData\Local\Syncthing\syncthing.exe`) for everything — never
  `$env:LOCALAPPDATA` or `%LOCALAPPDATA%`. After creating any startup shortcut, **read
  it back** and verify `TargetPath` doesn't contain `\Packages\Claude_`. If it does,
  rewrite the shortcut with the hardcoded real path.

**Verification step (always do this after install):**

```powershell
$realPath = "C:\Users\$env:USERNAME\AppData\Local\Syncthing\syncthing.exe"
$lnk = "C:\Users\$env:USERNAME\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup\Syncthing.lnk"
$sc = (New-Object -ComObject WScript.Shell).CreateShortcut($lnk)
if ($sc.TargetPath -ne $realPath) {
    Write-Host "❌ Shortcut points to: $($sc.TargetPath)"
    Write-Host "   Rewriting to: $realPath"
    $sc.TargetPath = $realPath
    $sc.Save()
} else {
    Write-Host "✅ Startup shortcut targets the real Syncthing"
}
```

Run this same check for `MergeClaudeSessions.lnk`. If either shortcut still has a
`Packages\Claude_*` path in `TargetPath`, the user's auto-start is broken even though
the shortcut "exists."

---

## What gets synced

The Claude desktop app stores Claude Code sessions in:

```
%APPDATA%\Claude\claude-code-sessions\
```

This is what the skill syncs. Do **not** sync the parent `%APPDATA%\Claude\` folder —
it also contains browser cache, GPU cache, and IndexedDB (gigabytes of data that
shouldn't be replicated).

The separate CLI folder (`%USERPROFILE%\.claude\projects\`) is out of scope for this
skill.

> **UUID folders:** Inside `claude-code-sessions` is an account UUID folder, and inside
> that is one or more workspace UUID folders. Each machine has its own workspace UUID.
> After sync, both UUIDs will coexist — the merge script (Step 4) handles combining them.

---

## Step 1 — Install Syncthing on both machines

Run this on **each machine** separately.

```powershell
# 1. Create install directory
$dest = "$env:LOCALAPPDATA\Syncthing"
New-Item -ItemType Directory -Force -Path $dest | Out-Null

# 2. Download latest release
$release = Invoke-RestMethod "https://api.github.com/repos/syncthing/syncthing/releases/latest"
$asset = $release.assets | Where-Object { $_.name -match "windows-amd64.*\.zip$" } | Select-Object -First 1
$zipPath = "$env:TEMP\syncthing.zip"
Invoke-WebRequest -Uri $asset.browser_download_url -OutFile $zipPath -UseBasicParsing

# 3. Extract (using .NET directly — most reliable on Windows PowerShell 5.1)
Add-Type -AssemblyName System.IO.Compression
Add-Type -AssemblyName System.IO.Compression.FileSystem
$zipStream = [System.IO.File]::OpenRead($zipPath)
$zip = New-Object System.IO.Compression.ZipArchive($zipStream, [System.IO.Compression.ZipArchiveMode]::Read)
$prefix = ($zip.Entries[0].FullName -split '/')[0] + '/'
foreach ($entry in $zip.Entries) {
    if ($entry.Name -eq '') { continue }
    $rel = $entry.FullName.Substring($prefix.Length)
    $out = Join-Path $dest $rel
    $dir = [System.IO.Path]::GetDirectoryName($out)
    if (-not (Test-Path $dir)) { New-Item -ItemType Directory -Force -Path $dir | Out-Null }
    $es = $entry.Open(); $fs = [System.IO.File]::Create($out)
    $es.CopyTo($fs); $fs.Flush(); $fs.Close(); $es.Close()
}
$zip.Dispose(); $zipStream.Dispose()
Write-Host "Syncthing extracted to $dest"

# 4. Start Syncthing (generates config + starts web UI at localhost:8384)
Start-Process -FilePath "$dest\syncthing.exe" -ArgumentList "--no-browser" -WindowStyle Hidden
Start-Sleep -Seconds 10
Write-Host "Syncthing running. Web UI: http://localhost:8384"
```

> **Note:** If `Invoke-WebRequest` is slow or fails, download the zip manually from
> https://github.com/syncthing/syncthing/releases/latest — look for
> `syncthing-windows-amd64-vX.X.X.zip` — and place it at `%TEMP%\syncthing.zip`,
> then run steps 3 and 4 only.

---

## Step 2 — Add Syncthing to Windows startup

Run on **each machine**. Note the use of **hardcoded absolute paths** — this is the
safest approach when the script might be running inside Claude Code Desktop's sandbox
(see the warning at the top of this skill).

```powershell
# Hardcoded paths to avoid sandbox redirection
$user = $env:USERNAME
$stExe        = "C:\Users\$user\AppData\Local\Syncthing\syncthing.exe"
$shortcutPath = "C:\Users\$user\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup\Syncthing.lnk"

$wsh = New-Object -ComObject WScript.Shell
$sc  = $wsh.CreateShortcut($shortcutPath)
$sc.TargetPath = $stExe
$sc.Arguments  = "--no-browser"
$sc.WorkingDirectory = "C:\Users\$user\AppData\Local\Syncthing"
$sc.WindowStyle = 7   # minimized
$sc.Description = "Syncthing file synchronization"
$sc.Save()

# CRITICAL: verify the shortcut didn't get sandbox-redirected
$check = $wsh.CreateShortcut($shortcutPath)
if ($check.TargetPath -like "*\Packages\Claude_*") {
    Write-Host "❌ Shortcut was redirected into the Claude sandbox!"
    Write-Host "   Current target: $($check.TargetPath)"
    Write-Host "   Run this script from a regular PowerShell window (Win+R -> powershell)"
    Write-Host "   instead of from inside Claude Code Desktop."
} else {
    Write-Host "✅ Autostart configured: $shortcutPath"
    Write-Host "   Target: $($check.TargetPath)"
}
```

---

## Step 3 — Get Device IDs and pair the machines

### Get this machine's Device ID

```powershell
# Option A: from the config file (works even if web UI is loading)
$config = [xml]([System.IO.File]::ReadAllText("$env:LOCALAPPDATA\Syncthing\config.xml"))
Write-Host "Device ID: $($config.configuration.device.id)"

# Option B: from the web API (once UI is up)
$apiKey = $config.configuration.gui.apikey
$id = (Invoke-WebRequest "http://localhost:8384/rest/system/status" `
        -Headers @{"X-API-Key"=$apiKey} -UseBasicParsing | ConvertFrom-Json).myID
Write-Host "Device ID (confirmed): $id"
```

### Pair the devices

1. Note the Device ID from **Machine A** (e.g. the laptop)
2. Open **http://localhost:8384** on **Machine B** (the desktop)
3. Click **"Add Remote Device"** → paste Machine A's Device ID → Save
4. On Machine A's web UI, accept the incoming connection request from Machine B

---

## Step 4 — Add the shared folder in Syncthing

Do this on **one machine** (e.g. the laptop), then accept on the other.

1. Open **http://localhost:8384**
2. Click **"Add Folder"**
3. Set:
   - **Folder Label:** `Claude Sessions`
   - **Folder Path:** `C:\Users\<username>\AppData\Roaming\Claude\claude-code-sessions`
     *(replace `<username>` with the actual Windows username — same on both machines if
     usernames match; adjust if they differ)*
4. Under **"Sharing"** tab: check the other device
5. Click **Save** → accept the folder on the other machine's web UI

> **Important:** The folder path must point to `claude-code-sessions`, **not** the
> `Claude` parent folder. Syncing the parent would also sync browser cache and GPU cache
> (gigabytes of unnecessary data).

---

## Step 5 — Create the UUID merge script

Because each machine generates its own workspace UUID subfolder inside the account UUID
folder, sessions from Machine A won't appear in Machine B's workspace by default.
This script runs at login and copies any new session files into the active workspace.

Save as `%LOCALAPPDATA%\Syncthing\merge-claude-sessions.ps1`:

```powershell
# merge-claude-sessions.ps1
# Merges session files from all workspace UUID folders into the most-recently-used one.
# Run at login via the Startup folder shortcut (Step 6).

$sessionsRoot = "$env:APPDATA\Claude\claude-code-sessions"

# Find the account folder (one level down from sessionsRoot)
$accountFolder = Get-ChildItem $sessionsRoot -Directory |
    Where-Object { $_.Name -notlike '.*' } |
    Select-Object -First 1
if (-not $accountFolder) { exit }

# Find all workspace folders inside the account folder
$workspaceFolders = Get-ChildItem $accountFolder.FullName -Directory
if ($workspaceFolders.Count -lt 2) { exit }   # Nothing to merge yet

# The most recently written workspace is "this machine's active workspace"
$current = $workspaceFolders | Sort-Object LastWriteTime -Descending | Select-Object -First 1

foreach ($folder in $workspaceFolders) {
    if ($folder.FullName -eq $current.FullName) { continue }
    foreach ($file in (Get-ChildItem $folder.FullName -Filter "local_*.json")) {
        $dest = Join-Path $current.FullName $file.Name
        if (-not (Test-Path $dest)) {
            Copy-Item $file.FullName $dest
        } elseif ($file.LastWriteTime -gt (Get-Item $dest).LastWriteTime) {
            Copy-Item $file.FullName $dest -Force
        }
    }
}
```

---

## Step 6 — Autostart the merge script at login

Same hardcoded-paths discipline as Step 2:

```powershell
$user = $env:USERNAME
$scriptPath   = "C:\Users\$user\AppData\Local\Syncthing\merge-claude-sessions.ps1"
$shortcutPath = "C:\Users\$user\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup\MergeClaudeSessions.lnk"

$wsh = New-Object -ComObject WScript.Shell
$sc  = $wsh.CreateShortcut($shortcutPath)
$sc.TargetPath  = "C:\WINDOWS\System32\WindowsPowerShell\v1.0\powershell.exe"
$sc.Arguments   = "-WindowStyle Hidden -ExecutionPolicy Bypass -File `"$scriptPath`""
$sc.WindowStyle = 7
$sc.Description = "Merge Claude Code sessions from synced devices"
$sc.Save()

# Verify the merge script actually exists at the real path (not just inside the sandbox)
if (-not (Test-Path $scriptPath)) {
    Write-Host "❌ Merge script not found at $scriptPath"
    Write-Host "   The Step 5 file write was likely redirected into the Claude sandbox."
    Write-Host "   Re-run Step 5 from a regular PowerShell window."
} else {
    Write-Host "✅ Merge script autostart configured."
}

# Run once now (won't do anything until sync completes and a second UUID folder appears)
& powershell.exe -ExecutionPolicy Bypass -File $scriptPath
```

---

## Verification checklist

Run these after full setup on both machines:

```powershell
# 1. Syncthing running?
Get-Process syncthing -ErrorAction SilentlyContinue | Select-Object Id, CPU

# 2. Sessions folder exists?
Test-Path "$env:APPDATA\Claude\claude-code-sessions"

# 3. Startup shortcuts present?
Get-ChildItem "$env:APPDATA\Microsoft\Windows\Start Menu\Programs\Startup" | Select-Object Name

# 4. How many workspace UUID folders exist? (should be 2 after sync completes)
$root = "$env:APPDATA\Claude\claude-code-sessions"
$acct = Get-ChildItem $root -Directory | Where-Object { $_.Name -notlike '.*' } | Select-Object -First 1
Get-ChildItem $acct.FullName -Directory | Select-Object Name, LastWriteTime
```

---

## Troubleshooting

| Problem | Fix |
|---|---|
| Syncthing web UI not opening | Check if `syncthing.exe` is running: `Get-Process syncthing`. Firewall may block port 8384 — add an inbound rule for TCP 8384. |
| Devices can't find each other | Make sure both are on the same network. In Syncthing web UI → Actions → Settings → enable **Global Discovery** and **Relaying** for cross-network sync. |
| Sessions not appearing after sync | The merge script only runs at login. Run it manually: `& powershell -ExecutionPolicy Bypass -File "$env:LOCALAPPDATA\Syncthing\merge-claude-sessions.ps1"` |
| `Get-ChildItem` shows empty but files exist | Known PowerShell sandbox quirk — use `.NET` IO directly: `[System.IO.Directory]::GetFiles($path)` |
| Wrong sessions folder synced | Confirm path is `%APPDATA%\Claude\claude-code-sessions` (Roaming), **not** `%LOCALAPPDATA%\Claude` (Local). |
| Syncthing uses too much CPU | In the web UI, set a sync interval or exclude large subfolders like `blob_storage`. |
| Web UI shows empty config / wrong Device ID after a Windows restart | Your startup shortcut is launching the **sandbox** Syncthing, not the real one. Open the shortcut's properties (right-click `Syncthing.lnk` in `shell:startup` → Properties) and check the Target. If it contains `\Packages\Claude_*`, edit it to `C:\Users\<user>\AppData\Local\Syncthing\syncthing.exe`. Same for `MergeClaudeSessions.lnk`. |
| Two Syncthing processes running on different ports | One real, one sandbox. Stop both with `Get-Process syncthing \| Stop-Process -Force`, then start the real one explicitly: `Start-Process "C:\Users\<user>\AppData\Local\Syncthing\syncthing.exe" -ArgumentList "--no-browser"`. |

---

## File locations summary

| File | Path |
|---|---|
| Syncthing executable | `%LOCALAPPDATA%\Syncthing\syncthing.exe` |
| Syncthing config + Device ID | `%LOCALAPPDATA%\Syncthing\config.xml` |
| Merge script | `%LOCALAPPDATA%\Syncthing\merge-claude-sessions.ps1` |
| Sessions folder to sync | `%APPDATA%\Claude\claude-code-sessions\` |
| Startup shortcuts | `%APPDATA%\Microsoft\Windows\Start Menu\Programs\Startup\` |
| Syncthing web UI | http://localhost:8384 |
