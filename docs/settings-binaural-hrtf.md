# 8.1 Binaural & HRTF (22 Settings)

Controls the head-related transfer function (HRTF) acoustic model: interaural time difference (ITD), head-shadowing interaural level difference (ILD), pinna elevation notches, front/back spectral tilt, near-field proximity bass, and headphone crossfeed.

## Quick Reference Table

| # | Setting Name | Key | Type | Range | Default | Unit |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | **Head Radius (ITD Model)** | `hrtf_head_radius` | Slider | `6.5` .. `11.0` | `8.75` | cm |
| 2 | **ITD Delay Scale** | `hrtf_itd_scale` | Slider | `0.0` .. `150.0` | `100.0` | % |
| 3 | **ILD Head Shadow Depth** | `hrtf_ild_strength` | Slider | `0.0` .. `150.0` | `100.0` | % |
| 4 | **ILD Crossover Frequency** | `hrtf_ild_xover_hz` | Slider | `250.0` .. `1800.0` | `700.0` | Hz |
| 5 | **Pinna Notch 1 Center** | `hrtf_pinna_n1_freq` | Slider | `5500.0` .. `9500.0` | `7600.0` | Hz |
| 6 | **Pinna Notch 1 Q-Factor** | `hrtf_pinna_n1_q` | Slider | `1.0` .. `10.0` | `4.2` | Q |
| 7 | **Pinna Notch 1 Depth** | `hrtf_pinna_n1_depth` | Slider | `-18.0` .. `0.0` | `-8.5` | dB |
| 8 | **Pinna Notch 2 Center** | `hrtf_pinna_n2_freq` | Slider | `9500.0` .. `14500.0` | `11200.0` | Hz |
| 9 | **Pinna Notch 2 Q-Factor** | `hrtf_pinna_n2_q` | Slider | `1.0` .. `10.0` | `3.8` | Q |
| 10 | **Pinna Notch 2 Depth** | `hrtf_pinna_n2_depth` | Slider | `-18.0` .. `0.0` | `-6.0` | dB |
| 11 | **Front/Back Spectral Tilt** | `hrtf_fb_tilt_db` | Slider | `-9.0` .. `9.0` | `-3.5` | dB |
| 12 | **Elevation High-Shelf Freq** | `hrtf_elev_shelf_hz` | Slider | `3000.0` .. `10000.0` | `6200.0` | Hz |
| 13 | **Elevation High-Shelf Gain** | `hrtf_elev_shelf_db` | Slider | `-12.0` .. `12.0` | `4.0` | dB |
| 14 | **Near-Field Proximity Bass** | `hrtf_nearfield_boost` | Slider | `0.0` .. `9.0` | `2.5` | dB |
| 15 | **Near-Field Threshold** | `hrtf_nearfield_dist` | Slider | `0.3` .. `2.0` | `0.9` | m |
| 16 | **Binaural Crossfeed Blend** | `hrtf_crossfeed_amt` | Slider | `0.0` .. `60.0` | `12.0` | % |
| 17 | **Crossfeed Lowpass Cutoff** | `hrtf_crossfeed_lpf` | Slider | `400.0` .. `2500.0` | `950.0` | Hz |
| 18 | **Diffuse-Field EQ Compensation** | `hrtf_diffuse_eq` | Slider | `0.0` .. `100.0` | `35.0` | % |
| 19 | **Minimum-Phase HRTF Filter** | `hrtf_min_phase` | Toggle | Off / On | On | — |
| 20 | **Listener Yaw Calibration** | `hrtf_yaw_offset` | Slider | `-45.0` .. `45.0` | `0.0` | deg |
| 21 | **Listener Pitch Calibration** | `hrtf_pitch_offset` | Slider | `-45.0` .. `45.0` | `0.0` | deg |
| 22 | **Listener Roll Calibration** | `hrtf_roll_offset` | Slider | `-45.0` .. `45.0` | `0.0` | deg |

---

## Detailed Parameter Guide

### 1. Head Radius (ITD Model) (`hrtf_head_radius`)

- **Type:** Continuous Float Slider
- **Range:** `6.5` to `11.0` cm
- **Default:** `8.75` cm
- **Behavior:** Shapes the **Interaural Time Difference (ITD)** arrival-time model (`6.5` to `11.0` `cm`, default `8.75`). Higher values widen perceived lateral time-of-arrival cues across the left/right ears.

### 2. ITD Delay Scale (`hrtf_itd_scale`)

- **Type:** Continuous Float Slider
- **Range:** `0.0` to `150.0` %
- **Default:** `100.0` %
- **Behavior:** Shapes the **Interaural Time Difference (ITD)** arrival-time model (`0.0` to `150.0` `%`, default `100.0`). Higher values widen perceived lateral time-of-arrival cues across the left/right ears.

### 3. ILD Head Shadow Depth (`hrtf_ild_strength`)

- **Type:** Continuous Float Slider
- **Range:** `0.0` to `150.0` %
- **Default:** `100.0` %
- **Behavior:** Controls **Interaural Level Difference (ILD)** high-frequency head shadowing (`0.0` to `150.0` `%`, default `100.0`). Governs how strongly contralateral frequencies attenuate as the source pans off-axis.

### 4. ILD Crossover Frequency (`hrtf_ild_xover_hz`)

- **Type:** Continuous Float Slider
- **Range:** `250.0` to `1800.0` Hz
- **Default:** `700.0` Hz
- **Behavior:** Controls **Interaural Level Difference (ILD)** high-frequency head shadowing (`250.0` to `1800.0` `Hz`, default `700.0`). Governs how strongly contralateral frequencies attenuate as the source pans off-axis.

### 5. Pinna Notch 1 Center (`hrtf_pinna_n1_freq`)

- **Type:** Continuous Float Slider
- **Range:** `5500.0` to `9500.0` Hz
- **Default:** `7600.0` Hz
- **Behavior:** Tunes the **pinna spectral notch/resonance** (`5500.0` to `9500.0` `Hz`, default `7600.0`) used by human ears to distinguish overhead elevation (`+El`) from below-ear (`-El`) and front/back placement.

### 6. Pinna Notch 1 Q-Factor (`hrtf_pinna_n1_q`)

- **Type:** Continuous Float Slider
- **Range:** `1.0` to `10.0` Q
- **Default:** `4.2` Q
- **Behavior:** Tunes the **pinna spectral notch/resonance** (`1.0` to `10.0` `Q`, default `4.2`) used by human ears to distinguish overhead elevation (`+El`) from below-ear (`-El`) and front/back placement.

### 7. Pinna Notch 1 Depth (`hrtf_pinna_n1_depth`)

- **Type:** Continuous Float Slider
- **Range:** `-18.0` to `0.0` dB
- **Default:** `-8.5` dB
- **Behavior:** Tunes the **pinna spectral notch/resonance** (`-18.0` to `0.0` `dB`, default `-8.5`) used by human ears to distinguish overhead elevation (`+El`) from below-ear (`-El`) and front/back placement.

### 8. Pinna Notch 2 Center (`hrtf_pinna_n2_freq`)

- **Type:** Continuous Float Slider
- **Range:** `9500.0` to `14500.0` Hz
- **Default:** `11200.0` Hz
- **Behavior:** Tunes the **pinna spectral notch/resonance** (`9500.0` to `14500.0` `Hz`, default `11200.0`) used by human ears to distinguish overhead elevation (`+El`) from below-ear (`-El`) and front/back placement.

### 9. Pinna Notch 2 Q-Factor (`hrtf_pinna_n2_q`)

- **Type:** Continuous Float Slider
- **Range:** `1.0` to `10.0` Q
- **Default:** `3.8` Q
- **Behavior:** Tunes the **pinna spectral notch/resonance** (`1.0` to `10.0` `Q`, default `3.8`) used by human ears to distinguish overhead elevation (`+El`) from below-ear (`-El`) and front/back placement.

### 10. Pinna Notch 2 Depth (`hrtf_pinna_n2_depth`)

- **Type:** Continuous Float Slider
- **Range:** `-18.0` to `0.0` dB
- **Default:** `-6.0` dB
- **Behavior:** Tunes the **pinna spectral notch/resonance** (`-18.0` to `0.0` `dB`, default `-6.0`) used by human ears to distinguish overhead elevation (`+El`) from below-ear (`-El`) and front/back placement.

### 11. Front/Back Spectral Tilt (`hrtf_fb_tilt_db`)

- **Type:** Continuous Float Slider
- **Range:** `-9.0` to `9.0` dB
- **Default:** `-3.5` dB
- **Behavior:** Fine-tunes **Front/Back Spectral Tilt** within `Binaural & HRTF` (`-9.0` to `9.0` `dB`, default `-3.5`). Stored atomically in `AudiophileSettingsLibrary` and persisted in `.aulos` patches and DAW state.

### 12. Elevation High-Shelf Freq (`hrtf_elev_shelf_hz`)

- **Type:** Continuous Float Slider
- **Range:** `3000.0` to `10000.0` Hz
- **Default:** `6200.0` Hz
- **Behavior:** Fine-tunes **Elevation High-Shelf Freq** within `Binaural & HRTF` (`3000.0` to `10000.0` `Hz`, default `6200.0`). Stored atomically in `AudiophileSettingsLibrary` and persisted in `.aulos` patches and DAW state.

### 13. Elevation High-Shelf Gain (`hrtf_elev_shelf_db`)

- **Type:** Continuous Float Slider
- **Range:** `-12.0` to `12.0` dB
- **Default:** `4.0` dB
- **Behavior:** Fine-tunes **Elevation High-Shelf Gain** within `Binaural & HRTF` (`-12.0` to `12.0` `dB`, default `4.0`). Stored atomically in `AudiophileSettingsLibrary` and persisted in `.aulos` patches and DAW state.

### 14. Near-Field Proximity Bass (`hrtf_nearfield_boost`)

- **Type:** Continuous Float Slider
- **Range:** `0.0` to `9.0` dB
- **Default:** `2.5` dB
- **Behavior:** Models **near-field proximity** (`0.0` to `9.0` `dB`, default `2.5`) when the source orb moves close to the listener (`< 1.5 m`), boosting warmth and intimate presence.

### 15. Near-Field Threshold (`hrtf_nearfield_dist`)

- **Type:** Continuous Float Slider
- **Range:** `0.3` to `2.0` m
- **Default:** `0.9` m
- **Behavior:** Models **near-field proximity** (`0.3` to `2.0` `m`, default `0.9`) when the source orb moves close to the listener (`< 1.5 m`), boosting warmth and intimate presence.

### 16. Binaural Crossfeed Blend (`hrtf_crossfeed_amt`)

- **Type:** Continuous Float Slider
- **Range:** `0.0` to `60.0` %
- **Default:** `12.0` %
- **Behavior:** Blends controlled left/right **headphone crossfeed** (`0.0` to `60.0` `%`, default `12.0`) to reduce extreme in-head fatigue and simulate speaker-in-room acoustic crosstalk.

### 17. Crossfeed Lowpass Cutoff (`hrtf_crossfeed_lpf`)

- **Type:** Continuous Float Slider
- **Range:** `400.0` to `2500.0` Hz
- **Default:** `950.0` Hz
- **Behavior:** Blends controlled left/right **headphone crossfeed** (`400.0` to `2500.0` `Hz`, default `950.0`) to reduce extreme in-head fatigue and simulate speaker-in-room acoustic crosstalk.

### 18. Diffuse-Field EQ Compensation (`hrtf_diffuse_eq`)

- **Type:** Continuous Float Slider
- **Range:** `0.0` to `100.0` %
- **Default:** `35.0` %
- **Behavior:** Fine-tunes **Diffuse-Field EQ Compensation** within `Binaural & HRTF` (`0.0` to `100.0` `%`, default `35.0`). Stored atomically in `AudiophileSettingsLibrary` and persisted in `.aulos` patches and DAW state.

### 19. Minimum-Phase HRTF Filter (`hrtf_min_phase`)

- **Type:** Boolean Toggle
- **Range:** Off (0) / On (1)
- **Default:** On
- **Behavior:** Enables or disables **Minimum-Phase HRTF Filter** (`Default: On`). Toggling this off bypasses this processing stage or visual feature with zero-allocation atomic state switching.

### 20. Listener Yaw Calibration (`hrtf_yaw_offset`)

- **Type:** Continuous Float Slider
- **Range:** `-45.0` to `45.0` deg
- **Default:** `0.0` deg
- **Behavior:** Fine-tunes **Listener Yaw Calibration** within `Binaural & HRTF` (`-45.0` to `45.0` `deg`, default `0.0`). Stored atomically in `AudiophileSettingsLibrary` and persisted in `.aulos` patches and DAW state.

### 21. Listener Pitch Calibration (`hrtf_pitch_offset`)

- **Type:** Continuous Float Slider
- **Range:** `-45.0` to `45.0` deg
- **Default:** `0.0` deg
- **Behavior:** Fine-tunes **Listener Pitch Calibration** within `Binaural & HRTF` (`-45.0` to `45.0` `deg`, default `0.0`). Stored atomically in `AudiophileSettingsLibrary` and persisted in `.aulos` patches and DAW state.

### 22. Listener Roll Calibration (`hrtf_roll_offset`)

- **Type:** Continuous Float Slider
- **Range:** `-45.0` to `45.0` deg
- **Default:** `0.0` deg
- **Behavior:** Fine-tunes **Listener Roll Calibration** within `Binaural & HRTF` (`-45.0` to `45.0` `deg`, default `0.0`). Stored atomically in `AudiophileSettingsLibrary` and persisted in `.aulos` patches and DAW state.
