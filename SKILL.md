---
name: windows-c-drive-cleanup
description: "Use when C: drive is full or user asks to clean/free space on Windows. Scans for large files, migrates data to other drives via symlinks, cleans temp/cache, identifies orphaned installer patches."
version: 1.0.0
author: Hermes Agent
license: MIT
platforms: [windows]
metadata:
  hermes:
    tags: [windows, disk-cleanup, storage, migration, symlinks]
    related_skills: [windows-everything-search]
---

# Windows C: Drive Cleanup

## Overview

Systematic approach to reclaiming C: drive space on Windows. Combines scanning, data migration (to D:/E: drives with junction symlinks), cache cleanup, and orphaned patch removal. Proven to reclaim 100-200GB on typical workstations.

## When to Use

- C: drive usage > 85% or user reports "disk full"
- User asks to "clean C drive" or "free up space"
- Need to analyze what's consuming disk space on Windows

**Don't use for:** Server disk management, Linux/macOS cleanup (use `du`/`ncdu` directly), SSD TRIM optimization.

## Phase 1: Scan & Analyze

### Quick Triage (always start here)

```bash
df -h /c/          # Overall usage percentage
du -sh /c/Users/<user>/Downloads /c/Users/<user>/Desktop /c/Users/<user>/AppData/Local/Temp 2>/dev/null
```

### Find Large Files with Everything CLI

If Everything (voidtools) is installed, use `es.exe` for instant results:

```bash
/es.exe -n 30 -s "size-gt:500MB path:C:\Users\<user>"   # Large files in user dir
/es.exe -n 20 -s "size-gt:1GB"                            # System-wide large files
```

### Deep Scan via Python (when Everything unavailable)

Use `execute_code` with `os.walk` to scan directory trees. Limit depth to avoid timeouts:

```python
import os
results = []
for item in os.listdir(target_dir):
    item_path = os.path.join(target_dir, item)
    if os.path.isdir(item_path):
        total_size = 0
        for root, dirs, files in os.walk(item_path):
            for f in files:
                try: total_size += os.path.getsize(os.path.join(root, f))
                except: pass
            # CRITICAL: limit depth to avoid 120s timeout
            depth = root.count(os.sep) - item_path.count(os.sep)
            if depth > 2: dirs.clear()
        if total_size > 100*1024**2:
            results.append((total_size, item))
results.sort(reverse=True)
```

### Common Space Hogs (checklist)

| Category | Typical Size | Location |
|----------|-------------|----------|
| Docker/WSL VHDX | 20-100GB | `AppData/Local/Docker/wsl/` |
| Downloads folder | 5-50GB | `Users/<user>/Downloads/` |
| Windows Update cache | 5-80GB | `Windows\Installer\*.msp` |
| IDE extensions | 1-5GB each | `.vscode`, `.cursor`, `.trae`, `.qoder` |
| App caches | 0.5-5GB each | `AppData/Local/<app>`, `AppData/Roaming/<app>` |
| npm/pip/uv cache | 0.1-2GB | `AppData/Local/pip`, `AppData/Local/uv` |
| Temp files | 0.5-5GB | `AppData/Local/Temp/` |
| Updater residuals | 0.1-1GB each | `AppData/Local/*-updater/` |
| Recycle Bin | varies | `$Recycle.Bin` |

## Phase 2: Migrate to Another Drive

### Strategy: Move + Junction Symlink

Windows junction symlinks are transparent to applications. Move data to D:/E: drive, create junction pointing from original location.

### Step-by-step

```powershell
# 1. Create target directory
mkdir E:\UserData\<dirname>

# 2. Move data (PowerShell is faster than bash mv for large dirs)
#    For Docker/WSL: MUST stop services first
Move-Item "C:\Users\<user>\AppData\Local\Docker" "E:\UserData\Docker"

# 3. Create junction symlink
cmd /c mklink /J "C:\Users\<user>\AppData\Local\Docker" "E:\UserData\Docker"

# 4. Verify
dir "C:\Users\<user>\AppData\Local\Docker"   # Should show junction target
```

### Key Rules

- **Docker/WSL**: Must `taskkill /F /IM "Docker Desktop.exe"` + `wsl --shutdown` first. VHDX files are locked while WSL runs. If `vmmemWSL` persists after shutdown, reboot and move BEFORE Docker auto-starts.
- **robocopy for large dirs**: `robocopy <src> <dst> /E /MOVE /R:1 /W:1` handles retries better than `mv`. BUT `/MOVE` sometimes fails to delete source — verify and delete manually.
- **Symlink type**: Use `mklink /J` (junction), NOT `mklink /D` (symbolic link). Junctions work without admin rights and are more compatible.
- **Downloads special folder**: Windows protects Downloads. After moving files, use `cmd /c mklink /J` or `New-Item -ItemType Junction` in PowerShell.

### Reversibility

To undo a junction:
```powershell
# Remove junction (doesn't delete target data)
cmd /c rmdir "C:\Users\<user>\AppData\Local\Docker"
# Move data back
Move-Item "E:\UserData\Docker" "C:\Users\<user>\AppData\Local\Docker"
```

## Phase 3: Clean Caches & Temp

### Safe Deletions (no admin required)

```powershell
# Temp files
Remove-Item "$env:LOCALAPPDATA\Temp\*" -Recurse -Force -ErrorAction SilentlyContinue

# Updater residuals (safe — just cached installers)
Remove-Item "$env:LOCALAPPDATA\*-updater" -Recurse -Force -ErrorAction SilentlyContinue

# pip cache
pip cache purge 2>$null

# Recycle Bin
Clear-RecycleBin -Force -ErrorAction SilentlyContinue
```

### Windows Update / Installer Cleanup (admin required)

**DISM component cleanup** (cleans WinSxS, NOT Office patches):
```cmd
Dism.exe /online /Cleanup-Image /StartComponentCleanup /ResetBase
```

**If DISM fails with 0x80070005** (common on Insider builds):
- Run `sfc /scannow` first, then retry DISM
- If still fails, the CSI store has a permission bug — skip DISM, go to orphaned patches

**Orphaned Office patches** (the real space hog — often 50-100GB):

Check if Office is installed:
```powershell
Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\*' |
  Where-Object {$_.DisplayName -like '*Office*' -or $_.DisplayName -like '*Microsoft 365*'}
```

If Office is NOT installed but `Windows\Installer\*.msp` files exist (each 500-700MB):
```cmd
del /f /q "C:\Windows\Installer\*.msp"
```

**⚠️ Only delete .msp files if Office is confirmed uninstalled.** These are delta patches for uninstalling updates — orphaned when the base product is removed.

## Phase 4: Migrate IDE Extensions

Multiple IDEs (.vscode, .cursor, .trae, .qoder) each store 200-500MB of extensions. Can be consolidated or migrated:

```powershell
# Example: migrate .vscode extensions
Move-Item "$env:USERPROFILE\.vscode" "E:\UserData\vscode"
cmd /c mklink /J "$env:USERPROFILE\.vscode" "E:\UserData\vscode"
```

**Caution**: IDE must be closed before moving. Some IDEs (Cursor, Trae) lock extension files while running.

## Pitfalls

1. **Moving Docker/WSL while services are running.** VHDX files are locked by `vmmemWSL` process. Must stop Docker Desktop AND run `wsl --shutdown`. If `vmmemWSL` persists, reboot first.

2. **Deleting .msp files while Office IS installed.** Breaks Office repair/uninstall. Always verify Office is uninstalled first via registry check.

3. **Using `mklink /D` instead of `mklink /J`.** `/D` creates a symbolic link that requires admin rights and may break UWP apps. `/J` (junction) is more compatible.

4. **robocopy /MOVE not deleting source.** Common with locked files. Always verify source is empty after robocopy, delete manually if needed.

5. **DISM /ResetBase on Insider builds.** Known to fail with 0x80070005 on Dev/Canary channel. Not critical — skip and focus on orphaned patches instead.

6. **du/scanning timeouts.** Windows directories with 100K+ files cause `du` to timeout at 30-60s. Use Python `os.walk` with depth limit, or Everything CLI (`es.exe`).

7. **PowerShell Move-Item encoding issues in git-bash.** Chinese filenames get garbled. Use `cmd.exe /c move` or Python `shutil.move` instead.

## Verification Checklist

- [ ] `df -h /c/` shows target free space percentage
- [ ] Junction symlinks work: `ls /c/Users/<user>/<dir>/` shows files from E: drive
- [ ] Applications that use migrated directories still function (Docker starts, IDEs load)
- [ ] No broken symlinks: all junction targets exist on E: drive
- [ ] E: drive has sufficient space for migrated data

## Quick Reference: One-Liner Cleanup

```bash
# Instant cleanup (no admin, ~5-15GB)
rm -rf /c/Users/<user>/AppData/Local/Temp/*; pip cache purge; powershell -Command "Clear-RecycleBin -Force"
```

```powershell
# Admin DISM cleanup (Windows updates, ~5-80GB)
Dism.exe /online /Cleanup-Image /StartComponentCleanup /ResetBase

# Admin orphaned Office patches (~50-100GB, verify Office uninstalled first!)
del /f /q "C:\Windows\Installer\*.msp"
```
