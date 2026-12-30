# 8.4 DSP & Precision (22 Settings)

Controls floating-point precision, parameter smoothing, oversampling, DC blocking, soft clipping/limiting, denormal protection, and sample-rate scaling.

## Quick Reference Table

| # | Setting Name | Key | Type | Range | Default | Unit |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | **64-Bit Double Accumulator** | `dsp_precision_64f` | Toggle | Off / On | On | — |
| 2 | **Oversampling Factor (1/2/4/8x)** | `dsp_oversampling` | Slider | `1.0` .. `8.0` | `2.0` | x |
| 3 | **Anti-Aliasing Filter Order** | `dsp_aa_filter_slope` | Slider | `12.0` .. `96.0` | `48.0` | dB/oct |
| 4 | **Linear-Phase Oversampling** | `dsp_linear_phase_aa` | Toggle | Off / On | Off | — |
| 5 | **DC Blocker Highpass Cutoff** | `dsp_dc_blocker_hz` | Slider | `2.0` .. `25.0` | `5.0` | Hz |
| 6 | **Hardware FTZ/DAZ Denormals** | `dsp_denormal_ftz` | Toggle | Off / On | On | — |
| 7 | **Parameter Smoothing Time** | `dsp_param_smooth_ms` | Slider | `0.5` .. `100.0` | `12.0` | ms |
| 8 | **Zero-Crossing Zipper Guard** | `dsp_zipper_guard` | Toggle | Off / On | On | — |
| 9 | **Analog Soft-Clip Drive** | `dsp_softclip_drive` | Slider | `0.0` .. `100.0` | `0.0` | % |
| 10 | **Soft-Clip Knee Ceiling** | `dsp_softclip_ceil` | Slider | `-6.0` .. `0.0` | `-0.5` | dBFS |
| 11 | **Master Limiter Lookahead** | `dsp_lim_lookahead` | Slider | `0.0` .. `10.0` | `1.5` | ms |
| 12 | **Master Limiter Release** | `dsp_lim_release` | Slider | `10.0` .. `500.0` | `85.0` | ms |
| 13 | **Mid / Side Balance** | `dsp_ms_balance` | Slider | `-6.0` .. `6.0` | `0.0` | dB |
| 14 | **Sub-Bass Mono Crossover** | `dsp_sub_mono_hz` | Slider | `20.0` .. `180.0` | `65.0` | Hz |
| 15 | **Enable Sub-Bass Mono Maker** | `dsp_sub_mono_enable` | Toggle | Off / On | Off | — |
| 16 | **Invert Left Phase (180°)** | `dsp_phase_invert_l` | Toggle | Off / On | Off | — |
| 17 | **Invert Right Phase (180°)** | `dsp_phase_invert_r` | Toggle | Off / On | Off | — |
| 18 | **Swap L / R Channels** | `dsp_stereo_swap` | Toggle | Off / On | Off | — |
| 19 | **Input Stage Gain Trim** | `dsp_input_trim_db` | Slider | `-24.0` .. `24.0` | `0.0` | dB |
| 20 | **Output Stage Gain Trim** | `dsp_output_trim_db` | Slider | `-24.0` .. `24.0` | `0.0` | dB |
| 21 | **Internal Bus Headroom Pad** | `dsp_headroom_pad_db` | Slider | `-18.0` .. `0.0` | `-3.0` | dB |
| 22 | **ITU-R BS.1770 K-Weighting** | `dsp_k_weighting_meter` | Toggle | Off / On | On | — |

---

## Detailed Parameter Guide

### 1. 64-Bit Double Accumulator (`dsp_precision_64f`)

- **Type:** Boolean Toggle
- **Range:** Off (0) / On (1)
- **Default:** On
- **Behavior:** Enables or disables **64-Bit Double Accumulator** (`Default: On`). Toggling this off bypasses this processing stage or visual feature with zero-allocation atomic state switching.

### 2. Oversampling Factor (1/2/4/8x) (`dsp_oversampling`)

- **Type:** Continuous Float Slider
- **Range:** `1.0` to `8.0` x
- **Default:** `2.0` x
- **Behavior:** Fine-tunes **Oversampling Factor (1/2/4/8x)** within `DSP & Precision` (`1.0` to `8.0` `x`, default `2.0`). Stored atomically in `AudiophileSettingsLibrary` and persisted in `.aulos` patches and DAW state.

### 3. Anti-Aliasing Filter Order (`dsp_aa_filter_slope`)

- **Type:** Continuous Float Slider
- **Range:** `12.0` to `96.0` dB/oct
- **Default:** `48.0` dB/oct
- **Behavior:** Fine-tunes **Anti-Aliasing Filter Order** within `DSP & Precision` (`12.0` to `96.0` `dB/oct`, default `48.0`). Stored atomically in `AudiophileSettingsLibrary` and persisted in `.aulos` patches and DAW state.

### 4. Linear-Phase Oversampling (`dsp_linear_phase_aa`)

- **Type:** Boolean Toggle
- **Range:** Off (0) / On (1)
- **Default:** Off
- **Behavior:** Enables or disables **Linear-Phase Oversampling** (`Default: Off`). Toggling this off bypasses this processing stage or visual feature with zero-allocation atomic state switching.

### 5. DC Blocker Highpass Cutoff (`dsp_dc_blocker_hz`)

- **Type:** Continuous Float Slider
- **Range:** `2.0` to `25.0` Hz
- **Default:** `5.0` Hz
- **Behavior:** Fine-tunes **DC Blocker Highpass Cutoff** within `DSP & Precision` (`2.0` to `25.0` `Hz`, default `5.0`). Stored atomically in `AudiophileSettingsLibrary` and persisted in `.aulos` patches and DAW state.

### 6. Hardware FTZ/DAZ Denormals (`dsp_denormal_ftz`)

- **Type:** Boolean Toggle
- **Range:** Off (0) / On (1)
- **Default:** On
- **Behavior:** Enables or disables **Hardware FTZ/DAZ Denormals** (`Default: On`). Toggling this off bypasses this processing stage or visual feature with zero-allocation atomic state switching.

### 7. Parameter Smoothing Time (`dsp_param_smooth_ms`)

- **Type:** Continuous Float Slider
- **Range:** `0.5` to `100.0` ms
- **Default:** `12.0` ms
- **Behavior:** Fine-tunes **Parameter Smoothing Time** within `DSP & Precision` (`0.5` to `100.0` `ms`, default `12.0`). Stored atomically in `AudiophileSettingsLibrary` and persisted in `.aulos` patches and DAW state.

### 8. Zero-Crossing Zipper Guard (`dsp_zipper_guard`)

- **Type:** Boolean Toggle
- **Range:** Off (0) / On (1)
- **Default:** On
- **Behavior:** Enables or disables **Zero-Crossing Zipper Guard** (`Default: On`). Toggling this off bypasses this processing stage or visual feature with zero-allocation atomic state switching.

### 9. Analog Soft-Clip Drive (`dsp_softclip_drive`)

- **Type:** Continuous Float Slider
- **Range:** `0.0` to `100.0` %
- **Default:** `0.0` %
- **Behavior:** Fine-tunes **Analog Soft-Clip Drive** within `DSP & Precision` (`0.0` to `100.0` `%`, default `0.0`). Stored atomically in `AudiophileSettingsLibrary` and persisted in `.aulos` patches and DAW state.

### 10. Soft-Clip Knee Ceiling (`dsp_softclip_ceil`)

- **Type:** Continuous Float Slider
- **Range:** `-6.0` to `0.0` dBFS
- **Default:** `-0.5` dBFS
- **Behavior:** Fine-tunes **Soft-Clip Knee Ceiling** within `DSP & Precision` (`-6.0` to `0.0` `dBFS`, default `-0.5`). Stored atomically in `AudiophileSettingsLibrary` and persisted in `.aulos` patches and DAW state.

### 11. Master Limiter Lookahead (`dsp_lim_lookahead`)

- **Type:** Continuous Float Slider
- **Range:** `0.0` to `10.0` ms
- **Default:** `1.5` ms
- **Behavior:** Fine-tunes **Master Limiter Lookahead** within `DSP & Precision` (`0.0` to `10.0` `ms`, default `1.5`). Stored atomically in `AudiophileSettingsLibrary` and persisted in `.aulos` patches and DAW state.

### 12. Master Limiter Release (`dsp_lim_release`)

- **Type:** Continuous Float Slider
- **Range:** `10.0` to `500.0` ms
- **Default:** `85.0` ms
- **Behavior:** Fine-tunes **Master Limiter Release** within `DSP & Precision` (`10.0` to `500.0` `ms`, default `85.0`). Stored atomically in `AudiophileSettingsLibrary` and persisted in `.aulos` patches and DAW state.

### 13. Mid / Side Balance (`dsp_ms_balance`)

- **Type:** Continuous Float Slider
- **Range:** `-6.0` to `6.0` dB
- **Default:** `0.0` dB
- **Behavior:** Fine-tunes **Mid / Side Balance** within `DSP & Precision` (`-6.0` to `6.0` `dB`, default `0.0`). Stored atomically in `AudiophileSettingsLibrary` and persisted in `.aulos` patches and DAW state.

### 14. Sub-Bass Mono Crossover (`dsp_sub_mono_hz`)

- **Type:** Continuous Float Slider
- **Range:** `20.0` to `180.0` Hz
- **Default:** `65.0` Hz
- **Behavior:** Fine-tunes **Sub-Bass Mono Crossover** within `DSP & Precision` (`20.0` to `180.0` `Hz`, default `65.0`). Stored atomically in `AudiophileSettingsLibrary` and persisted in `.aulos` patches and DAW state.

### 15. Enable Sub-Bass Mono Maker (`dsp_sub_mono_enable`)

- **Type:** Boolean Toggle
- **Range:** Off (0) / On (1)
- **Default:** Off
- **Behavior:** Enables or disables **Enable Sub-Bass Mono Maker** (`Default: Off`). Toggling this off bypasses this processing stage or visual feature with zero-allocation atomic state switching.

### 16. Invert Left Phase (180°) (`dsp_phase_invert_l`)

- **Type:** Boolean Toggle
- **Range:** Off (0) / On (1)
- **Default:** Off
- **Behavior:** Enables or disables **Invert Left Phase (180°)** (`Default: Off`). Toggling this off bypasses this processing stage or visual feature with zero-allocation atomic state switching.

### 17. Invert Right Phase (180°) (`dsp_phase_invert_r`)

- **Type:** Boolean Toggle
- **Range:** Off (0) / On (1)
- **Default:** Off
- **Behavior:** Enables or disables **Invert Right Phase (180°)** (`Default: Off`). Toggling this off bypasses this processing stage or visual feature with zero-allocation atomic state switching.

### 18. Swap L / R Channels (`dsp_stereo_swap`)

- **Type:** Boolean Toggle
- **Range:** Off (0) / On (1)
- **Default:** Off
- **Behavior:** Enables or disables **Swap L / R Channels** (`Default: Off`). Toggling this off bypasses this processing stage or visual feature with zero-allocation atomic state switching.

### 19. Input Stage Gain Trim (`dsp_input_trim_db`)

- **Type:** Continuous Float Slider
- **Range:** `-24.0` to `24.0` dB
- **Default:** `0.0` dB
- **Behavior:** Fine-tunes **Input Stage Gain Trim** within `DSP & Precision` (`-24.0` to `24.0` `dB`, default `0.0`). Stored atomically in `AudiophileSettingsLibrary` and persisted in `.aulos` patches and DAW state.

### 20. Output Stage Gain Trim (`dsp_output_trim_db`)

- **Type:** Continuous Float Slider
- **Range:** `-24.0` to `24.0` dB
- **Default:** `0.0` dB
- **Behavior:** Fine-tunes **Output Stage Gain Trim** within `DSP & Precision` (`-24.0` to `24.0` `dB`, default `0.0`). Stored atomically in `AudiophileSettingsLibrary` and persisted in `.aulos` patches and DAW state.

### 21. Internal Bus Headroom Pad (`dsp_headroom_pad_db`)

- **Type:** Continuous Float Slider
- **Range:** `-18.0` to `0.0` dB
- **Default:** `-3.0` dB
- **Behavior:** Adjusts the **directional room & reflection engine** (`-18.0` to `0.0` `dB`, default `-3.0`), shaping virtual room size, early reflection timing, wall damping, or diffuse tail density.

### 22. ITU-R BS.1770 K-Weighting (`dsp_k_weighting_meter`)

- **Type:** Boolean Toggle
- **Range:** Off (0) / On (1)
- **Default:** On
- **Behavior:** Enables or disables **ITU-R BS.1770 K-Weighting** (`Default: On`). Toggling this off bypasses this processing stage or visual feature with zero-allocation atomic state switching.
