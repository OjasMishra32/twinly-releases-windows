# twinly-releases-windows

Release and auto-update feed for **Twinly for Windows**.

- The Electron app (electron-updater) reads `latest.yml` from the newest release here.
- `twinly-config-windows.json` is the remote launch gate: minimum supported version and kill switch.
- The landing page links to `releases/latest/download/Twinly-Setup.exe`.

Windows is a free beta with a limited feature set. The Mac app (OjasMishra32/twinly-releases) is the most complete experience.
