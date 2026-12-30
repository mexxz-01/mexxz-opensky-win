# mexxz-opensky-win

Standalone **Windows-only** build of Opensky with:

- Localhost-only token-authenticated AI takeover bridge (`%APPDATA%\Opensky\mexxzopensky.json`)
- Windows/macOS `desktopCapturer` screenshot fallback for `screenshot` and `find`
- Visible always-on-top AI overlay pointer (`pointerShape`, `pointerSize`, `pointerOpacity`)
- **NVIDIA NIM** API key provider (`nvapi-`, `https://integrate.api.nvidia.com/v1`)
- **Scheduled macros** UI, **Macro recorder**, **App profiles**, **Rate limit**, **Clipboard IPC**, **Screen-lock auto-pause**
- Auto-updates linked to `mexxz-01/mexxz-opensky-win`
- Clean Windows-only packaging & CI (no demo videos, no macOS/Linux packaging)

## Quick Start (Windows)

```powershell
git clone https://github.com/mexxz-01/mexxz-opensky-win.git
cd mexxz-opensky-win
npm install
npm start
```

## Build Windows Installer (`.exe`)

```powershell
npm run dist
```

(Runs `npm run servers` to build the local `whisper` / `llama` / `opensky-controls` helpers, then packages the NSIS installer and zip under `dist/`.)

## AI Takeover Bridge

See [MEXXZOPENSKY.md](MEXXZOPENSKY.md) for endpoints, supported actions, and the universal one-line agent prompt.

## Tests & Formatting

```powershell
npm run check
```
