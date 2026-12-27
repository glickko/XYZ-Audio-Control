<p align="center">
  <img src="assets/xyz_project_banner.png" alt="XYZ - PROJECT" width="100%" />
</p>

<h1 align="center">XYZ-Audio Control</h1>

<p align="center">
  <strong>Universal Windows Microphone DSP with Dual Routing Mode (Direct Mic APO Injection + Dedicated Virtual Cable), Standalone Multi-Model AI Noise Suppression, and Broadcast/Social LUFS (-14 YT/TikTok) Loudness Monitoring.</strong>
</p>

<p align="center">
  <a href="https://github.com/glickko/XYZ-Audio-Control/releases/latest"><strong>Download Latest Release (Setup &amp; Portable)</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="#showcase">Showcase</a>
  &nbsp;&middot;&nbsp;
  <a href="#features">Features</a>
  &nbsp;&middot;&nbsp;
  <a href="#support">Support</a>
</p>

---

## Showcase

<p align="center">
  <img src="assets/showcase_hero.png" alt="XYZ-Audio Control v2.0.0 Live Interface" width="94%" />
</p>

---

## Download & Install (Ready to Use)

Grab the latest Windows 10/11 x64 release from **[GitHub Releases](https://github.com/glickko/XYZ-Audio-Control/releases/latest)** *(previous `v1.3.2` release remains available as backup)*:

| Package | Best For | Bundled Direct Mic APO &amp; Virtual Driver |
| :--- | :--- | :--- |
| **`XYZ-Audio-Control-v2.0.0-Windows-x64-Setup.exe`** | Recommended — full install with Start Menu, optional Silent Tray auto-start, and clean uninstaller | `XYZAudioAPO.dll` + AI Runtime + `XYZ Virtual In/Out` driver all bundled (`Install APO on Mic` 1-click inside app) |
| **`XYZ-Audio-Control-v2.0.0-Windows-x64-Portable.zip`** | Extract anywhere and run `XYZ-Audio-Control.exe` (zero runtime prerequisites) | `XYZAudioAPO.dll` + AI Runtime + `XYZ Virtual In/Out` driver all bundled (1-click install inside app) |

Verify downloads anytime with **`SHA256SUMS.txt`** attached to the release.

---

## Features

- **Dual Routing Mode — Choose What Fits Your Workflow:**
  - **Direct Mic (APO) Mode (Bundled `XYZAudioAPO.dll`):** Injects the full Voice DSP &amp; Neural AI engine directly into your real physical microphone inside the Windows Core Audio engine (`audiodg.exe`). Pick your real microphone directly in any voice chat, streaming, recording, or game app — DSP &amp; AI stay active **even when XYZ-Audio Control is closed**! Includes 1-click **`Install APO on Mic`** and **`Uninstall APO`** with automatic factory registry backup/restore.
  - **Virtual XYZ (Cable) Mode:** Built-in WHQL virtual audio driver provisions dedicated **`XYZ Virtual In` / `XYZ Virtual Out`** endpoints for zero-driver-modification virtual routing.
- **Intuitive Broadcast &amp; Social Loudness Monitoring (`ITU-R BS.1770 LUFS`):**
  - Clear human-readable scale across **Raw Mic In**, **Final Voice Out**, and **Speaker / Display Audio**: **`-48 Quiet`** | **`-24 Soft`** | **`-14 YT/TT`** *(shaded green YouTube / TikTok / Spotify / Voice ideal zone)* | **`-6 Loud`** | **`0 MAX`** *(red clipping limit)*.
  - Instant color-coded status badges (`SILENT`, `TOO QUIET`, `SOFT`, **`IDEAL -14`**, `LOUD / HOT`, `MAX 0dB CLIP!`), real-time 60 FPS GPU-composited meters, scrolling Pre/Post voice scope, 24-band output spectrum, and Per-App live audio dB mixer.
  - 1-click **`[MONITOR ON/OFF]`** CPU-Save mode pauses visual meters and loopback while keeping DSP, AI, and routing 100% active.
- **Standalone Multi-Model Neural AI Noise Suppression:**
  - Built-in isolated neural AI engines (`Full NC`, `BVC Pro`, `Lite NC`, `RNNoise`, live `VAD`) with zero dependency on or conflict with any external application.
  - Live **AI Strength (`0-100%`)**, **AI VAD Gate (`0-95%`)**, and **AI VAD Hold (`50-600 ms`)** tuning.
- **Universal Microphone Hardware Control &amp; Studio Voice DSP:**
  - Works with any USB, 3.5mm, XLR, headset, or Bluetooth microphone (OS Mic Level, Mute, Hardware Preamp Boost, Hardware AGC, Anti-Auto-Drop **`Lock Vol`**).
  - Full real-time chain: `-12` to `+36 dB` Voice Boost, Rumble HPF, Noise Gate, 3-Band Vocal EQ (`Warmth` / `Clarity` / `Air`), Soft-Knee Compressor with Makeup &amp; Gain Reduction meter, and Brickwall Clip Limiter.
- **Presets &amp; Smart Auto-Setup:** 7 built-in recommended presets, custom **`Save Preset` / `Del`** stored in portable `Data/presets.ini` right inside the Preset dropdown, plus **3.5s Auto-Setup** mic calibration.
- **Global Hotkeys &amp; Silent Tray Auto-Start:** `Ctrl+Shift+M` (Mic Mute), `Ctrl+Shift+B` (DSP Bypass), System Tray minimization, and optional Windows startup (`--tray`).

---

## Quick Start

### Option A — Direct Mic (APO) Mode *(Recommended)*
1. Launch **XYZ-Audio Control**, select your physical microphone in **Input Mic**, and switch `Routing Mode` to **`Direct Mic (APO)`**.
2. Click **`Install APO on Mic`** once (automatically backs up your mic's factory FX settings, installs `XYZAudioAPO.dll` + AI runtime, and restarts Windows Audio Service).
3. Choose a preset (such as **`Clear Voice`** or **`Low Mic Rescue`**), aim for the green **`-14 YT/TT`** zone while speaking, and pick your **real physical microphone** directly in any app! You can even close XYZ-Audio Control and your voice processing stays active.

### Option B — Virtual XYZ (Cable) Mode
1. Switch `Routing Mode` to **`Virtual XYZ (Cable)`** (`Setup` installs `XYZ Virtual In/Out` automatically; on `Portable`, click **`Setup XYZ Virtual`** once).
2. Enable **`[ROUTE ON]`** and **`Lock Vol: ON`**.
3. Select **`XYZ Virtual Out (VB-Audio Virtual Cable)`** as the **Input / Microphone Device** in your target app and disable automatic gain control in that app.

---

## Support

- **Ko-fi:** [https://ko-fi.com/glickko](https://ko-fi.com/glickko)
- **Discord:** [https://discord.com/users/433936580701454347](https://discord.com/users/433936580701454347)

> Distributed as closed-source freeware (`All Rights Reserved`).
