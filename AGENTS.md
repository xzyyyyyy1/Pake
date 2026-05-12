# AGENTS.md

## Cursor Cloud specific instructions

### Overview

Pake is a Rust + Tauri v1 tool that wraps any webpage into a lightweight native desktop application. It has two main components:

- **Tauri native app** (`src-tauri/`): Rust application using Tauri v1 that creates a webview window.
- **pake-cli** (`bin/` → `dist/cli.js`): Node.js CLI tool for packaging webpages into desktop apps.

### Important: webkit2gtk-4.0 on Ubuntu 24.04

Tauri v1 requires `libwebkit2gtk-4.0-dev`, which is **not available** in Ubuntu 24.04 (Noble) repositories. The workaround is to temporarily add the Ubuntu 22.04 (Jammy) repository to install it:

```bash
echo "deb http://archive.ubuntu.com/ubuntu jammy main universe" | sudo tee /etc/apt/sources.list.d/ubuntu22.list
sudo apt-get update
sudo apt-get install -y libwebkit2gtk-4.0-dev libjavascriptcoregtk-4.0-dev
sudo rm /etc/apt/sources.list.d/ubuntu22.list
sudo apt-get update
```

This is already handled in the VM setup, so future agents should not need to repeat this step.

### Commands

Standard commands are documented in `README.md` and `package.json`:

| Task | Command |
|------|---------|
| Install deps | `npm install` |
| Dev mode (launches GUI) | `npm run dev` |
| Release build | `npm run build` |
| Build CLI only | `npm run cli:build` |
| CLI help | `node dist/cli.js --help` |

### Notes

- `npm run dev` runs `tauri dev`, which compiles Rust code in debug mode and opens a native window. The first compilation takes ~1-2 minutes; subsequent incremental builds are much faster.
- `npm run build` produces `.deb` and `.AppImage` packages under `src-tauri/target/release/bundle/`.
- The default app wraps `https://weread.qq.com/` (WeRead). To change the target URL, modify `src-tauri/pake.json` (`windows[0].url`) and the `domain` in `src-tauri/tauri.conf.json`.
- There are no automated test suites in this repository. Validation is done via build success and manual testing.
- The CLI build (`npm run cli:build`) uses Rollup and produces `dist/cli.js`. The warnings about unresolved dependencies are expected (external Node.js modules).
