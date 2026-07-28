# ⚡ HANSI ZOE AI GOGGLES

![ESP32-S3](https://img.shields.io/badge/ESP32--S3-E7352C?style=flat&logo=espressif&logoColor=white)
![PlatformIO](https://img.shields.io/badge/PlatformIO-FF7F00?style=flat&logo=platformio&logoColor=white)
![NimBLE](https://img.shields.io/badge/BLE-NimBLE-blue?style=flat)
![LVGL](https://img.shields.io/badge/UI-LVGL_8.4-purple?style=flat)
![Status](https://img.shields.io/badge/Status-Firmware_complete_·_Hardware_build_in_progress-FFD166?style=flat)
![License: MIT](https://img.shields.io/badge/License-MIT-58a6ff?style=flat)

**DIY AI-Powered Smart Goggles with ESP32-S3, GPT-4o Vision, and HUD Display**

*Inspired by Hange Zoe from Attack on Titan*

---

## Project Status

**Software-first development.** The full stack is written and testable today: both firmware targets compile under PlatformIO, and the companion app runs end-to-end in **Demo Mode** using a webcam as the simulated camera — Scout, Babel, and Titan modes are fully functional without any hardware.

The physical build is underway. Everything it needs is in the repo: the bill of materials below, the 3D-printable mount (`hardware/hansi_mount_v2.scad`), the wiring diagram (`hardware/wiring_diagram.svg`), and the step-by-step assembly guide.

| Layer | Status |
|-------|--------|
| Goggles firmware (camera, mic, VAD, BLE server) | ✅ Written, compiles |
| HUD firmware (LVGL, BLE client) | ✅ Written, compiles |
| Companion app (AI router, RAG, STT/TTS) | ✅ Functional in Demo Mode |
| 3D mount, wiring diagram, assembly guide | ✅ Designed |
| Physical prototype | 🔧 Build in progress |

---

## What Is This?

Open-source smart goggles designed to give you real-time AI vision, instant translation, a voice assistant, and an AR heads-up display — all for under 150 EUR.

Point the goggles at anything. The AI tells you what it sees, translates text in 12+ languages, answers your questions with full conversational memory, and projects the results onto a tiny prism display in your field of view.

## Features

**Scout Mode** — Point at objects, components, text, or scenes. GPT-4o Vision identifies everything in 2-4 seconds. Includes OCR, technical component identification, and navigation sub-modes.

**Babel Mode** — Real-time translation from 12+ languages. Works on signs, documents, menus, or spoken language. Auto-detects source language. TTS reads the translation aloud.

**Titan Mode** — Hands-free conversational AI with RAG memory. Ask questions, get spoken answers. Hansi remembers past observations and can answer "What did I see earlier?" using vector similarity search.

**Survey Mode** — Automatic life-logging. Captures and AI-describes your surroundings every 10 seconds. Builds a searchable memory archive.

**Combat Mode** — Navigation with landmark detection and HUD waypoints (experimental).

## Architecture

```
┌─────────────────┐      BLE       ┌─────────────────┐      API      ┌──────────┐
│  XIAO ESP32-S3  │◄──────────────►│   Phone App     │◄────────────►│  AI Cloud │
│  Camera + Mic   │  Image/Audio   │  (Companion)    │  Vision/STT  │  GPT-4o   │
│  VAD + BLE      │  Status/Cmd    │  AI Router      │  TTS/Embed   │  Claude   │
│                 │                │  RAG Memory     │              │  Groq     │
└────────┬────────┘                └─────────────────┘              └──────────┘
         │ BLE (HUD relay)
┌────────▼────────┐
│ T-Glass V2 HUD  │
│ 126x126 AMOLED  │
│ Prism Display   │
└─────────────────┘
```

## Hardware (~150 EUR)

| Component | Model | Cost |
|-----------|-------|------|
| Base Frame | Uvex Flex Seal OTG Goggles | 15 EUR |
| Compute | Seeed XIAO ESP32-S3 Sense | 14 EUR |
| HUD Display | LILYGO T-Glass V2 (AMOLED + Prism) | 48 EUR |
| Battery | LiPo 3.7V 1000mAh | 5 EUR |
| Misc | Wires, connectors, 3D print, paint | ~30 EUR |

## Firmware Engineering

The interesting problems live in the 1,200 lines of firmware. Highlights, all verifiable in `firmware/`:

**Dual-target PlatformIO build** — One repo, two boards, two memory architectures. The XIAO ESP32-S3 Sense (camera unit) builds with 8 MB flash and octal-SPI PSRAM (`qio_opi`, incl. the `-mfix-esp32-psram-cache-issue` errata workaround); the T-Glass V2 (HUD) builds with quad-SPI PSRAM and an LVGL 8.4 stack pinned to 16-bit color with byte swap for the AMOLED controller.

**Custom BLE GATT design (NimBLE)** — 11 characteristics across two roles: 7 on the goggles server (image data/size, audio, command, status, voice data, voice control) and 4 relayed to the HUD client (text, mode, status, alerts). Voice recordings are streamed as chunked WAV: a hand-built 46-byte RIFF header packet, then 510-byte notify chunks straight out of the ring buffer — no heap allocation on the hot path.

**Energy-based Voice Activity Detection** — I2S PDM mic at 16 kHz/16-bit mono feeding a 256 KB ring buffer (16 s of audio). VAD runs on 512-sample frames (32 ms) with smoothed RMS energy against a threshold, a ~800 ms silence cutoff to end capture, and 300 ms min / 15 s max speech bounds. Three input modes: push-to-talk, hands-free (VAD-triggered), continuous.

**Adaptive camera configuration** — esp32-camera at 20 MHz XCLK, JPEG output. At boot the firmware probes for PSRAM: if present, VGA at quality 12 with double-buffered frames in PSRAM; if not, it degrades gracefully to QVGA single-buffer in DRAM instead of crashing.

**Explicit state machines** — Three enums drive the system (`Mode` ×6, `VoiceMode` ×3, `VoiceState` ×6) with state transitions notified over BLE so the phone app and HUD stay consistent — same monotonic-state philosophy as my trading systems.

---

## Software

**Firmware** (C/C++ Arduino):
- `hansi_goggles_v3.ino` — Camera unit with VAD, BLE server, HUD relay
- `hansi_hud_v2.ino` — T-Glass LVGL display with BLE client

**Companion App** (HTML5/JS):
- `hansi_companion_v4.html` — Multi-provider AI, Whisper STT, TTS, RAG memory, Babel translation

## Quick Start

1. Flash `hansi_goggles_v3.ino` to XIAO ESP32-S3 Sense
2. Flash `hansi_hud_v2.ino` to LILYGO T-Glass V2
3. Open `hansi_companion_v4.html` in Chrome
4. Enter your OpenAI API key
5. Click BLE → Connect to "HansiGoggles"
6. Select a mode and start exploring

No goggles yet? Use **Demo Mode** — it uses your webcam as a simulated camera.

## API Costs

| Service | Cost | Usage |
|---------|------|-------|
| GPT-4o-mini Vision | ~$0.0004/image | Scout, Babel |
| Whisper STT | ~$0.006/min | Voice input |
| Embeddings (256d) | ~$0.00002/1K tokens | RAG memory |
| Browser TTS | Free | Voice output |
| Groq Llama 3.3 | Free (30 req/min) | Titan chat |

Typical session cost: **$0.05-0.15/hour**

## Build Guide

See [docs/assembly_guide.md](docs/assembly_guide.md) for the complete step-by-step build with wiring, 3D printing, firmware flashing, and Hansi Zoe aesthetic finishing.

## Tech Stack

ESP32-S3, NimBLE, LVGL, I2S PDM, FreeRTOS, Web Bluetooth, Web Audio API, Web Speech API, OpenAI API, Anthropic API, Groq API, OpenSCAD, PlatformIO

## License

MIT — Build your own, modify freely, share with others.

---

*Built by Sola — TH Nurnberg B-AMP — AlgoSphere Quant — 2026*

*"If you don't try, you'll never know." — Hange Zoe*
