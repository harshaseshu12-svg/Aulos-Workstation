# Aulos Workstation 4.5 — Complete Handbook

Welcome to the official handbook for **Aulos Workstation 4.5** (VST3 & macOS AU Studio Plugin) and the **Aulos Workstation Companion** (MuseScore QML Plugin).

> **Universal Compatibility:** Aulos Workstation 4.5 ships as a standard **VST3** plugin and a native **macOS Audio Unit (`AU`, `auval`-validated)** that works in **Logic Pro**, **GarageBand**, **any VST3-compatible DAW** (Reaper, Ableton Live, Cubase, Nuendo, FL Studio, Studio One, Bitwig, Ardour, and more), as well as **MuseScore Studio 4** on **macOS (Universal Apple Silicon + Intel)**, **Windows (x64)**, and **Linux (`x86_64` & `ARM64` / Chromebook Crostini)**.

---

## What's Inside the Ecosystem

Aulos Workstation consists of two tightly integrated tools that ship together:

1. **Aulos Workstation 4.5 (`Aulos Workstation.vst3` & `Aulos Workstation.component`)**
   - **3D Spatial Engine:** Binaural HRTF and 3rd-Order Ambisonics (`HOA3`, 16-channel ACN/SN3D) spatialization with drawable XY/Z paths, Latch recording, `Bar.Beat` anchors, and `G0/G1/G2/G3` G-Code import/export.
   - **32-Slot Per-Pin Modular VST3 Rack:** Host up to 32 third-party **VST3** plugins in-process (**VST3 hosting only**), wire custom `L`, `R`, `Sidechain`, `MIDI`, and `Mod CV` cables, open native third-party editor windows (`Open UI`), negotiate multi-channel surround buses, and keep parallel paths phase-aligned with **DAG Plugin Delay Compensation (PDC)**.
   - **Modulation Matrix & Drawable MSEG:** 16 any-to-any modulation routes driven by a drawable beat-synced MSEG curve, Tempo LFO, Audio Envelope/Transient followers, MIDI CC/Velocity/PitchBend, hosted FX parameters, and 4 shared cross-track buses (`Bus A–D`).
   - **Local ONNX Spotlight Assistant:** Offline INT8-quantized Transformer (`aulos_workstation_intent_int8.onnx`) for natural-language control of staging, modulation, plugin loading, and export.
   - **Eclipsa Audio / IAMF Export:** Capture and export 16-channel 32-bit IEEE float HOA3 WAV + `.eclipsa_iamf.json` manifests.

2. **Aulos Workstation Companion (`AulosWorkstationCompanion.qml`)**
   - A MuseScore Studio 4 QML dialog plugin that scans your entire score (`curScore.parts`), stages every instrument on an **interactive 2D orchestra stage**, applies ensemble seating presets, extracts rehearsal-mark `Bar.Beat` anchors and `pp–fff` dynamic MSEG curves, configures `Bus A–D` routing, and exports `aulos_score_sync.json` so every VST3 instance in your score stays in sync.

---

## License & Official Links

- **License:** Freeware (free for personal and commercial use; proprietary closed-source).
- **Online Handbook (GitBook):** [aulos-creator-suite.gitbook.io/aulos-creator-suite-docs](https://aulos-creator-suite.gitbook.io/aulos-creator-suite-docs/)
- **Public Releases & Trailer:** [github.com/harshaseshu12-svg/Aulos-Workstation](https://github.com/harshaseshu12-svg/Aulos-Workstation/releases/tag/v4.4.0)
- **MuseScore Discussion Thread:** [musescore.org/en/node/397948](https://musescore.org/en/node/397948)
