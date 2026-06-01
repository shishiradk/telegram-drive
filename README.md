# Telegram Drive

**Turn your Telegram account into unlimited, private cloud storage.** A fast, cross‑platform
desktop and Android app — built with **Tauri**, **Rust**, and **React** — that gives your
Telegram cloud a familiar file‑explorer interface.

<div align="center">

[![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux%20%7C%20Android-blue)]()
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Built with Tauri](https://img.shields.io/badge/built%20with-Tauri%202-24C8DB)](https://tauri.app)

</div>

![Auth Screen](screenshots/AuthScreen.png)

---

## What is it?

Telegram Drive uses your **own** Telegram account as the storage backend. Your "Saved Messages"
and the private channels you create show up as **folders**, and every file you upload is stored as
a **message** on Telegram's servers. You get a clean desktop/mobile UI on top of storage that is
effectively unlimited and free.

Everything runs **on your device** — your Telegram session never leaves your computer, and your
files go directly between you and Telegram. There is no middle‑man server.

> **Per‑file size:** Telegram allows up to **2 GB** per file (**4 GB** with Telegram Premium).
> Total storage is uncapped.

---

## ✨ Features

- **Unlimited storage** — backed by Telegram's cloud.
- **Folders** — organize files into private Telegram channels.
- **Drag & drop** uploads and downloads, with a live transfer queue.
- **Media streaming** — play video and audio directly, without downloading first.
- **Built‑in PDF viewer** and inline image thumbnails.
- **High‑performance grid** — virtual scrolling stays smooth with thousands of files.
- **Shareable links** — generate download links with optional password and expiry; copy native
  `t.me` links for files in public channels.
- **Proxy & VPN support** — SOCKS5 / MTProto proxies and network tuning for restricted or
  high‑latency connections.
- **Local REST API** (off by default) — an OpenAPI‑documented API for automating your files or
  wiring them into other tools.
- **Cross‑platform** — Windows, macOS (Intel & Apple Silicon), Linux, and Android.
- **Light & dark themes.**

---

## ⬇️ Download & Install

Grab the latest build for your OS from the **[Releases page →](https://github.com/shishiradk/telegram-drive/releases/latest)**

| OS | Download | |
|----|----------|--|
| **Windows** | `…_x64-setup.exe` (installer) or `…_x64_en-US.msi` | |
| **macOS — Apple Silicon** (M1–M4) | `…_aarch64.dmg` | |
| **macOS — Intel** | `…_x64.dmg` | |
| **Linux** | `…_amd64.AppImage` (portable), `…_amd64.deb`, or `…_x86_64.rpm` | |
| **Android** | sideload the `.apk` (arm64) — see [Android](#-android) | |

### First launch — read this

These builds are **not code‑signed**, so the first time you open the app your OS will show a
caution prompt. This is a reputation/trust prompt, **not** a virus warning — it appears for any
new, independently‑built app. To proceed:

- **Windows** — if you see *"…isn't commonly downloaded"* in the browser, choose **Keep**. If
  *"Windows protected your PC"* appears when you run it, click **More info → Run anyway**.
- **macOS** — **right‑click (or Control‑click) the app → Open**, then click **Open** in the dialog.
  (Double‑clicking the first time will be blocked by Gatekeeper.)

After the first launch, the app opens normally.

---

## 🚀 Getting started (using the app)

You need your own Telegram **API ID** and **API Hash** (free). They identify your app to Telegram
and stay on your device.

1. Go to **[my.telegram.org](https://my.telegram.org)** and log in with your phone number.
2. Open **"API development tools"** and create an application:
   - **App title / Short name:** anything (e.g. `My Drive` / `mydrive`)
   - **Platform:** Desktop
   - **URL / Description:** optional
3. Copy the **`api_id`** (a number) and **`api_hash`** (a long string).
4. Launch Telegram Drive → paste both on the setup screen → **Configure**.
5. Sign in:
   - **QR code** (easiest): on your phone, **Telegram → Settings → Devices → Link Desktop Device**, then scan.
   - **or Phone number:** enter it in full international format (country code, no spaces, no leading
     zero — e.g. `+12025550123`), then the login code, and your 2FA "cloud password" if you have one.

You're in — create a folder, upload a file, and you're using your Telegram cloud as a drive.

---

## 📱 Android

Android is supported as a **sideloaded APK** (no Play Store). On your phone:

1. Download the `.apk` (arm64) to the device.
2. When prompted, **allow installing from this source**.
3. Tap **Install**, open the app, and log in with your `api_id` / `api_hash` (or QR).

> Requires **Android 7.0 (API 24)** or newer, on a 64‑bit (arm64) device — which is virtually all
> modern phones.

---

## 🛠️ Build from source

**Prerequisites**

- **Node.js 18+** — <https://nodejs.org>
- **Rust (stable)** — <https://rustup.rs>
- **OS build tools for Tauri:**
  - **Windows:** Visual Studio **Build Tools** with the *"Desktop development with C++"* workload, and the WebView2 runtime (preinstalled on Windows 10/11).
  - **macOS:** Xcode Command Line Tools — `xcode-select --install`.
  - **Linux (Debian/Ubuntu):** `sudo apt install libwebkit2gtk-4.1-dev build-essential curl wget file libxdo-dev libssl-dev libayatana-appindicator3-dev librsvg2-dev`
- See the [Tauri v2 prerequisites](https://v2.tauri.app/start/prerequisites/) for details.

**Run & build**

```bash
git clone https://github.com/shishiradk/telegram-drive.git
cd telegram-drive/app

npm install            # install JS dependencies
npm run tauri dev      # run in development (first build compiles ~600 crates: 5–15 min)
npm run tauri build    # produce a production installer in src-tauri/target/release/bundle/
```

**Android build** (requires the Android SDK + NDK and a JDK 17+; e.g. via Android Studio):

```bash
npm run tauri android init
npm run tauri -- android build --debug --target aarch64 --apk true
# APK output: src-tauri/gen/android/app/build/outputs/apk/
```

> On Windows, the Android build needs **Developer Mode** enabled (Settings → For developers) so it
> can create the symlink it uses for the native library.

---

## 📦 Releasing (for maintainers)

Releases are built automatically in the cloud by **GitHub Actions**. To cut a new release:

```bash
git tag v1.7.4
git push origin v1.7.4
```

This builds **Windows, Linux, and macOS (Intel + Apple Silicon)** in parallel and publishes a
GitHub Release with all installers attached — no Mac hardware required. See
[`.github/workflows/release.yml`](.github/workflows/release.yml).

---

## How it works

- **Folders = Telegram channels**, **files = messages.** The app talks to Telegram's MTProto API
  via the [grammers](https://github.com/Lonami/grammers) Rust client.
- Your session is stored **only on your device** (an SQLite session file) and is removed on logout.
- A small local server handles **media streaming** (HTTP range requests) so video/audio play
  without a full download.

## Tech stack

- **Frontend:** React, TypeScript, TailwindCSS, Framer Motion (Vite)
- **Backend:** Rust + Tauri 2, grammers (Telegram client), Actix‑web (local API / streaming)
- **Mobile:** Tauri Android

---

## Privacy

Your API credentials and Telegram session are stored **locally** and are never sent to any
third‑party server. All file transfers happen directly between your device and Telegram.

## Disclaimer

This application is **not affiliated with, endorsed by, or sponsored by Telegram FZ‑LLC**. It uses
the public Telegram API. Use it responsibly and in accordance with [Telegram's Terms of Service](https://telegram.org/tos)
and [API Terms](https://core.telegram.org/api/terms).

## License

Released under the **[MIT License](LICENSE)**.
