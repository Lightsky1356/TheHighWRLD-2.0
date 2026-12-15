# TheHighWRLD Dashboard (2.0)

The Windows desktop app for [TheHighWRLD Dashboard](https://thehighwrlddashboard.pages.dev/), rewritten in Rust with Tauri 2. The window title and tray name are "TheHighWRLD Dashboard"; the downloaded installer is `TheHighWRLD.Dashboard-Setup.exe`.

The EXE is a native Windows shell that opens the **exact live site** in WebView2. It does not replace or fork the website: accounts, the D1 database, Cloudflare Workers and all APIs stay where they are. The React/TypeScript frontend in `src/` is the offline fallback and the base for future native-only surfaces.

## Download

Windows 10 / 11, 64-bit. See the [Releases](../../releases) page for the current installer.

## What the native shell adds

- Native Windows window controls and close-to-tray behaviour.
- Discord Rich Presence command surface.
- Windows notifications bridged from the site.
- Rust-side audio cache: the first play downloads a track, later plays and seeks are served from disk through a local Range server.
- Single-instance handling, tray icon, settings persisted by Rust.

## Build from source

Requires Node.js, Rust and the Tauri 2 prerequisites. On this development machine the Visual Studio linker was unavailable, so the portable GNU toolchain was used:

```powershell
npm install
npm run build

$env:PATH="$env:USERPROFILE\.cargo\bin;D:\thw2-tools\mingw\mingw64\bin;$env:PATH"
$env:RUSTUP_TOOLCHAIN='stable-x86_64-pc-windows-gnu'
$env:CARGO_TARGET_X86_64_PC_WINDOWS_GNU_LINKER='gcc'
$env:CARGO_TARGET_DIR='D:\thw2-target'
npm run tauri:build
```

The installer is written to `target/release/bundle/nsis/`. A copy of the last verified build is kept in `release/`.

## Verification

```powershell
npm run build
npm run verify:phase1
cargo check --manifest-path src-tauri/Cargo.toml --target x86_64-pc-windows-gnu
```

`verify:phase1` checks the product name, version, bundle configuration, capabilities, that the window opens the live site, close-to-tray, the audio cache, and that no API secrets are present in the frontend.

## Layout

- `src/` — React + TypeScript + Tailwind frontend, one folder per feature domain.
- `src-tauri/src/` — Rust backend: `audio`, `commands`, `events`, `filesystem`, `logging`, `notifications`, `rpc`, `settings`.
- `src-tauri/capabilities/` — minimum required Tauri permissions.
- `src-tauri/tauri.conf.json` — window, bundle and NSIS configuration.
- `docs/ARCHITECTURE.md` — compatibility contract with the existing Cloudflare backend.
- `docs/MIGRATION-PLAN.md` — phase order and verification gates.

No secrets are stored in this project. All user data and APIs remain on Cloudflare.
