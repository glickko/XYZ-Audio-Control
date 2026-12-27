<p align="center">
  <img src="assets/xyz_project_banner.png" alt="XYZ - PROJECT" width="100%" />
</p>

<h1 align="center">XYZ-Audio Control</h1>

<p align="center">
  <strong>Universal Windows Microphone DSP, Dual Neural AI Noise Suppression (Krisp &amp; RNNoise), Dedicated Virtual Audio Routing, and Live dB Monitoring.</strong>
</p>

<p align="center">
  <a href="https://github.com/glickko/XYZ-Audio-Control/releases/latest"><strong>Download Latest Release (Setup &amp; Portable)</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="#showcase">Showcase</a>
  &nbsp;&middot;&nbsp;
  <a href="#features">Features</a>
  &nbsp;&middot;&nbsp;
  <a href="#about-me">About Me (Glickko)</a>
</p>

---

## Showcase

<p align="center">
  <img src="assets/showcase_hero.png" alt="XYZ-Audio Control Live Interface" width="94%" />
</p>

---

## Download & Install (Ready to Use)

Grab the latest Windows 10/11 x64 release from **[GitHub Releases](https://github.com/glickko/XYZ-Audio-Control/releases/latest)**:

| Package | Best For | Virtual Driver (`XYZ Virtual In/Out`) |
| :--- | :--- | :--- |
| **`XYZ-Audio-Control-v1.3.1-Windows-x64-Setup.exe`** | Recommended — full install with Start Menu, optional Silent Tray auto-start, and clean uninstaller | Automatically installed &amp; configured during Setup |
| **`XYZ-Audio-Control-v1.3.1-Windows-x64-Portable.zip`** | Extract anywhere and run `XYZ-Audio-Control.exe` (zero runtime prerequisites) | Click **`Setup XYZ Virtual`** inside the app for 1-click install |

Verify downloads anytime with **`SHA256SUMS.txt`** attached to the release.

---

## Features

- **Universal Microphone Control (Any Mic, Any Hardware):** Works with USB, 3.5mm, XLR interfaces, headsets, and Bluetooth mics. Controls Windows OS Mic Level (`0-100%`), Mute, Hardware Preamp Boost, and Hardware AGC when exposed.
- **Anti-Auto-Drop (`Lock Vol`):** Watchdog prevents external apps, browsers, or games from secretly lowering your Windows microphone level.
- **Dual Standalone Neural AI Noise Suppression:**
  - **Krisp AI (`Full NC`, `BVC Pro`, `Lite NC`, live `VAD`)** — 100% self-contained inside XYZ-Audio Control's private runtime with zero interaction or collision with any other application.
  - **RNNoise Neural (`Built-In`)** — lightweight open-source neural denoiser available anytime.
  - Live **AI Strength (`0-100%`)**, **AI VAD Gate (`0-95%`)**, and **AI VAD Hold (`50-600 ms`)** controls.
- **Zero-Crackle Studio Voice DSP Chain:** Primed zero-gap FIFO + continuous stateful resampler + 1ms high-resolution audio timer (`-12` to `+36 dB` Software Voice Boost, Rumble HPF, Noise Gate, 3-Band Vocal EQ, Soft-Knee Compressor with Makeup &amp; GR meter, Brickwall Clip Limiter).
- **Dedicated `XYZ Virtual In` / `XYZ Virtual Out` Routing:** Built-in WHQL virtual audio driver setup creates isolated virtual endpoints ready for any voice chat, streaming, recording, meeting, or gaming app.
- **1-Click Visible Preset Bar &amp; Smart Auto-Setup:** All 7 recommended presets (`Clear Voice`, `Low Mic Rescue`, `Studio Broadcast`, `Gaming / BVC`, `Late Night Whisper`, `Streaming Vocal`, `Raw Bypass`) and your custom saved presets are visible directly as 1-click buttons on the main screen — plus **+ Save Preset / Del** and **3.5s Auto-Setup** mic calibration.
- **Live Dual dB Monitor + CPU-Save Mode:** Real-time Pre/Post Mic dBFS meters, waveform &amp; dB scope, Output Loopback 24-band spectrum, and Per-App live audio dB mixer — plus a 1-click **`[MONITOR ON/OFF]`** switch to pause meters and save CPU while keeping DSP &amp; routing active.
- **Global Hotkeys &amp; Silent Tray Auto-Start:** `Ctrl+Shift+M` (Mic Mute), `Ctrl+Shift+B` (DSP Bypass), System Tray minimization, and optional Windows startup (`--tray`).

---

## Quick Start

1. Launch **XYZ-Audio Control** (`Setup` installs and configures `XYZ Virtual In/Out` automatically; on `Portable`, click **`Setup XYZ Virtual`** once).
2. Select your physical microphone in **Input Mic**, pick **`Clear Voice (Recommended)`** (or **`Low Mic Rescue`** for quiet mics), click **Apply**, and enable **`[ROUTE ON]`** + **`Lock Vol: ON`**.
3. In your target voice, streaming, recording, or game application, select **`XYZ Virtual Out (VB-Audio Virtual Cable)`** as the **Input / Microphone Device** and turn off automatic gain control in that app so it does not fight your boosted level.

---

## About Me

Created by **Glickko** as part of **XYZ Project**.

- **Discord:** [https://discord.com/users/433936580701454347](https://discord.com/users/433936580701454347)
- **Ko-fi (Support):** [https://ko-fi.com/glickko](https://ko-fi.com/glickko)

> This project is distributed as **closed-source freeware** (`All Rights Reserved`). Prebuilt releases are freely available on GitHub Releases; the source repository is maintained privately.
