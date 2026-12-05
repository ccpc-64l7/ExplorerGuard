# ExplorerGuard

Keeps Windows Explorer from taking the desktop down when a folder window leaks handles or memory. Three scripts, meant to stay together. Logs are written next to the scripts and are not part of this repository.

## ExplorerGuard.ps1

Watchdog. Run it every few minutes from Task Scheduler. It restarts Explorer when the busiest `explorer.exe` is over 80,000 handles or over 2.5 GB of working set. It will not restart again for 5 minutes unless you pass `-Force`. It does not stop rclone, Docker, Jellyfin, or qBittorrent.

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\ExplorerGuard.ps1
```

## Apply-ExplorerLeakPatch.ps1

Needs an administrator PowerShell. It is safe to run more than once. It:

- Turns on `SeparateProcess`, so a folder window leak stays out of the desktop shell.
- Sets `NoRemoteRecursiveEvents` so network folders notify less aggressively. Mounts still work.
- Blocks the MEGA icon-overlay shell extensions and the Internet Download Manager overlay. Google Drive and Bitdefender are left alone.
- Makes sure `AutoRestartShell` is on, then restarts Explorer so the block list loads.

## Undo-ExplorerLeakPatch.ps1

Needs an administrator PowerShell. It turns `SeparateProcess` back off, removes `NoRemoteRecursiveEvents`, and removes those same shell-extension blocks.
