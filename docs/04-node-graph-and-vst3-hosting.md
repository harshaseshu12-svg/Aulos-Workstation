# 4. Modular Node Graph & VST3 Hosting

The **Node Graph** turns Aulos Workstation into an in-process modular **VST3** rack right inside MuseScore Studio 4 or any DAW.

> **VST3 Hosting Only:** Built-in third-party plugin hosting supports **VST3 plugins only** (macOS, Windows, and Linux). Audio Units (AU) are not supported. `Aulos Workstation.vst3` is automatically skipped during scanning to prevent self-recursion.

---

## Graph Architecture (35 Nodes, 5 Pin Types)

- **Fixed I/O & Engine Nodes:**
  - `Audio In` (`kNodeAudioIn = 0`) — Receives host stereo audio + `Bus A–D` receive + incoming host MIDI events.
  - `FX 1` – `FX 32` (`kNodeSlotBase = 1..32`) — Up to **32 hosted VST3 plugin slots**.
  - `3D Spatial` (`kNodeSpatial = 33`) — Runs the 3D binaural / HOA3 spatializer.
  - `Audio Out` (`kNodeAudioOut = 34`) — Outputs final mix to MuseScore / your DAW.
- **5 Per-Pin Signal Types:**
  - `L` (`kPinAudioL`, Cyan) — Left audio
  - `R` (`kPinAudioR`, Blue) — Right audio
  - `SC` (`kPinSidechain`, Orange) — Sidechain audio input
  - `M` (`kPinMIDI`, Green) — MIDI event stream (`IEventList`)
  - `CV` (`kPinModCV`, Purple) — Modulation CV

Multiple cables can **sum** into any input pin or **split** out of any output pin.

---

## Wiring & Toolbar Controls

- **`+ Add Plugin Node`:** Reveals the next available FX slot (`FX 1..32`) on the canvas and selects it in the inspector.
- **Auto-Wiring:** Selecting a VST3 plugin in an un-wired slot automatically splices it into `Audio In → FX → 3D Spatial` (and wires `Audio In:M → FX:M` for MIDI).
- **Manual Wiring:** Click any output pin circle, then click any target input pin circle to draw a bezier cable.
- **`Auto-Layout` / `Reset Cables`:** Re-arranges nodes neatly or restores the default `Audio In → 3D Spatial → Audio Out` stereo routing.
- **`Bus Send` / `Bus Recv`:** Route this track's audio to or from shared cross-track **`Bus A–D`**.

---

## FX Inspector & Native `Open UI`

Select any `FX` node on the canvas to open its **FX Inspector**:
- **Google-Style Search & Picker:** Filter installed VST3 plugins (`vst3:`, `-exclude`, multi-word, or fuzzy matching).
- **`Active` / `Solo` / `Remove`:** Bypass, solo, or remove the node and its cables.
- **`Open UI`:** Opens the third-party VST3 plugin's native editor window:
  - **macOS:** Cocoa `NSWindow` (`kPlatformTypeNSView`), supporting both single-component and separate-component VST3 plugins (e.g., `dearVR PRO 2.vst3`) with `IHostApplication`, `IComponentHandler`, `IConnectionPoint`, and initial state sync.
  - **Windows:** Top-level Win32 `HWND` (`kPlatformTypeHWND`).
  - **Linux / Chromebook:** Top-level X11 window (`kPlatformTypeX11EmbedWindowID`).
- **`Wet/Dry` & `Gain`:** Equal-power dry/wet blend (`0–100%`) and output trim (`0.00x–2.00x`).
- **Live Plugin Parameters:** Scrollable parameter sliders exposed directly from the hosted VST3's `IEditController`.

---

## MIDI Routing, Surround Negotiation & DAG PDC

1. **Per-Pin MIDI Routing (`HostEventList`):**
   - Incoming Note On/Off, Poly Pressure, CC, and Pitch Bend events from MuseScore or your DAW are queued into a lock-free `HostEventList` (`256` events/block) and routed along `MIDI` cables (`kPinMIDI`) into hosted VST3 plugins (`pd.inputEvents` / `pd.outputEvents`).
2. **Multi-Channel / Surround Bus Negotiation (up to 16ch):**
   - On load, `loadVST3Locked()` negotiates `kStereo`, `k71_4`, `k51`, `kAmbi3rdOrderACN`, or `kMono` via `setBusArrangements` / `getBusArrangement`, allocates up to `16` channel buffers, and folds surround outputs cleanly down to stereo for the graph.
3. **DAG Plugin Delay Compensation (PDC):**
   - Queries `IAudioProcessor::getLatencySamples()` on every active hosted VST3 plugin.
   - Computes cumulative arrival latencies across Kahn's topological execution order, inserts pre-allocated per-edge `PdcDelayLine` ring buffers on faster/parallel branches so parallel splits remain phase-accurate, and reports total graph latency to MuseScore/your DAW via `getLatencySamples()`.
