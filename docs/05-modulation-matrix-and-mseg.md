# 5. Modulation Matrix, MSEG & Cross-Track Bus A–D

The **Mod Matrix** brings full DAW-style **MuseScore automation** to MuseScore Studio 4 and any VST3 host—with up to **16 simultaneous any-to-any modulation routes**.

## How to Get Audio Automation Entirely Within MuseScore

1. Insert **Aulos Workstation 4.4** on any track in MuseScore's Mixer.
2. Open **Mod Matrix**, shape your beat-synced **MSEG automation curve** (or select **Tempo LFO**, **Audio Env**, **MIDI CC**, or **Bus A–D Env**), and bind it to spatial parameters or any hosted VST3 plugin knob.
3. Optionally run **Aulos Workstation Companion (QML)** to turn your score's `pp–fff` dynamics and rehearsal marks into MSEG curves and `Bar.Beat` anchors automatically.

---

## Drawable MSEG Curve Editor

At the top of the **Mod Matrix** page is a beat-synced **Multi-Segment Envelope Generator (MSEG)**:
- **Click** anywhere on the grid to add a breakpoint.
- **Drag** any breakpoint to shape your automation curve across `0.25` to `16.0` quarter notes (`MSEG Beats`).
- **Right-click** a breakpoint to remove it (minimum 2 endpoints).
- Syncs automatically to your MuseScore/DAW musical beat clock (`host_tempo` / `projectTimeMusic`).

---

## Tempo LFO & Built-In Mod Sources

- **Tempo LFO:** Period from `0.25` to `16.0` beats (`Sine`, `Triangle`, or `Saw`).
- **16 Built-In Modulation Sources:**
  - `Path Ext` (spatial path progress `0..1`)
  - `Azimuth`, `Elevation`, `Distance`
  - `Audio Env` (RMS follower with configurable Attack, Release, and Curve)
  - `Transient` (peak-vs-slow-envelope transient detector)
  - `Tempo LFO`, `MSEG Curve`
  - `MIDI CC1` (Mod Wheel), `MIDI CC11` (Expression), `MIDI Velocity`, `PitchBend`
  - `Bus A Env`, `Bus B Env`, `Bus C Env`, `Bus D Env` (cross-track sidechain envelope followers)
- *(macOS also supports using any hosted FX parameter as a modulation source or target, plus **`Detect`** to wiggle a knob in a third-party plugin UI and bind its parameter ID automatically.)*

---

## 16 Any-to-Any Modulation Routes

Click **`+ Add Mod Route`** (up to 16 routes). Each route includes:
- **`En`:** Enable/disable the route.
- **`Source` & `Target`:** Route any source to `3D Azimuth`, `3D Elevation`, `3D Distance`, `3D Spread`, `3D Room` (or hosted FX parameters on macOS).
- **`Min` / `Max`:** Scale the modulation depth (`0.00–1.00`).
- **`Inv`:** Invert the modulation polarity.
- **Live Meter:** Real-time modulation output readout.

---

## Cross-Track Sidechain & Ducking (`Bus A–D`)

`SharedCrossTrackBus` is an in-process lock-free singleton holding **4 stereo audio + envelope buses (`Bus A–D`)**:
1. On **Track 1** (e.g., Timpani or Kick), set **`Bus Send`** in the Node Graph toolbar to `Send → Bus A`.
2. On **Track 2** (e.g., Strings or Choir):
   - Set **`Bus Recv`** to `Recv ← Bus A` for aux audio mixing, **or**
   - Pick **`Bus A Env`** as a Source in the **Mod Matrix** (with `Inv` checked) to duck Track 2 whenever Track 1 plays!
