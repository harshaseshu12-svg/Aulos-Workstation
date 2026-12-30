# 8.6 Timecode & Mod (18 Settings)

Controls beat/bar synchronization, MSEG curve tension & interpolation, Tempo LFO smoothing, envelope follower attack/release/curve, and transient detection sensitivity.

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

## Detailed Parameter Guide

### 1. Bar.Beat Anchor Quantize (`time_beat_quantize`)

- **Type:** Continuous Float Slider
- **Range:** `1.0` to `32.0` div
- **Default:** `4.0` div
- **Behavior:** Governs **modulation timing, smoothing, or curve response** (`1.0` to `32.0` `div`, default `4.0`) across the Mod Matrix, MSEG breakpoints, Tempo LFO, and envelope followers.

### 2. Constant-Speed Arc Retiming (`time_arc_retime`)

- **Type:** Boolean Toggle
- **Range:** Off (0) / On (1)
- **Default:** On
- **Behavior:** Enables or disables **Constant-Speed Arc Retiming** (`Default: On`). Toggling this off bypasses this processing stage or visual feature with zero-allocation atomic state switching.

### 3. Latch Recording Slew (`time_latch_smooth_ms`)

- **Type:** Continuous Float Slider
- **Range:** `1.0` to `100.0` ms
- **Default:** `15.0` ms
- **Behavior:** Fine-tunes **Latch Recording Slew** within `Timecode & Mod` (`1.0` to `100.0` `ms`, default `15.0`). Stored atomically in `AudiophileSettingsLibrary` and persisted in `.aulos` patches and DAW state.

### 4. 3D Path Spline Tension (`time_spline_tension`)

- **Type:** Continuous Float Slider
- **Range:** `0.0` to `100.0` %
- **Default:** `50.0` %
- **Behavior:** Fine-tunes **3D Path Spline Tension** within `Timecode & Mod` (`0.0` to `100.0` `%`, default `50.0`). Stored atomically in `AudiophileSettingsLibrary` and persisted in `.aulos` patches and DAW state.

### 5. G-Code XY Spatial Scale (`time_gcode_xy_scale`)

- **Type:** Continuous Float Slider
- **Range:** `10.0` to `300.0` %
- **Default:** `100.0` %
- **Behavior:** Fine-tunes **G-Code XY Spatial Scale** within `Timecode & Mod` (`10.0` to `300.0` `%`, default `100.0`). Stored atomically in `AudiophileSettingsLibrary` and persisted in `.aulos` patches and DAW state.

### 6. G-Code Z Elevation Scale (`time_gcode_z_scale`)

- **Type:** Continuous Float Slider
- **Range:** `10.0` to `300.0` %
- **Default:** `100.0` %
- **Behavior:** Fine-tunes **G-Code Z Elevation Scale** within `Timecode & Mod` (`10.0` to `300.0` `%`, default `100.0`). Stored atomically in `AudiophileSettingsLibrary` and persisted in `.aulos` patches and DAW state.

### 7. Envelope Follower Attack (`mod_env_attack_ms`)

- **Type:** Continuous Float Slider
- **Range:** `0.5` to `250.0` ms
- **Default:** `15.0` ms
- **Behavior:** Governs **modulation timing, smoothing, or curve response** (`0.5` to `250.0` `ms`, default `15.0`) across the Mod Matrix, MSEG breakpoints, Tempo LFO, and envelope followers.

### 8. Envelope Follower Release (`mod_env_release_ms`)

- **Type:** Continuous Float Slider
- **Range:** `5.0` to `2000.0` ms
- **Default:** `120.0` ms
- **Behavior:** Governs **modulation timing, smoothing, or curve response** (`5.0` to `2000.0` `ms`, default `120.0`) across the Mod Matrix, MSEG breakpoints, Tempo LFO, and envelope followers.

### 9. Envelope Response Curve (`mod_env_curve`)

- **Type:** Continuous Float Slider
- **Range:** `0.25` to `4.0` exp
- **Default:** `1.0` exp
- **Behavior:** Governs **modulation timing, smoothing, or curve response** (`0.25` to `4.0` `exp`, default `1.0`) across the Mod Matrix, MSEG breakpoints, Tempo LFO, and envelope followers.

### 10. Transient Detector Sensitivity (`mod_trans_sens`)

- **Type:** Continuous Float Slider
- **Range:** `0.0` to `200.0` %
- **Default:** `100.0` %
- **Behavior:** Governs **modulation timing, smoothing, or curve response** (`0.0` to `200.0` `%`, default `100.0`) across the Mod Matrix, MSEG breakpoints, Tempo LFO, and envelope followers.

### 11. Tempo LFO Phase Offset (`mod_lfo_phase_deg`)

- **Type:** Continuous Float Slider
- **Range:** `0.0` to `360.0` deg
- **Default:** `0.0` deg
- **Behavior:** Governs **modulation timing, smoothing, or curve response** (`0.0` to `360.0` `deg`, default `0.0`) across the Mod Matrix, MSEG breakpoints, Tempo LFO, and envelope followers.

### 12. LFO Step Smoothing (`mod_lfo_smooth_ms`)

- **Type:** Continuous Float Slider
- **Range:** `0.0` to `50.0` ms
- **Default:** `2.0` ms
- **Behavior:** Governs **modulation timing, smoothing, or curve response** (`0.0` to `50.0` `ms`, default `2.0`) across the Mod Matrix, MSEG breakpoints, Tempo LFO, and envelope followers.

### 13. MSEG Segment Curvature (`mod_mseg_tension`)

- **Type:** Continuous Float Slider
- **Range:** `0.0` to `100.0` %
- **Default:** `50.0` %
- **Behavior:** Governs **modulation timing, smoothing, or curve response** (`0.0` to `100.0` `%`, default `50.0`) across the Mod Matrix, MSEG breakpoints, Tempo LFO, and envelope followers.

### 14. MIDI CC1/CC11 Smoothing (`mod_midi_smooth_ms`)

- **Type:** Continuous Float Slider
- **Range:** `1.0` to `150.0` ms
- **Default:** `12.0` ms
- **Behavior:** Governs **modulation timing, smoothing, or curve response** (`1.0` to `150.0` `ms`, default `12.0`) across the Mod Matrix, MSEG breakpoints, Tempo LFO, and envelope followers.

### 15. PitchBend Mod Range (`mod_pb_range_semi`)

- **Type:** Continuous Float Slider
- **Range:** `1.0` to `24.0` st
- **Default:** `2.0` st
- **Behavior:** Governs **modulation timing, smoothing, or curve response** (`1.0` to `24.0` `st`, default `2.0`) across the Mod Matrix, MSEG breakpoints, Tempo LFO, and envelope followers.

### 16. OSC Telemetry Rate (`osc_rate_hz`)

- **Type:** Continuous Float Slider
- **Range:** `10.0` to `240.0` Hz
- **Default:** `60.0` Hz
- **Behavior:** Fine-tunes **OSC Telemetry Rate** within `Timecode & Mod` (`10.0` to `240.0` `Hz`, default `60.0`). Stored atomically in `AudiophileSettingsLibrary` and persisted in `.aulos` patches and DAW state.

### 17. Use OSC Timestamp Bundles (`osc_bundle_enable`)

- **Type:** Boolean Toggle
- **Range:** Off (0) / On (1)
- **Default:** Off
- **Behavior:** Enables or disables **Use OSC Timestamp Bundles** (`Default: Off`). Toggling this off bypasses this processing stage or visual feature with zero-allocation atomic state switching.

### 18. Normalize OSC Values (0..1) (`osc_normalize_01`)

- **Type:** Boolean Toggle
- **Range:** Off (0) / On (1)
- **Default:** On
- **Behavior:** Enables or disables **Normalize OSC Values (0..1)** (`Default: On`). Toggling this off bypasses this processing stage or visual feature with zero-allocation atomic state switching.
