<p align="center">
  <img src="sce_sys/pic1.png" alt="Hydroid PS4 — Roblox on Jailbroken PS4" width="100%" style="border-radius: 12px;" />
</p>

<p align="center">
  <img src="sce_sys/icon0.png" alt="Hydroid PS4 Icon" width="110" />
</p>

<h1 align="center">Hydroid PS4 — Roblox on Jailbroken PS4 (v03.15)</h1>

<p align="center">
  <strong><a href="README_AR.md">🇸🇦 النسخة العربية (README_AR.md)</a></strong> &nbsp;|&nbsp; <strong>🇺🇸 English</strong>
</p>

<p align="center">
  <a href="https://github.com/nayefss16/roblox-on-jailbreak-ps4/releases/latest">
    <img src="https://img.shields.io/badge/Release-v03.15%20Native%20Vulkan-006C35?style=for-the-badge&logo=playstation&logoColor=white" alt="Release v03.15" />
  </a>
  <a href="https://discord.gg/y4hvKHYe2">
    <img src="https://img.shields.io/badge/Discord-Join%20Server-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Join Discord" />
  </a>
  <img src="https://img.shields.io/badge/Renderer-Pure%20Vulkan-E65100?style=for-the-badge&logo=vulkan&logoColor=white" alt="Pure Native Vulkan" />
  <img src="https://img.shields.io/badge/Platform-PS4%20GoldHEN-003791?style=for-the-badge" alt="PS4 GoldHEN" />
  <img src="https://img.shields.io/badge/Made%20in-Saudi%20Arabia%20🇸🇦-006C35?style=for-the-badge" alt="Saudi Made" />
</p>

> [!NOTE]
> **Single PKG — Zero Kernel Payloads Required:** **Hydroid PS4** runs completely in user-mode on any jailbroken PS4 running GoldHEN (tested on FW **9.60**, **12.50**, and **13.52**). No external PC or Android payload sender is needed after reboot, and no PSN sign-in is required.

**Hydroid PS4** (developed by **Naif / nayefss16**) is a native PlayStation 4 (`OrbisOS` / GoldHEN) runtime that runs the official Android `x86_64` Roblox client directly over **Pure Native Vulkan** on PS4.

> **Official Releases Repository (Closed-Source):** This repository hosts official prebuilt `.pkg` releases, documentation, and bug/issue tracking. No proprietary Roblox files (`.apk` / `.so`) are bundled — on first launch, Hydroid PS4 automatically downloads and extracts the official Android `x86_64` Roblox client directly on your PS4.

---

## Community & Support

- **Official Discord Server:** [https://discord.gg/y4hvKHYe2](https://discord.gg/y4hvKHYe2) — join for updates, installation help, beta testing, and Arabic/English community chat!
- **Bug Reports:** Open a [GitHub Issue](https://github.com/nayefss16/roblox-on-jailbreak-ps4/issues) or post in **#bug-reports** on Discord with your `dpaste` link (from Launcher → **Send Log to Dev**).

---

## Highlights in `v03.15` (Pure Native Vulkan)

- **100% Pure Native Vulkan:** Direct Vulkan rendering on PS4 GPU with OpenGL/Zink and Frame Generation completely removed (~9 MB smaller PKG, lower RAM usage).
- **Modern Bilingual PS4 Launcher (Arabic & English):** Crisp 1280×720 launcher with Quality presets (`Ultra Low` / `Low` / `Medium` / `High`), Render Distance, FPS Cap (`60` / `30`), Control Modes (`Auto`, `Mouse & KB`, `Controller`, `Touch + Pad`), Language (`AR` / `EN`), GitHub Update Checker, and One-Click Log Uploader.
- **Automatic Roblox APK Downloader & Extractor:** Downloads and extracts official `x86_64` Roblox files directly on PS4 on first run, then boots straight into Roblox on every launch after.
- **Saved Login & Built-In Quick Sign-In (6-Digit Code):** Sign in via **Tools & Account → Quick Sign In**, QR code, or Username/Password — sessions stay saved automatically across restarts.
- **Full PS4 Audio:** Native 48 kHz stereo audio output on PS4.
- **DualShock 4 + USB Mouse & Keyboard + PS4 IME:** Full controller support, plug-and-play USB mouse & keyboard, and native PS4 on-screen keyboard.
- **Long-Session Stability & Clean PS4 Exit:** Fixed 10–15 min crash, crash-free map transitions, and instant clean exit via **PS Button → Close Application** or **`L1 + R1 + OPTIONS`**.

---

## Quick Installation

1. Download the latest **`v03.15`** `.pkg` from **[GitHub Releases](https://github.com/nayefss16/roblox-on-jailbreak-ps4/releases/latest)**.
2. Install it via **GoldHEN Package Installer** on your PS4 (`Title ID: CUSA99901`).
3. Ensure your PS4 is connected to the internet and launch **Hydroid PS4 v3**:
   - Adjust graphics / language / control mode in the launcher or press **`X`** on **Play Roblox**.
   - On first run only, Hydroid downloads and extracts Roblox `x86_64` automatically.
   - Sign in using **Tools & Account → Quick Sign In (6-Digit Code)** or directly inside Roblox.

---

## Controls

| Shortcut | Action |
|---|---|
| **`PS Button → Close Application`** | Clean exit to PS4 Home Screen |
| **`L1 + R1 + OPTIONS`** | Instant clean exit to PS4 Home Screen |
| **`L1 + Triangle`** | Manually open native PS4 on-screen keyboard (chat / search / login) |
| **USB Mouse & Keyboard** | Plug-and-play supported (pick `Auto` or `Mouse & KB` in Launcher) |

---

## Console Paths (`/data/hydroid/`)

- `/data/hydroid/game/` — official Android `x86_64` Roblox files (auto-downloaded)
- `/data/hydroid/cookie.txt` & `/data/hydroid/user.txt` — saved login session (cleared via Launcher **Tools → Logout**)
- `/data/hydroid/files/hydroid_settings.ini` — launcher settings
- `/data/hydroid/android.log` & `/data/hydroid/crash.log` — diagnostic logs (upload via Launcher **Send Log to Dev**)

---

<p align="center">
  <strong>Crafted with pride in Saudi Arabia 🇸🇦 — by <a href="https://github.com/nayefss16">Naif (nayefss16)</a></strong>
</p>
