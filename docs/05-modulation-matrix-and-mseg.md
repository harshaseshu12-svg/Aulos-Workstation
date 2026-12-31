# 5. Modulation Matrix, MSEG & Cross-Track Bus A–D

The **Mod Matrix** brings full DAW-style **MuseScore automation** to MuseScore Studio 4 and any VST3 host—allowing up to **16 simultaneous any-to-any modulation routes** per instance.

## How to Get Audio Automation Entirely Within MuseScore

1. Insert **Aulos Workstation 4.5** onto any track's Audio FX slot in MuseScore's Mixer.
2. Open **Mod Matrix**, shape your beat-synced **MSEG automation curve** or switch to **`Mode: Score Timeline`** (`Bar 1..N`, `16–256 Bars` non-looping full-score automation), and bind it (or **Tempo LFO**, **Audio Env**, **MIDI CC**, **Bus A–D Env**) to spatial parameters (`Azimuth`, `Elevation`, `Distance`, `Spread`, `Room`) or any hosted VST3 plugin knob.
3. Optionally run **Aulos Workstation Companion (QML)** to convert your score's `pp–fff` dynamics and rehearsal marks into MSEG curves and `Bar.Beat` anchors automatically.

---

## 1. Drawable MSEG & Score Timeline (`Bar 1..N`) Editor

At the top of **Mod Matrix** is a dual-mode drawable automation curve editor:
- **Mode: Loop MSEG:** Cycles across `0.25` to `16.0` quarter notes (**`MSEG Beats`**).
- **Mode: Score Timeline (`Bar 1..N`):** Maps non-looping automation across `16`, `32`, `64`, `128`, or `256` bars synced directly to your score's `Bar.Beat` position (select **`Score Timeline (Bar 1..N)`** as the Mod Matrix source).
- **Left-click empty grid:** Inserts a new breakpoint `(beat_phase, value)`.
- **Drag any breakpoint dot:** Shapes the curve smoothly across `0.25` to `16.0` quarter notes (**`MSEG Beats`**).
- **Right-click a breakpoint:** Removes it (the two endpoints remain anchored).
- **Musical Sync:** The MSEG phase locks to `projectTimeMusic` (`host_qn`) when the host provides musical time, or falls back to `path_clock_sec * host_tempo / 60.0`.
- **Tension:** Global segment curvature can be tuned via `mod_mseg_tension` in **Settings**.

---

## 2. Tempo LFO & Built-In Modulation Sources

### Tempo LFO
- **`LFO Beats` (`0.25` – `16.0` quarter notes):** Beat-synced oscillator period (e.g., `1.0` = quarter note, `4.0` = 1 bar).
- **Waveforms:** `Sine`, `Triangle`, and `Saw`.
- **Phase & Smoothing:** Configurable via `mod_lfo_phase_deg` and `mod_lfo_smooth_ms` in **Settings**.

### All 16 Built-In Modulation Sources

| Index | Source Name | Signal Behavior |
| :--- | :--- | :--- |
| `0` | **Path Ext** | Normalized progress (`0.0–1.0`) along the current 3D Stage trajectory |
| `1` | **Azimuth** | Current 3D Azimuth normalized from `-180°..+180°` to `0.0–1.0` |
| `2` | **Elevation** | Current 3D Elevation normalized from `-90°..+90°` to `0.0–1.0` |
| `3` | **Distance** | Current 3D Distance normalized from `0.5m..10.0m` to `0.0–1.0` |
| `4` | **Audio Env** | RMS envelope follower shaped by `Attack`, `Release`, and `Env Curve` |
| `5` | **Transient** | Fast peak minus slow envelope (`(peak - slow_env) * 3.0`) |
| `6` | **Tempo LFO** | Beat-synced Sine / Triangle / Saw oscillator |
| `7` | **MSEG Curve** | Live readout of your drawable MSEG envelope |
| `8` | **MIDI CC1** | Incoming Modulation Wheel (`CC 1`, `0–127` → `0.0–1.0`) |
| `9` | **MIDI CC11** | Incoming Expression (`CC 11`, `0–127` → `0.0–1.0`) |
| `10` | **MIDI Vel** | Last Note-On velocity (`0.0–1.0`) |
| `11` | **PitchBend** | 14-bit MIDI Pitch Bend (`0.0–1.0`, center `0.5`) |
| `12–15` | **Bus A–D Env** | Peak envelope follower from shared Cross-Track `Bus A`, `B`, `C`, or `D` |

*(On macOS, any parameter exposed by a loaded third-party VST3 plugin can also act as a Mod Source or Mod Target, and clicking **`Detect`** binds whichever knob you wiggle in the third-party plugin's UI.)*

---

## 3. Configuring the 16 Modulation Routes

Click **`+ Add Mod Route`** to reveal additional rows (up to `kNumModRoutes = 16`):
- **`En`:** Enables or mutes the route.
- **`Source` & `Target`:** Selects the modulation source and destination (`3D Azimuth`, `3D Elevation`, `3D Distance`, `3D Spread`, `3D Room`, **`MIDI CC1 (Mod Wheel)`**, **`MIDI CC11 (Expression)`**, or hosted FX parameters).
- **`Min` & `Max` (`0.00–1.00`):** Maps the `0..1` source range onto a custom output range (for example, `Min 0.30`, `Max 0.70` keeps panning subtle).
- **`Inv`:** Flips polarity (`1.0 - val`), essential for sidechain ducking.
- **Live Meter:** Shows the real-time modulated value each block.

---

## 4. Cross-Track Sidechain & Ducking (`Bus A–D`)

`SharedCrossTrackBus` is an in-process lock-free singleton holding **4 stereo audio + envelope buses (`Bus A`, `Bus B`, `Bus C`, `Bus D`)**, using `std::try_to_lock` so audio threads never block each other.

### Step-by-Step: Duck Strings Whenever Timpani Hits
1. On the **Timpani** track's Aulos Workstation instance, go to **Node Graph** and set **`Bus Send`** to **`Send → Bus A`**.
2. On the **Strings** track's Aulos Workstation instance, go to **Mod Matrix** and click **`+ Add Mod Route`**.
3. Set **Source** to **`Bus A Env`**, check **`Inv`** (Invert), set **Min** = `0.35`, **Max** = `1.00`, and **Target** to **`3D Distance`** (or a hosted compressor/gain parameter).
4. Whenever Timpani plays, `Bus A Env` rises and pushes/ducks Strings cleanly in time with the score!

---

## 5. MIDI CC1/CC11 Expression & Keyswitch Injector (Sample Libraries)

Click **`MIDI CC1/CC11 + Keyswitch...`** in **Settings** (or route any Mod Matrix curve directly to **`MIDI CC1`** / **`MIDI CC11`**) to drive hosted **Kontakt, BBCSO, SINE, or Opus** instruments inside the Node Graph from your **Score Timeline**, **MSEG**, **Tempo LFO**, or **Audio Envelope**—plus send a momentary **Keyswitch MIDI Note** (`0–127`, e.g., `24 = C1`) to switch articulations.

---

## 6. Mod Formula (Allocation-Free Block-Rate Scripting VM)

Select **`Mod Formula`** as any Mod Matrix source and click **`Formula...`** in **Mod Matrix** to write custom mathematical modulation curves (compiled to RPN bytecode off the audio thread with zero allocations/GC):
- **Variables:** `beat`, `bar`, `t`, `env`, `lfo`, `mseg`, `az`, `el`, `dist`, `pi`, `tau`
- **Functions:** `sin`, `cos`, `abs`, `sqrt`, `floor`, `min`, `max`, `fmod`, `clamp`, `step`
- **Example:** `0.5 + 0.5 * sin(beat * pi * 0.5)` (outputs `[0..1]`)
