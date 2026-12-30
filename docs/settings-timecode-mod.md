# 8.6 Timecode & Mod (18 Settings)

Controls beat/bar quantization, constant-speed arc retiming, MSEG curve tension, Tempo LFO smoothing, envelope followers, transient sensitivity, and OSC telemetry.

## Quick Reference Table

| # | Setting Name | Key | Type | Range | Default | Unit |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | **Bar.Beat Anchor Quantize** | `time_beat_quantize` | Slider | `1.0` .. `32.0` | `4.0` | div |
| 2 | **Constant-Speed Arc Retiming** | `time_arc_retime` | Toggle | Off / On | On | — |
| 3 | **Latch Recording Slew** | `time_latch_smooth_ms` | Slider | `1.0` .. `100.0` | `15.0` | ms |
| 4 | **3D Path Spline Tension** | `time_spline_tension` | Slider | `0.0` .. `100.0` | `50.0` | % |
| 5 | **G-Code XY Spatial Scale** | `time_gcode_xy_scale` | Slider | `10.0` .. `300.0` | `100.0` | % |
| 6 | **G-Code Z Elevation Scale** | `time_gcode_z_scale` | Slider | `10.0` .. `300.0` | `100.0` | % |
| 7 | **Envelope Follower Attack** | `mod_env_attack_ms` | Slider | `0.5` .. `250.0` | `15.0` | ms |
| 8 | **Envelope Follower Release** | `mod_env_release_ms` | Slider | `5.0` .. `2000.0` | `120.0` | ms |
| 9 | **Envelope Response Curve** | `mod_env_curve` | Slider | `0.25` .. `4.0` | `1.0` | exp |
| 10 | **Transient Detector Sensitivity** | `mod_trans_sens` | Slider | `0.0` .. `200.0` | `100.0` | % |
| 11 | **Tempo LFO Phase Offset** | `mod_lfo_phase_deg` | Slider | `0.0` .. `360.0` | `0.0` | deg |
| 12 | **LFO Step Smoothing** | `mod_lfo_smooth_ms` | Slider | `0.0` .. `50.0` | `2.0` | ms |
| 13 | **MSEG Segment Curvature** | `mod_mseg_tension` | Slider | `0.0` .. `100.0` | `50.0` | % |
| 14 | **MIDI CC1/CC11 Smoothing** | `mod_midi_smooth_ms` | Slider | `1.0` .. `150.0` | `12.0` | ms |
| 15 | **PitchBend Mod Range** | `mod_pb_range_semi` | Slider | `1.0` .. `24.0` | `2.0` | st |
| 16 | **OSC Telemetry Rate** | `osc_rate_hz` | Slider | `10.0` .. `240.0` | `60.0` | Hz |
| 17 | **Use OSC Timestamp Bundles** | `osc_bundle_enable` | Toggle | Off / On | Off | — |
| 18 | **Normalize OSC Values (0..1)** | `osc_normalize_01` | Toggle | Off / On | On | — |

---

## Detailed Parameter-by-Parameter Guide

### 1. Bar.Beat Anchor Quantize (`time_beat_quantize`)

- **Type:** Continuous Float Slider
- **Range:** `1.0` to `32.0` div
- **Default:** `4.0` div
- **What It Does:** Snaps pinned `Bar.Beat` trajectory anchors to musical subdivisions (`0` = free, `0.25` = 16th, `1.0` = quarter note).
- **Practical Tip:** Set to `0.5` or `1.0` for tight rhythmic spatial moves.

### 2. Constant-Speed Arc Retiming (`time_arc_retime`)

- **Type:** Boolean Toggle
- **Range:** Off (0) / On (1)
- **Default:** On
- **What It Does:** Enables constant-speed arc-length proportional retiming between pinned `Bar.Beat` anchors.
- **Practical Tip:** Leave `On` so drawn curves glide at a steady, natural speed instead of speeding up in tight turns.

### 3. Latch Recording Slew (`time_latch_smooth_ms`)

- **Type:** Continuous Float Slider
- **Range:** `1.0` to `100.0` ms
- **Default:** `15.0` ms
- **What It Does:** Smoothing applied to live mouse movement during `Latch Record` path capture.
- **Practical Tip:** Default `25 ms` removes hand jitter while preserving expressive gestures.

### 4. 3D Path Spline Tension (`time_spline_tension`)

- **Type:** Continuous Float Slider
- **Range:** `0.0` to `100.0` %
- **Default:** `50.0` %
- **What It Does:** Catmull-Rom spline tension between spatial path keyframes (`0.0` = rounded, `1.0` = tight linear corners).
- **Practical Tip:** Default `0.5` produces natural sweeping orchestral arcs.

### 5. G-Code XY Spatial Scale (`time_gcode_xy_scale`)

- **Type:** Continuous Float Slider
- **Range:** `10.0` to `300.0` %
- **Default:** `100.0` %
- **What It Does:** Spatial scale multiplier applied to `X/Y` axes when importing G-Code trajectories.
- **Practical Tip:** Adjust to fit small or large CNC G-Code files comfortably around the listener.

### 6. G-Code Z Elevation Scale (`time_gcode_z_scale`)

- **Type:** Continuous Float Slider
- **Range:** `10.0` to `300.0` %
- **Default:** `100.0` %
- **What It Does:** Vertical elevation scale multiplier applied to the `Z` axis when importing G-Code trajectories.
- **Practical Tip:** Increase to accentuate overhead motion from flat 2.5D G-Code files.

### 7. Envelope Follower Attack (`mod_env_attack_ms`)

- **Type:** Continuous Float Slider
- **Range:** `0.5` to `250.0` ms
- **Default:** `15.0` ms
- **What It Does:** Attack time in milliseconds for the `Audio Env` modulation follower.
- **Practical Tip:** Fast attack (`5–15 ms`) tracks staccato strings/brass; slower (`40–80 ms`) tracks lush pads.

### 8. Envelope Follower Release (`mod_env_release_ms`)

- **Type:** Continuous Float Slider
- **Range:** `5.0` to `2000.0` ms
- **Default:** `120.0` ms
- **What It Does:** Release time in milliseconds for the `Audio Env` modulation follower.
- **Practical Tip:** Match to tempo (`120–300 ms`) for musical sidechain pumping.

### 9. Envelope Response Curve (`mod_env_curve`)

- **Type:** Continuous Float Slider
- **Range:** `0.25` to `4.0` exp
- **Default:** `1.0` exp
- **What It Does:** Exponent shaping the `Audio Env` response (`< 1.0` boosts quiet detail, `> 1.0` focuses on loud peaks).
- **Practical Tip:** Use `1.5–2.5` for punchy transient-driven modulation.

### 10. Transient Detector Sensitivity (`mod_trans_sens`)

- **Type:** Continuous Float Slider
- **Range:** `0.0` to `200.0` %
- **Default:** `100.0` %
- **What It Does:** Sensitivity multiplier for the `Transient` modulation source (fast peak minus slow envelope).
- **Practical Tip:** Raise to trigger spatial wideners or filter snaps on pizzicato and percussion hits.

### 11. Tempo LFO Phase Offset (`mod_lfo_phase_deg`)

- **Type:** Continuous Float Slider
- **Range:** `0.0` to `360.0` deg
- **Default:** `0.0` deg
- **What It Does:** Starting phase offset (`0°–360°`) for the Tempo LFO relative to Beat 1.
- **Practical Tip:** Set to `180°` to invert LFO phase against another track's instance.

### 12. LFO Step Smoothing (`mod_lfo_smooth_ms`)

- **Type:** Continuous Float Slider
- **Range:** `0.0` to `50.0` ms
- **Default:** `2.0` ms
- **What It Does:** Slew smoothing in milliseconds applied to sharp edges of the `Saw` and `Triangle` Tempo LFO shapes.
- **Practical Tip:** Eliminates clicks on sudden sawtooth resets.

### 13. MSEG Segment Curvature (`mod_mseg_tension`)

- **Type:** Continuous Float Slider
- **Range:** `0.0` to `100.0` %
- **Default:** `50.0` %
- **What It Does:** Global curvature tension applied between MSEG curve breakpoints (`50%` = linear).
- **Practical Tip:** Fine-tunes exponential vs. logarithmic swells.

### 14. MIDI CC1/CC11 Smoothing (`mod_midi_smooth_ms`)

- **Type:** Continuous Float Slider
- **Range:** `1.0` to `150.0` ms
- **Default:** `12.0` ms
- **What It Does:** Smoothing time in milliseconds for incoming `MIDI CC1`, `CC11`, and `PitchBend` modulation sources.
- **Practical Tip:** Smooths stepped 7-bit (`0..127`) MIDI CC automation into silky analog sweeps.

### 15. PitchBend Mod Range (`mod_pb_range_semi`)

- **Type:** Continuous Float Slider
- **Range:** `1.0` to `24.0` st
- **Default:** `2.0` st
- **What It Does:** Reference pitch-bend scaling range used when normalizing PitchBend modulation.
- **Practical Tip:** Default `2` semitones matches General MIDI / MuseScore defaults.

### 16. OSC Telemetry Rate (`osc_rate_hz`)

- **Type:** Continuous Float Slider
- **Range:** `10.0` to `240.0` Hz
- **Default:** `60.0` Hz
- **What It Does:** Transmission rate in Hz for outgoing UDP OSC spatial telemetry packets.
- **Practical Tip:** Default `30–60 Hz` balances smooth external visualization with minimal network traffic.

### 17. Use OSC Timestamp Bundles (`osc_bundle_enable`)

- **Type:** Boolean Toggle
- **Range:** Off (0) / On (1)
- **Default:** Off
- **What It Does:** Wraps outgoing OSC messages in timestamped OSC `#bundle` frames.
- **Practical Tip:** Enable when syncing with external spatial renderers or DAWs expecting OSC bundles.

### 18. Normalize OSC Values (0..1) (`osc_normalize_01`)

- **Type:** Boolean Toggle
- **Range:** Off (0) / On (1)
- **Default:** On
- **What It Does:** Normalizes outgoing OSC values to `0.0–1.0` instead of raw physical units (degrees/meters).
- **Practical Tip:** Enable for generic OSC receivers; disable for degree/meter telemetry.
