# Aulos Workstation 4.5

**Works with ANY VST3-compatible DAW** (Reaper, Ableton Live, Cubase, Nuendo, FL Studio, Studio One, Bitwig, Ardour, and more), **Logic Pro & GarageBand (native macOS Audio Unit)**, **as well as MuseScore Studio 4.**

**Complete GitBook Handbook:** [aulos-creator-suite.gitbook.io/aulos-creator-suite-docs](https://aulos-creator-suite.gitbook.io/aulos-creator-suite-docs/)

> [!IMPORTANT]
> **Universal VST3 & Audio Unit Compatibility:** Although originally inspired by MuseScore Studio 4's workflow gaps, **Aulos Workstation 4.5** is a standard **VST3** and **macOS Audio Unit (`AU`)** plugin that drops into **any DAW, Logic Pro, GarageBand, or VST3 host** on macOS, Windows, and Linux—giving every DAW 3D Binaural & 3rd-Order Ambisonics (HOA3 / Eclipsa IAMF) spatialization, a 32-slot per-pin modular VST3 node router (VST3 hosting only) with **One-Click FX Freeze**, cross-track Bus A–D sidechaining, **Score Timeline (`Bar 1..N`)** & drawable MSEG automation, and a local ONNX studio assistant.

### Official Trailer (1080p)

*(Click the speaker icon on the player to unmute — GitHub mutes README videos by default.)*

https://github.com/user-attachments/assets/625f1eee-90c2-4fcc-9bb6-55d522633331

---

## 1. The Problem Aulos Workstation Solves

Scorewriters like **MuseScore Studio 4** have made huge leaps in playback realism, yet composers and orchestrators still hit four hard walls when trying to mix or spatialize a score directly inside MuseScore:

1. **No 3D Spatial / Binaural / Ambisonics Engine:** MuseScore's mixer only offers flat stereo L/R panning. Placing sections overhead, behind the listener, or along smooth 3D trajectories—or exporting to **Eclipsa Audio / IAMF (3rd-Order Ambisonics)**—normally requires bouncing stems out to Reaper or Nuendo.
2. **No VST3 Parameter Automation Lanes:** MuseScore 4 does not yet have DAW-style automation curves for VST3 parameters (a long-standing community request, e.g., MuseScore Issue `#19490`). You cannot draw a measure-by-measure filter sweep or reverb swell natively.
3. **No Inter-Track Sidechain or Aux Routing:** MuseScore's mixer supports per-channel inserts, but has no cross-track sends or sidechain inputs—so one instrument (e.g., Timpani) cannot duck or modulate an effect on another track (e.g., Strings).
4. **No Modular FX Chaining or Parameter Linking:** Each mixer slot is a rigid serial insert with no way to split/sum signals, cross-wire Left/Right channels, or link an envelope follower / LFO to a third-party plugin knob.

---

## How to Get Audio Automation Entirely Within MuseScore

To get full **MuseScore automation** (volume/gain swells, pan/3D movement, track muting, and third-party VST3 parameter curves) entirely inside **MuseScore Studio 4** without exporting stems to a DAW:

1. **Insert Aulos Workstation 4.4** onto any track's Audio FX slot in the MuseScore Mixer.
2. Open the **Mod Matrix** tab and draw a beat-synced **MSEG automation curve** (or pick **Tempo LFO**, **Audio Envelope**, **MIDI CC1/CC11**, or **Bus A–D Env**).
3. Route that curve to **3D Azimuth/Elevation/Distance/Room** or any **hosted VST3 plugin parameter**—or use **Aulos Workstation Companion (QML)** to convert your score's `pp–fff` dynamics and rehearsal marks into automation curves automatically.

---

## 2. How Aulos Workstation Solves It

Aulos Workstation 4.5 embeds a complete, self-contained **desktop studio workspace** inside a single `.vst3` or `.component` (AU) plugin insert:

- **Timecode-Locked 3D Spatializer (`BinauralDSP` + `HOA3` + `MagLS`):** Reads MuseScore's `ProcessContext` (`tempo`, `projectTimeMusic`, `timeSigNumerator/Denominator`) or Logic Pro's `HostCallbacks` to lock 3D paths, LFOs, and MSEGs directly to your score's **Bar.Beat** grid—with custom **`.sofa` / `.wav` HRIR loading**, **MagLS** dual-band binaural decoding, and **10 AutoEq / Harman headphone calibration curves**.
- **ITU-R BS.1770-4 Loudness & Phase Scopes:** Live **Short-Term / Integrated LUFS**, **LRA**, **4× oversampled True Peak (`dBTP`)**, **Phase Correlation**, and a real-time **Goniometer** scope built into the studio meter bar.
- **Topological Per-Pin Audio Graph (`ModularFXRack`):** Hosts up to **32 simultaneous VST3 plugins** (VST3 hosting only) with individual `L`, `R`, `SC` (Sidechain), `MIDI`, and `CV` pins, multi-cable summing/splitting, equal-power Wet/Dry mixing, Gain, Solo, **One-Click FX Freeze**, **MIDI CC1/CC11 Expression & Keyswitch Injector** (for Kontakt/BBCSO/SINE), and cycle-guarded topological execution.
- **In-Process Cross-Track Bus (`SharedCrossTrackBus A–D`):** Because MuseScore loads all VST3 instances in the same process, any `Aulos Workstation` instance can publish audio + envelope peaks to lock-free `Bus A–D` for inter-track sidechain ducking, aux processing, and **One-Click Bus A–D Multi-Stem WAV Export**.
- **Local INT8 ONNX Intent & Slot Engine (`IntentEngine`):** A compact **472.7 KB** INT8-quantized Transformer encoder runs locally via **ONNX Runtime** (`< 1 ms` CPU inference, strictly off the audio thread) to turn natural commands in the Home **Spotlight** bar into structured actions, paired with a live fuzzy parameter resolver that inspects whatever third-party plugins you have loaded.
- **Self-Contained State (`AUT4` & `.aulos`):** Saves your 3D keyframes, 32 FX slots + their normalized knob values, per-pin cables, 16 modulation routes, custom MSEG curve, Bus A–D routing, and all 142 audiophile settings directly inside your `.mscz` score—or exports them as portable `.aulos` patch files.

---

## 3. User's Manual

### Installation

Download the latest release from [**Releases (`v4.5.0`)**](https://github.com/harshaseshu12-svg/Aulos-Workstation/releases/tag/v4.5.0):

| Platform | Package | Where to Install |
| :--- | :--- | :--- |
| **macOS (`Universal: arm64 + x86_64`, VST3 + AU)** | `Aulos-Workstation-4.5-macOS-Universal.dmg` | Drag `Aulos Workstation.vst3` → `VST3`, `Aulos Workstation.component` → `Components` (Logic Pro / GarageBand) |
| **macOS (`Universal: arm64 + x86_64`, VST3)** | `Aulos-Workstation-4.5-macOS-Universal.vst3.zip` | Unzip to `~/Library/Audio/Plug-Ins/VST3/Aulos Workstation.vst3` |
| **macOS (`Universal: arm64 + x86_64`, AU)** | `Aulos-Workstation-4.5-macOS-Universal.component.zip` | Unzip to `~/Library/Audio/Plug-Ins/Components/Aulos Workstation.component` |
| **Windows (`x86_64`, Beta)** | `Aulos-Workstation-4.4-Windows-Setup.exe` | Run installer → `C:\Program Files\Common Files\VST3\Aulos Workstation.vst3` |
| **Windows (`x86_64` Portable, Beta)** | `Aulos-Workstation-4.4-Windows-x64.vst3.zip` | Unzip to `C:\Program Files\Common Files\VST3\Aulos Workstation.vst3` |
| **Linux (`x86_64`, Beta)** | `Aulos-Workstation-4.4-Linux-x86_64.vst3.tar.gz` | Extract to `~/.vst3/Aulos Workstation.vst3` |
| **Linux (`ARM64`, Beta)** | `Aulos-Workstation-4.4-Linux-ARM64.vst3.tar.gz` | Extract to `~/.vst3/Aulos Workstation.vst3` |

> **macOS Gatekeeper Note:** The macOS build is ad-hoc signed. If macOS blocks or warns on first load, run:
> ```bash
> xattr -cr ~/Library/Audio/Plug-Ins/VST3/"Aulos Workstation.vst3" ~/Library/Audio/Plug-Ins/Components/"Aulos Workstation.component"
> ```
> Then open **Logic Pro / GarageBand** (**Audio Units → Aulos → Aulos Workstation**), **any VST3-compatible DAW** (Reaper, Ableton Live, Cubase, Nuendo, FL Studio, Studio One, Bitwig, Ardour, etc.), or **MuseScore Studio 4**, and insert **Aulos Workstation** on any track or bus.

---

### Top Bar & Home Spotlight
- **Navigation:** Use `‹` / `›` (Back/Forward), `Home`, or the quick workspace tabs (`Spotlight`, `3D Stage`, `Node Graph`, `Mod Matrix`, `Settings`). The top-right LED meter shows live **Input L/R** (green) and **Output L/R** (cyan) levels.
- **Spotlight Command Bar (Home Screen):** Type natural commands or Google-style searches and press `Enter` (a live preview pill underneath shows the parsed action and latency before you run it):
  - *Stage:* `"Put the strings up high and wide"` · `"Move behind and close"`
  - *Modulation:* `"Link LFO 1 to the filter cutoff"` · `"Route envelope 2 to vocal air"`
  - *Plugins & Routing:* `"Load reverb on FX 2"` · `"Wire FX 1 before 3D Spatial"`
  - *Settings & Navigation:* `"Set oversampling to 4x"` · `"Open node graph"`
- **Home Footer:** Includes **1-Click Factory Presets** (*Concert Hall Strings*, *Overhead Choir*, *Orbiting Synth*, *Intimate Vocal*, *360° Doppler Flyby*) and **Save Patch... / Load Patch...** (`.aulos`).

---

### 3D Spatial Stage
- **Camera Controls:** Drag empty space to orbit, `Option+Drag` (or Middle-drag) to pan, scroll wheel to zoom, and `Reset Camera` to re-center.
- **Interaction Modes** *(highlighted cyan when active)*:
  - **Move Orb:** Drag the source orb in 3D space.
  - **Predraw XY:** Sketch a horizontal spatial trajectory around the listener.
  - **Draw Z (Vertical):** Sketch vertical elevation paths (overhead/underneath).
  - **Latch Record:** Record live orb movement in real time during playback.
- **Bar.Beat Anchors:** Click any point along a drawn path to open the floating **Bar.Beat + Ext** pill. Enter a musical position (e.g. `5.1` for Bar 5 Beat 1) and click **Pin**—Aulos Workstation automatically re-times the path at constant spatial speed between anchors.
- **G-Code & Transport:** `Load G-Code...` / `Save G-Code...` import/export standard `G0`/`G1`/`G2`/`G3` trajectories. Toggle **Loop Path**, **Sync MuseScore**, or **Undo** at any time.

---

### Per-Pin Node Graph & FX Rack
- **Adding & Loading Plugins:** Click **`+ Add Plugin Node`** (up to 32 nodes). Select any node to inspect it on the right. Use the **Google-style search bar** (supports `vst3:`, `-exclude`, multi-word queries, and fuzzy matching) or browse the **VST3** plugin dropdown (**VST3 hosting only**). Plugins load asynchronously so heavy libraries won't freeze the UI.
- **Auto-Wiring & Per-Pin Cables:** Newly loaded plugins are automatically spliced into `Audio In → FX → 3D Spatial`. To customize routing, drag from any output pin (`L`, `R`, `MIDI`) to any input pin (`L`, `R`, `SC`, `MIDI`, `CV`). Multiple cables can sum into the same pin or split out of any pin. **Right-click** any cable to delete it.
- **Per-Node Mixing:** Adjust **Active**, **Solo**, **Wet/Dry**, **Gain**, or click **Open UI** to pop open the third-party plugin's native editor window.
- **Cross-Track Bus (`Bus A–D`):**
  1. On Track 1 (e.g., Drums), set **`Bus Send`** in the Node Graph toolbar to `Send → Bus A`.
  2. On Track 2 (e.g., Strings), either set **`Bus Recv`** to `Recv ← Bus A` (aux audio receive) **or** select **`Bus A Env`** in the Mod Matrix for pure envelope sidechain ducking.

---

### Modulation Matrix & Drawable MSEG
- **Drawable MSEG / Automation Lane:** At the top of **Mod Matrix**, click anywhere on the beat grid to add breakpoints, drag points to shape your curve, and **right-click** a point to remove it.
- **Any-to-Any Routing (Up to 16 Routes):** Click **`+ Add Mod Route`**. Pick any Source (`Tempo LFO`, `MSEG Curve`, `Audio Env`, `Transient`, `MIDI CC1/CC11/Velocity/PitchBend`, `Bus A–D Env`, `Path Ext`, or any hosted FX parameter) and any Target (Spatial `Azimuth`/`Elevation`/`Distance`/`Spread`/`Room`, `FX [Wet/Dry Mix]`, `FX [Output Gain]`, or any hosted FX parameter).
- **Live Parameter Detect:** Click **`Detect`** next to a slot, wiggle a knob in the third-party plugin's UI, and Aulos Workstation binds that exact parameter ID automatically.

---

### Eclipsa (IAMF / HOA3) Export & 142 Audiophile Settings
- **Eclipsa 16ch HOA3 Export:** In **3D Stage** or **Settings**, click **Toggle Capture**, play through your MuseScore section, then click **Export Eclipsa (16ch)...** to write a 16-channel `ACN`/`SN3D` 3rd-order Ambisonics WAV alongside an `.eclipsa_iamf.json` mix presentation manifest.
- **142 Sorted Settings:** Filter by category (*Binaural & HRTF*, *Room & Reflections*, *HOA3 & Eclipsa*, *DSP & Precision*, *Modular Host*, *Timecode & Mod*, *Creator UI*) or use the Google-style search bar.

---

## 4. Building from Source & Known Limitations
- **macOS (`arm64`):** Run `./vst3_spatial/build_and_install.sh` (requires ONNX Runtime in `vst3_spatial/third_party/onnxruntime`).
- **Cross-Platform CI:** See [`.github/workflows/build_cross_platform.yml`](.github/workflows/build_cross_platform.yml) and [`CMakeLists.txt`](CMakeLists.txt).
- **Known Limitations:**
  - Third-party plugins run in-process inside MuseScore; unstable or DRM-locked third-party VST3s can crash the host if loaded.
  - Windows & Linux builds are cross-compiled (`zig c++` + Dear ImGui) and marked **beta** pending native hardware testing.

---

## 5. Under the Hood: Complete Technical Internals

This section documents every subsystem inside **Aulos Workstation 4.4** down to its DSP math, graph topology, thread boundaries, and file formats.

**Quick Index:**
[5.1 VST3 Lifecycle & Bus Negotiation](#51-vst3-lifecycle--bus-negotiation) ·
[5.2 Host Timecode & Bar.Beat Retiming](#52-host-timecode--barbeat-retiming) ·
[5.3 3D Binaural DSP Engine](#53-3d-binaural-dsp-engine) ·
[5.4 3rd-Order Ambisonics & Eclipsa Export](#54-3rd-order-ambisonics-hoa3--eclipsa-export) ·
[5.5 Per-Pin Modular Audio Graph](#55-per-pin-modular-audio-graph) ·
[5.6 Modulation Matrix & Cross-Track Bus](#56-modulation-matrix--cross-track-bus) ·
[5.7 Local ONNX Spotlight Engine](#57-local-onnx-spotlight-engine) ·
[5.8 UI, Persistence & 142 Settings](#58-ui-persistence--142-audiophile-settings)

### 5.1 VST3 Lifecycle & Bus Negotiation
- **Entry & Factory (`MuseScore3DSpatialVST3.cpp`):** Exposes a standard Steinberg VST3 factory registering `Aulos Workstation 4.4` (category `Spatial`) with paired `AudioEffect` processor and `EditController` views.
- **Dynamic Speaker Arrangements (`setBusArrangements`):**
  - **Accepted Inputs:** `kMono`, `kStereo`, `k71_4`, `kAmbi1stOrderACN` (4 ch), `kAmbi2cdOrderACN` (9 ch), and `kAmbi3rdOrderACN` (16 ch).
  - **Negotiated Outputs:** `kStereo` (binaural stereo) or `kAmbi3rdOrderACN` (16-channel 3rd-order Ambisonics).
- **Sample-Rate & Block-Size Adaptation (`setupProcessing`):** Accepts any positive `setup.sampleRate` from the host (defaulting to `44100.0 Hz` only if `<= 0`) and propagates it to `BinauralDSP`, timecode math, Eclipsa capture, and all hosted AU/VST3 sub-plugins.

### 5.2 Host Timecode & Bar.Beat Retiming
- **Host Transport Sync:** Each audio block inspects `ProcessContext` (`tempo`, `projectTimeMusic`, `projectTimeSamples`, `timeSigNumerator`, `timeSigDenominator`). When transport is stopped or unavailable, time advances smoothly via `numSamples / sample_rate_`.
- **Arc-Length Bar.Beat Anchors:** Keyframes store `(x, y, z)` coordinates plus optional musical `bar.beat` anchors. Between any two pinned anchors, `SpatialState::evaluateAtBeat()` interpolates along cumulative path arc length so the virtual sound source travels at constant spatial velocity across uneven measure spans.
- **G-Code Path Engine:** Parses `G0`, `G1`, `G2`, `G3`, `G21` (millimeters), and `G90` (absolute coordinates) to import/export 3D trajectories (including vertical Z-axis elevation moves).

### 5.3 3D Binaural DSP Engine
Implemented in `BinauralDSP` (`vst3_spatial/SpatialEngine.hpp`):
1. **ITD (Interaural Time Difference):** Uses the Woodworth spherical-head model (`kHeadRadiusM = 0.0875 m`, `kSpeedOfSound = 343.0 m/s`):
   - $\text{ITD} = \frac{0.0875}{343.0} \cdot (|\theta| + \sin|\theta|)$
   - Converted to fractional samples (`itd_sec * sample_rate_`, clamped to `kHist - 2` where `kHist = 128`) and applied via interpolated delay lines.
2. **ILD & Head Shadowing:** Azimuth-dependent near/far-ear gain (`1.0 + 0.15 * |x|`) plus rear-hemisphere low-pass softening.
3. **Pinna Elevation & Front/Back EQ:** Dual-channel peaking biquad filters (`pinna_elev_l/r` at `Q = 1.8`, `pinna_fb_l/r` centered at `4800 Hz`, `Q = 1.1`) dynamically recalculated from elevation/front-back angle and `sample_rate_`.
4. **Distance & Stereo Spread:** Inverse-distance gain `1.5 / (0.5 + clamp(distance_m, 0.5, 10.0))` and dual-ear stereo spread (`±spread_deg * 0.5`) summed with `std::tanh(0.707f * ...)`.
5. **6-Tap Early Reflections:** Directional cross-fed early reflections (`310, 670, 1130` and `390, 790, 1290` base sample taps scaled by `sample_rate_ / 44100.0` and distance, clamped to `kERMaxDelay = 4096`) with one-pole damping (`0.32f`) and soft saturation.

### 5.4 3rd-Order Ambisonics (HOA3) & Eclipsa Export
- **ACN / SN3D Encoding (`kHOA3Channels = 16`):** `ComputeACNSN3DWeights(azimuth_deg, elevation_deg, out_w[16])` computes 3rd-order spherical harmonics weights in ACN channel order with SN3D normalization.
- **Live HOA3 Bus / Decoder:** If the host opens a 16-channel `kAmbi3rdOrderACN` output bus, audio is encoded directly into 16 Ambisonics channels; if the host feeds 4/9/16-channel HOA on input, `hoa_decoder_.decodeToStereo()` renders it to binaural stereo.
- **Capture & Offline Eclipsa Export:** When **Capture** is armed (`capture_active`), `appendCapture()` records up to `48000 * 600` samples (10 minutes) of mono-summed input during playback or MuseScore Audio Export. `ExportEclipsaHOA3FromMono()` then writes a 16-channel 32-bit IEEE float WAV alongside an `.eclipsa_iamf.json` manifest.

### 5.5 Per-Pin Modular Audio Graph
Implemented in `HostedFX.hpp` and executed in `MuseScore3DSpatialVST3.cpp`:
- **35 Graph Nodes (`kNumGraphNodes = 35`):** `0 = Audio In`, `1..32 = FX Slot 1..32` (`kNumFXSlots = 32`), `33 = 3D Spatializer`, `34 = Audio Out`.
- **5 Pin Types:** `Audio L (0)`, `Audio R (1)`, `Sidechain SC (2)`, `MIDI (3)`, `Mod CV (4)`. Multiple cables can sum into any input pin or split out of any output pin.
- **Cycle-Guarded Execution:** Each block runs Kahn's topological sort (`indeg[]` + queue) on the pre-allocated node buffers (`node_in_l_`, `node_in_r_`, `node_out_l_`, `node_out_r_`), preventing feedback loops while supporting per-node **Active**, **Solo**, **Wet/Dry** equal-power mix, and **Gain**.
- **In-Process Plugin Hosting:** Loads **VST3** bundles in-process on macOS, Windows, and Linux (VST3 hosting only; automatically skipping `Aulos Workstation.vst3` to prevent self-recursion).

### 5.6 Modulation Matrix & Cross-Track Bus
- **16 Any-to-Any Routes (`kNumModRoutes = 16`):** Each `ModRoute` maps any source (`Path Ext`, `Azimuth`, `Elevation`, `Distance`, `Audio Env`, `Transient`, `Tempo LFO`, `MSEG Curve`, `MIDI CC1/CC11/Velocity/PitchBend`, `Bus A–D Env`, or any hosted FX parameter) to any target (Spatial parameters, `FX Wet/Dry`, `FX Gain`, or any hosted FX parameter) with `min_norm`, `max_norm`, and `invert`.
- **Shared Cross-Track Bus (`SharedCrossTrackBus`):** Singleton holding 4 stereo buses (`Bus A–D`, up to `8192` frames/block) plus atomic `env_peak_` followers (`0.88f` release smoothing) using `std::try_to_lock` so instances on separate MuseScore/DAW tracks exchange sidechain audio and ducking envelopes without blocking the audio thread.

### 5.7 Local ONNX Spotlight Engine
Implemented in `IntentEngine.hpp` and trained via `vst3_spatial/model/train_export_intent_onnx.py`:
- **Model:** `aulos_workstation_intent_int8.onnx` (~473 KB INT8-quantized Transformer) + `vocab.txt` bundled in `Contents/Resources/`.
- **Execution:** Runs strictly off the audio thread via **ONNX Runtime** (`IntraOpNumThreads = 1`), classifying 7 `IntentKind` actions (`SetStage`, `BindModulator`, `LoadPlugin`, `WirePin`, `SetSetting`, `Navigate`, `ExportEclipsa`) and extracting BIO slots (`src_slot`, `tgt_slot`, `plg_slot`, `val_slot`).
- **Fuzzy Parameter Resolver:** Matches extracted parameter phrases live against all parameters exposed by the currently loaded third-party VST3 plugins.

### 5.8 UI, Persistence & 142 Audiophile Settings
- **Native / Cross-Platform UIs:** macOS uses native Cocoa + `NSOpenGLView` (`SpatialPlugView.mm`); Windows uses Win32 + DirectX 11 + Dear ImGui; Linux uses X11 + OpenGL 3 + Dear ImGui (`CrossPlatformPlugView.cpp`).
- **State & Patch Format:** Serializes all 3D keyframes, 32 FX slots + normalized parameters, per-pin graph edges, 16 modulation routes, MSEG breakpoints, Bus A–D settings, and 142 `AudiophileSettingsLibrary` options into the host's `.mscz`/DAW project state (`AUT4`) or portable `.aulos` patch files.
