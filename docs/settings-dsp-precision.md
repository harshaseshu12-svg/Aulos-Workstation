# 8.4 DSP & Precision (22 Settings)

Controls 64-bit accumulation, parameter smoothing, oversampling, DC blocking, soft clipping/limiting, Mid/Side balance, and denormal protection.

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

## Detailed Parameter-by-Parameter Guide

### 1. 64-Bit Double Accumulator (`dsp_precision_64f`)

- **Type:** Boolean Toggle
- **Range:** Off (0) / On (1)
- **Default:** On
- **What It Does:** Uses 64-bit double-precision accumulators inside biquad filters and feedback loops to eliminate quantization noise.
- **Practical Tip:** Leave `On`—modern CPUs execute 64-bit scalar math with negligible overhead.

### 2. Oversampling Factor (1/2/4/8x) (`dsp_oversampling`)

- **Type:** Continuous Float Slider
- **Range:** `1.0` to `8.0` x
- **Default:** `2.0` x
- **What It Does:** Internal oversampling multiplier (`1x`, `2x`, `4x`, `8x`) for non-linear stages and soft-clipping.
- **Practical Tip:** Use `1x` for ultra-low CPU in large MuseScore scores; `2x–4x` when driving Analog Soft-Clip.

### 3. Anti-Aliasing Filter Order (`dsp_aa_filter_slope`)

- **Type:** Continuous Float Slider
- **Range:** `12.0` to `96.0` dB/oct
- **Default:** `48.0` dB/oct
- **What It Does:** Steepness/order of the oversampling anti-aliasing low-pass filter.
- **Practical Tip:** Higher orders reject imaging cleanly when oversampling is active.

### 4. Linear-Phase Oversampling (`dsp_linear_phase_aa`)

- **Type:** Boolean Toggle
- **Range:** Off (0) / On (1)
- **Default:** Off
- **What It Does:** Switches the oversampling anti-aliasing filter to linear-phase (adds slight latency).
- **Practical Tip:** Turn `On` for mastering; keep `Off` for zero-latency tracking.

### 5. DC Blocker Highpass Cutoff (`dsp_dc_blocker_hz`)

- **Type:** Continuous Float Slider
- **Range:** `2.0` to `25.0` Hz
- **Default:** `5.0` Hz
- **What It Does:** Sub-sonic DC-blocking high-pass filter cutoff (`5–20 Hz`) protecting downstream compressors and meters.
- **Practical Tip:** Default `10 Hz` removes DC offset without touching audible sub-bass.

### 6. Hardware FTZ/DAZ Denormals (`dsp_denormal_ftz`)

- **Type:** Boolean Toggle
- **Range:** Off (0) / On (1)
- **Default:** On
- **What It Does:** Enables CPU Flush-To-Zero / Denormals-Are-Zero hardware flags on the audio thread.
- **Practical Tip:** Always keep `On` to prevent CPU spikes during silent measures.

### 7. Parameter Smoothing Time (`dsp_param_smooth_ms`)

- **Type:** Continuous Float Slider
- **Range:** `0.5` to `100.0` ms
- **Default:** `12.0` ms
- **What It Does:** One-pole smoothing time in milliseconds for Spatializer parameter updates (`Az`, `El`, `Dist`, `Width`, `Room`).
- **Practical Tip:** Default `12–20 ms` prevents zipper noise while staying snappy on beat-synced MSEG jumps.

### 8. Zero-Crossing Zipper Guard (`dsp_zipper_guard`)

- **Type:** Boolean Toggle
- **Range:** Off (0) / On (1)
- **Default:** On
- **What It Does:** Applies sample-accurate interpolation across block boundaries to eliminate audible stepping.
- **Practical Tip:** Keep `On` for clean automation.

### 9. Analog Soft-Clip Drive (`dsp_softclip_drive`)

- **Type:** Continuous Float Slider
- **Range:** `0.0` to `100.0` %
- **Default:** `0.0` %
- **What It Does:** Drives subtle analog-style `tanh` saturation on the output stage for warmth and peak control.
- **Practical Tip:** Keep at `0.0` for pure transparent spatialization; add `0.10–0.25` for glue.

### 10. Soft-Clip Knee Ceiling (`dsp_softclip_ceil`)

- **Type:** Continuous Float Slider
- **Range:** `-6.0` to `0.0` dBFS
- **Default:** `-0.5` dBFS
- **What It Does:** Knee ceiling in dBFS where the soft-clipper begins rounding peaks.
- **Practical Tip:** Default `-0.5 dB` catches stray transients before hard clipping.

### 11. Master Limiter Lookahead (`dsp_lim_lookahead`)

- **Type:** Continuous Float Slider
- **Range:** `0.0` to `10.0` ms
- **Default:** `1.5` ms
- **What It Does:** Lookahead buffer time in milliseconds for the optional master safety limiter.
- **Practical Tip:** Default `2.0 ms` catches fast percussive peaks transparently.

### 12. Master Limiter Release (`dsp_lim_release`)

- **Type:** Continuous Float Slider
- **Range:** `10.0` to `500.0` ms
- **Default:** `85.0` ms
- **What It Does:** Release recovery time in milliseconds for the master safety limiter.
- **Practical Tip:** Default `60–100 ms` avoids pumping on sustained chords.

### 13. Mid / Side Balance (`dsp_ms_balance`)

- **Type:** Continuous Float Slider
- **Range:** `-6.0` to `6.0` dB
- **Default:** `0.0` dB
- **What It Does:** Adjusts the Mid / Side ratio of the binaural stereo output (`0.50` = neutral, `> 0.50` = wider Side).
- **Practical Tip:** Great for subtly widening or focusing a mix bus without touching 3D coordinates.

### 14. Sub-Bass Mono Crossover (`dsp_sub_mono_hz`)

- **Type:** Continuous Float Slider
- **Range:** `20.0` to `180.0` Hz
- **Default:** `65.0` Hz
- **What It Does:** Crossover frequency below which low end is summed to mono when Sub-Bass Mono Maker is enabled.
- **Practical Tip:** Typical range `80–120 Hz` keeps sub-bass rock-solid.

### 15. Enable Sub-Bass Mono Maker (`dsp_sub_mono_enable`)

- **Type:** Boolean Toggle
- **Range:** Off (0) / On (1)
- **Default:** Off
- **What It Does:** Collapses frequencies below `Sub-Bass Mono Crossover` to mono.
- **Practical Tip:** Recommended `On` for bass/percussion when mixing for speakers or club systems.

### 16. Invert Left Phase (180°) (`dsp_phase_invert_l`)

- **Type:** Boolean Toggle
- **Range:** Off (0) / On (1)
- **Default:** Off
- **What It Does:** Flips the polarity (`180°`) of the Left output channel.
- **Practical Tip:** Diagnostic tool for checking stereo phase or fixing inverted stems.

### 17. Invert Right Phase (180°) (`dsp_phase_invert_r`)

- **Type:** Boolean Toggle
- **Range:** Off (0) / On (1)
- **Default:** Off
- **What It Does:** Flips the polarity (`180°`) of the Right output channel.
- **Practical Tip:** Diagnostic tool for checking stereo phase.

### 18. Swap L / R Channels (`dsp_stereo_swap`)

- **Type:** Boolean Toggle
- **Range:** Off (0) / On (1)
- **Default:** Off
- **What It Does:** Swaps Left and Right output channels.
- **Practical Tip:** Useful for quickly reversing stage perspective or checking headphone orientation.

### 19. Input Stage Gain Trim (`dsp_input_trim_db`)

- **Type:** Continuous Float Slider
- **Range:** `-24.0` to `24.0` dB
- **Default:** `0.0` dB
- **What It Does:** Pre-spatializer input gain trim in dB (`-24` to `+24 dB`).
- **Practical Tip:** Use to gain-stage hot sample libraries before they hit hosted VST3s.

### 20. Output Stage Gain Trim (`dsp_output_trim_db`)

- **Type:** Continuous Float Slider
- **Range:** `-24.0` to `24.0` dB
- **Default:** `0.0` dB
- **What It Does:** Post-spatializer master output trim in dB (`-24` to `+24 dB`).
- **Practical Tip:** Balances overall track level without altering FX Wet/Dry or Room ratio.

### 21. Internal Bus Headroom Pad (`dsp_headroom_pad_db`)

- **Type:** Continuous Float Slider
- **Range:** `-18.0` to `0.0` dB
- **Default:** `-3.0` dB
- **What It Does:** Internal bus headroom attenuation before summing multiple parallel Node Graph cables.
- **Practical Tip:** Prevents clipping when summing several parallel FX slots.

### 22. ITU-R BS.1770 K-Weighting (`dsp_k_weighting_meter`)

- **Type:** Boolean Toggle
- **Range:** Off (0) / On (1)
- **Default:** On
- **What It Does:** Applies ITU-R BS.1770 K-weighting to the UI peak/loudness meters.
- **Practical Tip:** Gives perceptually accurate loudness readings matching broadcast/Eclipsa targets.
