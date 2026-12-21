# 🧠 ClipVault

<div align="center">
  <img src="src-tauri/icons/128x128.png" alt="ClipVault Logo" width="120" height="120">

  **Your Memory Companion**

  *A clipboard manager for Linux that remembers everything you copy — text, links, images, files and folders.*

  **English** · [Português](README.pt-BR.md)

  [![CI](https://github.com/j-c-fstk-dev/clipvault/actions/workflows/ci.yml/badge.svg)](https://github.com/j-c-fstk-dev/clipvault/actions/workflows/ci.yml)
  [![Release](https://img.shields.io/github/v/release/j-c-fstk-dev/clipvault?include_prereleases)](https://github.com/j-c-fstk-dev/clipvault/releases)
  [![License: AGPL v3](https://img.shields.io/badge/License-AGPL_v3-blue.svg)](LICENSE)
  [![Tauri](https://img.shields.io/badge/Tauri-2-24C8DB.svg)](https://v2.tauri.app/)
  [![Rust](https://img.shields.io/badge/Rust-stable-orange.svg)](https://www.rust-lang.org/)
  [![React](https://img.shields.io/badge/React-18-blue.svg)](https://react.dev/)

</div>

---

<p align="center">
  <img src="docs/screenshots/dark.png" alt="ClipVault in the dark theme: a floating glass sidebar with categories and a grid of copied text, links, images and files grouped by day" width="820">
</p>

> **Status:** actively developed — the current release is 0.3.0. See the
> [Changelog](CHANGELOG.md) and the [Roadmap](#-roadmap).

## ✨ Features

- **Real-time capture** on X11 — event driven, no polling — of text, HTML,
  images and files/folders copied in your file manager
- **File snapshots** — copied files are also saved in the vault (up to 25 MB
  per copy by default), in the background at low disk priority so they never
  slow down your own copy; bigger copies keep just their path
- **Follows cut and moved files** — for 30 minutes after a copy, ClipVault
  notices when a file leaves its folder and finds where it went (renamed,
  pasted elsewhere, trashed or moved to a drive); files moved later are looked
  up when you open or copy them again
- **Open with** — click a copied file to open it; an Android-style chooser
  lists the system default first, then the other installed apps, "Just once"
  or "Always"
- **Persistent history** in SQLite; copying something again moves it to the
  top instead of duplicating it; oldest items are pruned past the limit
  (favorites are always kept)
- **Copy anything back** — text (with formatting), images, and files you can
  paste straight into your file manager; if the original file was moved or
  deleted, the saved copy is pasted instead
- **Privacy** — content marked secret by password managers (e.g. KeePassXC)
  is never stored, and capture can be paused
- **Always at hand** — lives in the tray; `Ctrl+Super+V` (configurable)
  brings it up from anywhere, arrow keys pick an item and `Ctrl+C` copies it
  and gets out of the way so you can paste
- **Starts with your session** (optional), hidden in the tray; optional
  desktop notifications for new items
- **Backups** — export the whole history (images and saved file copies
  included) to a `.zip` and import it on another machine; importing merges,
  it never replaces
- **Categories** — text, links, images (image files from the file manager
  included, with thumbnails), files and folders, plus "All items"
- **Grouped by day** (Today, Yesterday, …), in a grid that fits images and
  long text without gaps, or a compact list; sort by date or name; instant
  search over content, file paths and tags
- **Favorites and custom tags** to organize what matters
- **A macOS-inspired look** — floating glass sidebar and toolbar, light and
  dark themes, 12 accent colors, Geist type. The glass is drawn without blur,
  so it stays sharp on older integrated graphics
- **Preview** with metadata and quick actions: copy, favorite, tag, delete
- **English and Portuguese** — follows your desktop's language, or pick one in
  Settings (the tray menu and notifications follow too)
- **Native and lightweight** — Rust backend with the system WebKitGTK, small `.deb`

<p align="center">
  <img src="docs/screenshots/light.png" alt="ClipVault in the light theme" width="49%">
  <img src="docs/screenshots/settings.png" alt="ClipVault settings, grouped like System Settings" width="49%">
</p>

### Keyboard

| Keys | Action |
|---|---|
| `Ctrl+Super+V` | Show / hide ClipVault from anywhere (`Super` is the Windows key; `Ctrl+Cmd+V` on macOS) |
| `↑` `↓` `←` `→` | Select an item |
| `Enter` | Open the selected item's preview |
| `Ctrl+C` | Copy the selected item and hide ClipVault |
| `Delete` | Delete the selected item |
| `Esc` | Close the preview, or hide ClipVault |

The show/hide, copy and delete shortcuts can be changed in Settings.

### Where data lives

| What | Path |
|---|---|
| History database | `~/.local/share/com.jorgecristo.clipvault/clipvault.db` |
| Images and file snapshots | `~/.local/share/com.jorgecristo.clipvault/blobs/` |
| Settings | `~/.config/com.jorgecristo.clipvault/settings.json` |

## 📦 Install

Download the latest `.deb` or `.AppImage` from the
[Releases](https://github.com/j-c-fstk-dev/clipvault/releases) page.

```bash
# Debian / Ubuntu / Kali
sudo apt install ./clipvault_<version>_amd64.deb

# Any distro
chmod +x clipvault_<version>_amd64.AppImage
./clipvault_<version>_amd64.AppImage

# Optional: verify the download (SHA256SUMS is attached to each release)
sha256sum -c SHA256SUMS --ignore-missing
```

Currently targeting **X11** desktops (XFCE, MATE, Cinnamon, KDE on X11…).
Wayland support is on the roadmap.

### Updating

Quit ClipVault from the tray menu, then install the new `.deb` the same way;
it upgrades in place and keeps your history and settings. For the AppImage,
replace the old file with the new one.

### Troubleshooting

- **Text looks noisy or garbled** (common on older integrated graphics):
  turn off *Settings → Appearance → Hardware acceleration* and restart
  ClipVault.
- **Nothing is recorded under Wayland:** only X11 apps are captured for now.

## 🛠️ Development

### Prerequisites

- [Rust](https://rustup.rs/) (stable)
- Node.js 20+ and npm
- System libraries (Debian / Ubuntu / Kali):

```bash
sudo apt install libwebkit2gtk-4.1-dev libgtk-3-dev libayatana-appindicator3-dev \
  librsvg2-dev libxdo-dev libssl-dev build-essential curl wget file patchelf
```

### Run

```bash
npm install
npm run tauri dev       # desktop app with hot reload
npm run tauri build     # .deb + .AppImage in src-tauri/target/release/bundle/
```

### Checks (same as CI)

```bash
npm run lint && npm run build
cd src-tauri && cargo fmt --check && cargo clippy --all-targets -- -D warnings && cargo test
```

The clipboard integration tests (capture and paste) need an X server and
`xclip`; they are skipped without them. To run them headless:
`sudo apt install xvfb xclip && xvfb-run -a cargo test`.

Set `RUST_LOG=clipvault_lib=debug` for verbose backend logs.

### Project structure

```
clipvault/
├── src/                     # React + TypeScript UI
│   ├── components/          # Sidebar, toolbar, cards, preview, settings, ui primitives
│   ├── hooks/               # useClipboard, useSettings, useTheme
│   ├── i18n/                # English and Portuguese texts
│   ├── lib/                 # Backend calls, formatting, categories, colors
│   ├── index.css            # Design tokens (light / dark) and glass styles
│   └── types/               # Shared types
├── src-tauri/               # Rust backend (Tauri 2)
│   ├── src/
│   │   ├── platform/        # Everything OS-specific, same names per OS
│   │   │   ├── linux/       # X11 clipboard, GIO open-with, inotify, XDG autostart
│   │   │   └── macos/       # Being ported (docs/macos-port.md)
│   │   ├── desktop.rs       # Tray, global shortcut, notifications
│   │   ├── backup.rs        # .zip export / import
│   │   ├── store.rs         # SQLite history, images, file snapshots
│   │   ├── locate.rs        # Finds moved files by inode, name and size
│   │   ├── model.rs         # Item types and parsing helpers
│   │   ├── settings.rs      # settings.json
│   │   ├── i18n.rs          # Tray and notification texts (en / pt)
│   │   ├── commands.rs      # Commands called by the UI
│   │   └── lib.rs           # App setup
│   ├── tests/               # X11 capture / paste integration tests (Linux)
│   ├── capabilities/        # Window permissions
│   ├── icons/               # App icons
│   └── tauri.conf.json      # App and bundle config
├── scripts/                 # Versioning, release notes, smoke test
└── .github/workflows/       # CI and releases
```

### Tech stack

- **Backend:** Rust + [Tauri 2](https://v2.tauri.app/)
- **UI:** React 18, TypeScript, Tailwind CSS, Lucide icons, Geist fonts, Vite
- **Packaging:** Tauri bundler (`.deb`, `.AppImage`)

## 📋 Roadmap

- [x] **Stage 1 — Foundation:** Tauri 2 app, AGPL-3.0, CI
- [x] **Stage 2 — Core:** X11 clipboard watcher (text, HTML, images, files), dedup, SQLite history, file snapshots, password-manager filtering
- [x] **Stage 3 — UI wiring:** real data instead of mocks, copy back any format, persistent settings
- [x] **Stage 4 — System:** tray, global shortcut, autostart, notifications
- [x] **Stage 5 — Backup:** `.zip` export / import with merge
- [x] **Stage 6 — Releases:** tag → GitHub Release with `.deb` + `.AppImage`
- [x] **0.1.1:** open with, follow moved files, background snapshots, image files as images
- [x] **0.2.0:** macOS-inspired redesign
- [x] **0.2.1:** smooth scrolling in dialogs, English and Portuguese
- [x] **0.3.0:** `Ctrl+Super+V` shortcut, macOS groundwork and clipboard capture (in testing)
- [ ] **macOS** — in progress, see [docs/macos-port.md](docs/macos-port.md)
- [ ] **Later:** `.rpm`, Flatpak, AUR, Wayland, auto-update, cloud sync (paid plans)

## 🤝 Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Maintainers: see
[RELEASING.md](RELEASING.md) for cutting a release and
[CHANGELOG.md](CHANGELOG.md) for the history of changes.

## 📄 License

ClipVault is free software licensed under the
[GNU Affero General Public License v3.0](LICENSE).

---

<div align="center">

  *Your memory companion is always watching over your clipboard* 🧠✨

</div>
