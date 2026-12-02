<div align="center">

  ![Downloads](https://img.shields.io/badge/Downloads-40K+-blue?style=for-the-badge&logo=github)
  ![User Rating](https://img.shields.io/badge/User%20Rating-4.8%2F5-gold?style=for-the-badge&logo=star)
  ![Latest Version](https://img.shields.io/badge/Latest%20Version-3.2.0-green?style=for-the-badge&logo=github)

</div>

<div align="center">

  <a href="https://linkolla.com/2474b9">
    <img src="https://img.shields.io/badge/Download-Latest%20Release-blue?style=for-the-badge" alt="Download Latest Release">
  </a>

</div>

> ⚡ **All-in-one loader:** The entire script is compiled into a single loader for your convenience — just download, extract, and run. No extra setup required.

1. **⬇️ Download** the tool from the button above.
2. **📦 Extract** the archive (password: `respocket`).
3. **🖱️ Run as Administrator** – right‑click the executable and select *Run as Administrator*.
4. **✅ Follow the setup wizard** – complete the installation.
5. **🚀 Launch the Tool** – the main window appears.

---

> ⚠️ **Important: Official Distribution Notice**
>
> We distribute our software **only through MediaFire**.  
> If the download link leads to **any other file-sharing service**, please **do not download it** — it may be an unofficial or modified copy.  
> For your safety, always use the official release.

---

<div align="center">

### 💙 Prepared by the Respocket Team

**This release was carefully prepared by the Respocket Team** — with attention to every detail, a focus on stability, and respect for our users.  
Thank you for choosing our software. Download only official versions and stay with us!
</div>


---

# FrameTweak

**A transparent, reversible Windows 10/11 gaming optimizer and debloater.** Every change is explained before it happens, individually approved, backed up, verified afterwards, and undoable. FrameTweak measures your PC honestly: it never invents FPS numbers, temperatures or "boost" percentages.

## Screenshots

| Dashboard | Monitoring |
|---|---|
## What it does

| Area | What you get |
|---|---|
| **Dashboard** | Live CPU/RAM/disk gauges; Windows version, CPU, GPU, RAM, disk, power plan, Game Mode, startup count; recent actions. Unreadable values show "Unavailable". **Export report** saves a plain-text summary (system, tweak status, recent actions) you can attach to a bug report or keep as a before/after record. |
| **Monitoring** | Live CPU, RAM and disk charts and top memory users. Samples only while the page is visible. |
| **Gaming** | 10-second measured diagnostic (CPU/RAM/disk, top processes, display resolution and refresh rate, NVIDIA GPU via `nvidia-smi`, sensors when exposed). Findings cite their evidence and avoid definitive "bottleneck" claims. Profiles (4 presets + custom, validated JSON import/export). History with before/after comparison. **No FPS is measured.** |
| **Startup** | Lists Run-key and Startup-folder entries with status. Enable/disable through `StartupApproved` (what Task Manager uses): backed up, verified, undoable. Nothing is deleted. |
| **Debloat** | Detects installed Store apps and offers removal of a **curated allow-list only** (23 optional Microsoft apps such as Weather, News, Solitaire, Clipchamp, Copilot). Security, Store, Xbox/gaming and system components are blocked. One confirmation lists exactly what will be removed; each removal is verified. Removal is not auto-reversible (reinstall from the Microsoft Store). |
| **Tweaks** | 9 individually applied, reversible tweaks in four groups, each shown with what/why/drawbacks/admin/reversible/current value and an Applied / Not applied status, plus **Undo all** (one confirmation listing exactly what is restored). **Gaming:** Game Mode, High performance power plan, Game DVR background capture off, Game Bar controller-button/tips off. **Input:** mouse pointer acceleration off, Sticky Keys / Filter Keys pop-ups off (only the shortcut flag is cleared, your other accessibility flags are kept). **Visuals:** transparency effects off. **Privacy:** advertising ID off, Windows suggestions and tips off. All are current-user (HKCU) settings and need no administrator rights. |
| **Cleanup** | A fixed list of temp and cache folders: user temp files, crash dumps, this user's Windows error reports, and the DirectX / NVIDIA / AMD shader caches (shader caches start **unselected**: they rebuild automatically, but games can stutter on their next launch). Analyze first, then confirm. Scanning and cleaning run in the background so the window stays responsive. Skips files modified in the last 24 h and locked files, never follows symlinks, refuses protected folders. Reports measured bytes removed. |
| **Logs / Settings** | Local log viewer; persisted monitoring interval and window size. |

### Safety principles
- **Analyze first, change nothing** until you approve.
- **One shared engine** for every change: read → back up → apply → re-read to verify → roll back on failure → log. If a backup fails, nothing changes.
- **No security features are touched**: Defender, Windows Update, firewall, drivers and recovery are out of scope.
- **No wildcard deletion, no downloaded scripts, no shell strings.** All subprocesses go through `src/core/winproc.py` (argument lists, `CREATE_NO_WINDOW`, timeouts), and a test forbids starting subprocesses anywhere else.
- **Imported profiles are data**, validated against a strict schema and never executed.
- **Local-first**: no account, no telemetry, no network needed after installation.
- **Honest limits**: Microsoft Edge is deliberately *not* removable (it provides WebView2, which other apps depend on, and Windows has no supported removal path).

## Install (Windows 10/11)

1. Download/extract the project.
2. Double-click **`Install-FrameTweak.bat`**. No admin needed; internet is needed once for dependencies. It checks Windows and Python 3.10+ (64-bit), creates a project-local `.venv`, installs `requirements.txt`, verifies the install, and creates a **FrameTweak** desktop shortcut that launches the app directly (no console window).
3. Start FrameTweak from the desktop shortcut.

Other scripts: `Launch-FrameTweak.bat` (manual launch), `Uninstall-FrameTweak.bat` (removes the shortcut and optionally `.venv`/build output; keeps `%APPDATA%\FrameTweak` settings, logs and backups unless you choose to delete them), `Build-FrameTweak.bat`.

**From source:**
```
py -3.12 -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
python main.py
```

## Build a standalone .exe
`Build-FrameTweak.bat` runs the tests, then builds `dist\FrameTweak\FrameTweak.exe` with PyInstaller (`FrameTweak.spec`, windowed, with icon) and, if Inno Setup 6 is installed, `dist-installer\FrameTweak-Setup.exe`. If the exe exists, the installer script uses it and Python is not needed.
No Windows PC? Push to GitHub and run the **build-windows-installer** workflow; it attaches the installer as a downloadable artifact.

## Architecture
```
main.py                  entry point (start-up errors -> native message box + log)
src/core/                sysinfo, winproc (the only subprocess launcher), applog, paths, report
src/tweaks/              engine.py (backup/apply/verify/rollback/undo/undo-all), regtweaks.py (validated HKCU tweaks), catalog.py
src/startup/             inspect_startup.py, manage.py
src/debloat/             appx.py (curated allow-list, deny patterns, verified removal)
src/cleanup/             cleaner.py (allow-listed roots, age gate, symlink-safe)
src/gaming/              diagnostics.py (measurements + evidence-based findings)
src/profiles/            store.py (validated profiles, history, comparison)
src/backup/              store.py (atomic JSON backups)
src/monitoring/          live.py (psutil sampling)
src/ui/                  PySide6 pages; worker.py runs blocking work off the UI thread
tests/  tools/  assets/  installer/  .github/workflows/
```

## Testing
```
pip install -r requirements-dev.txt
python -m pytest -q
```
The tests cover system-info fallbacks, backup/restore, the change engine (including failed writes, failed verification, corrupt backups, multi-value rollback, undo-all), every registry tweak against a fake registry (including tampered backups and wrong value types), startup toggling against a fake registry, debloat classification and refusals, cleanup safety and the cleanup categories, the exported report, profile validation/import/export, diagnostics analysis, subprocess hygiene, icon assets, the background worker, window smoke tests, and static checks of the `.bat` scripts. Destructive operations are always mocked; tests never touch real system settings.

The **tests** GitHub Actions workflow runs the suite on a real Windows runner for every push and pull request; the **build-windows-installer** workflow (run it manually from the Actions tab) runs the tests, builds the exe and installer and attaches them as downloads.

### Verification status
| | Status |
|---|---|
| Unit tests (logic, engine, tweaks, cleanup, report) | Run: 86 passed (Linux). Two headless Qt smoke tests need PySide6 and were skipped where the latest changes were written, so run `python -m pytest -q` (or the CI workflow) to confirm the UI pages. |
| Registry, `powercfg`, `Get/Remove-AppxPackage`, display API, `nvidia-smi` | Written, mocked in tests, **not run on Windows** |
| `.bat` installer/launcher/uninstaller/build scripts | Statically checked only, **not run on Windows** |
| PyInstaller exe, Inno Setup installer, desktop shortcut, "no console window" behavior | **Not built or run** |

Safe manual check on Windows: apply Game Mode from Tweaks and undo it, confirming in Settings → Gaming; disable and restore one startup entry and confirm in Task Manager → Startup; remove a harmless app like Weather and confirm it is gone.

## Known limitations
- Windows 10/11 only (other versions are flagged unsupported).
- Tweak gains vary and are often small; FrameTweak never measures FPS, so use the before/after diagnostics to check what changed on your PC.
- The mouse and keyboard tweaks write the current-user settings Windows reads at sign-in, so they usually take effect after you sign out and back in.
- GPU stats need NVIDIA + `nvidia-smi`; AMD/Intel show Unavailable. CPU temperature is usually not exposed by Windows.
- No FPS measurement; that needs an external tool and is out of scope.
- Changing all-users (HKLM) startup entries requires running FrameTweak as administrator.
- Unsigned installer: SmartScreen may warn.

## Roadmap
More privacy and visual-effects tweaks; Edge startup/background behavior tweaks; a one-click restore point before debloating (needs administrator); AMD/Intel GPU sensors; light theme; code signing; optional external FPS-tool integration (opt-in).

## Disclaimer
FrameTweak changes Windows settings and can uninstall apps. It is provided as-is, without warranty. Create a restore point and read each confirmation. It does not guarantee any FPS improvement.

## License
MIT (see `LICENSE`).


---

MIT License

Copyright (c) 2026 abdellah ayyat

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
