# 8.1 Binaural & HRTF (27 Settings)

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
| 23 | **Use Custom .sofa/.wav HRIR** | `hrtf_sofa_enable` | Toggle | Off / On | Off | — |
| 24 | **MagLS Dual-Band Binaural Decode** | `hoa_magls_enable` | Toggle | Off / On | On | — |
| 25 | **MagLS Phase Crossover** | `hoa_magls_xover_hz` | Slider | `800.0` .. `3500.0` | `1800.0` | Hz |
| 26 | **Headphone Target Curve (0-9)** | `hp_cal_profile` | Slider | `0.0` .. `9.0` | `0.0` | idx |
| 27 | **Headphone EQ Compensation** | `hp_cal_strength` | Slider | `0.0` .. `100.0` | `100.0` | % |

---

## Detailed Parameter-by-Parameter Guide

### 1. Head Radius (ITD Model) (`hrtf_head_radius`)

- **Type:** Continuous Float Slider
- **Range:** `6.5` to `11.0` cm
- **Default:** `8.75` cm
- **What It Does:** Sets the effective spherical head radius used by the Woodworth-Schlosberg Interaural Time Difference (ITD) model. Increasing the radius widens the physical path-length difference between the left and right ears, creating stronger lateral time-of-arrival cues on headphones.
- **Practical Tip:** Keep near `8.75 cm` for average adult anatomy; nudge down to `8.0 cm` for tighter center focus or up to `9.5–10.5 cm` for exaggerated cinematic width.

### 2. ITD Delay Scale (`hrtf_itd_scale`)

- **Type:** Continuous Float Slider
- **Range:** `0.0` to `150.0` %
- **Default:** `100.0` %
- **What It Does:** Multiplies the computed ITD delay between ears without altering ILD or pinna cues. At `1.00x`, time-of-arrival matches physical acoustics; at `0.00x`, ITD is disabled for pure level/spectral panning.
- **Practical Tip:** Use `0.70x–0.90x` on dense orchestral mixes to keep low-mid instruments mono-compatible while preserving 3D localization.

### 3. ILD Head Shadow Depth (`hrtf_ild_strength`)

- **Type:** Continuous Float Slider
- **Range:** `0.0` to `150.0` %
- **Default:** `100.0` %
- **What It Does:** Scales the high-frequency Interaural Level Difference (head-shadowing attenuation) applied to the far ear when a source pans off-axis.
- **Practical Tip:** Reduce to `0.60–0.80` for subtle natural ensembles; push above `1.15` for dramatic hard-panned close-mic effects.

### 4. ILD Crossover Frequency (`hrtf_ild_xover_hz`)

- **Type:** Continuous Float Slider
- **Range:** `250.0` to `1800.0` Hz
- **Default:** `700.0` Hz
- **What It Does:** Sets the crossover frequency above which head-shadowing ILD attenuation engages. Frequencies below this point diffract cleanly around the head.
- **Practical Tip:** Default `700 Hz` matches human acoustics; raising toward `1200 Hz` preserves low-mid body on solo cello or horn tracks.

### 5. Pinna Notch 1 Center (`hrtf_pinna_n1_freq`)

- **Type:** Continuous Float Slider
- **Range:** `5500.0` to `9500.0` Hz
- **Default:** `7600.0` Hz
- **What It Does:** Center frequency of the primary outer-ear (pinna) spectral notch, which shifts perceptually with source elevation.
- **Practical Tip:** Defaults to `7600 Hz`. Sweeping between `6800–8500 Hz` calibrates vertical height perception to your own ears and headphones.

### 6. Pinna Notch 1 Q-Factor (`hrtf_pinna_n1_q`)

- **Type:** Continuous Float Slider
- **Range:** `1.0` to `10.0` Q
- **Default:** `4.2` Q
- **What It Does:** Bandwidth (Q-factor) of the primary pinna elevation notch. Higher Q produces a surgical, narrow spectral dip; lower Q creates a broader, smoother curve.
- **Practical Tip:** Keep at `4.2` for realistic height cues; lower to `2.0–3.0` if bright brass or cymbals sound too sharp.

### 7. Pinna Notch 1 Depth (`hrtf_pinna_n1_depth`)

- **Type:** Continuous Float Slider
- **Range:** `-18.0` to `0.0` dB
- **Default:** `-8.5` dB
- **What It Does:** Cut depth in dB of the primary pinna elevation notch. Deeper cuts exaggerate front-overhead vs. ear-level contrast.
- **Practical Tip:** Default `-8.5 dB`. Gentle values (`-4` to `-6 dB`) work well on bright studio monitors/headphones.

### 8. Pinna Notch 2 Center (`hrtf_pinna_n2_freq`)

- **Type:** Continuous Float Slider
- **Range:** `9500.0` to `14500.0` Hz
- **Default:** `11200.0` Hz
- **What It Does:** Center frequency of the secondary upper-concha pinna notch (`11200 Hz` default), reinforcing overhead vs. rear-hemisphere discrimination.
- **Practical Tip:** Most effective on open-back reference headphones with extended treble response.

### 9. Pinna Notch 2 Q-Factor (`hrtf_pinna_n2_q`)

- **Type:** Continuous Float Slider
- **Range:** `1.0` to `10.0` Q
- **Default:** `3.8` Q
- **What It Does:** Q-factor of the secondary pinna notch, controlling how tightly localized the `11.2 kHz` spectral cue is.
- **Practical Tip:** Keep near `3.8`; increase slightly if overhead string harmonics feel diffuse.

### 10. Pinna Notch 2 Depth (`hrtf_pinna_n2_depth`)

- **Type:** Continuous Float Slider
- **Range:** `-18.0` to `0.0` dB
- **Default:** `-6.0` dB
- **What It Does:** Attenuation depth in dB of the secondary pinna notch.
- **Practical Tip:** Default `-6.0 dB`. Reduce toward `-2 dB` on dark-voiced headphones.

### 11. Front/Back Spectral Tilt (`hrtf_fb_tilt_db`)

- **Type:** Continuous Float Slider
- **Range:** `-9.0` to `9.0` dB
- **Default:** `-3.5` dB
- **What It Does:** Applies a subtle high-frequency shelf tilt when a source moves behind the listener (`|Azimuth| > 90°`), simulating pinna shadowing from the rear.
- **Practical Tip:** Default `-3.5 dB` makes rear-stage percussion and FX clearly sit behind your head rather than in front.

### 12. Elevation High-Shelf Freq (`hrtf_elev_shelf_hz`)

- **Type:** Continuous Float Slider
- **Range:** `3000.0` to `10000.0` Hz
- **Default:** `6200.0` Hz
- **What It Does:** Corner frequency for the elevation brightness shelf that lifts upper harmonics as `+Elevation` increases.
- **Practical Tip:** Default `4200 Hz` adds natural air when instruments rise overhead.

### 13. Elevation High-Shelf Gain (`hrtf_elev_shelf_db`)

- **Type:** Continuous Float Slider
- **Range:** `-12.0` to `12.0` dB
- **Default:** `4.0` dB
- **What It Does:** Gain in dB of the elevation high-shelf boost at `+90°` overhead.
- **Practical Tip:** Default `+4.0 dB`; lower to `+2.0 dB` for bright piccolo or glockenspiel parts.

### 14. Near-Field Proximity Bass (`hrtf_nearfield_boost`)

- **Type:** Continuous Float Slider
- **Range:** `0.0` to `9.0` dB
- **Default:** `2.5` dB
- **What It Does:** Adds warm low-frequency proximity lift when a source moves inside the near-field threshold (`< 1.5 m`).
- **Practical Tip:** Default `+2.5 dB` gives intimate solo strings or vocals realistic chest warmth when brought close.

### 15. Near-Field Threshold (`hrtf_nearfield_dist`)

- **Type:** Continuous Float Slider
- **Range:** `0.3` to `2.0` m
- **Default:** `0.9` m
- **What It Does:** Distance in meters below which the near-field proximity bass curve begins engaging.
- **Practical Tip:** Default `0.90 m`; increase to `1.4 m` for larger, warmer close-miked sections.

### 16. Binaural Crossfeed Blend (`hrtf_crossfeed_amt`)

- **Type:** Continuous Float Slider
- **Range:** `0.0` to `60.0` %
- **Default:** `12.0` %
- **What It Does:** Blends a delayed, low-passed copy of each ear into the opposite ear to simulate loudspeaker crosstalk in a room and reduce headphone fatigue.
- **Practical Tip:** Keep at `0.12` for natural binaural imaging; increase to `0.25–0.35` for long orchestral mixing sessions on headphones.

### 17. Crossfeed Lowpass Cutoff (`hrtf_crossfeed_lpf`)

- **Type:** Continuous Float Slider
- **Range:** `400.0` to `2500.0` Hz
- **Default:** `950.0` Hz
- **What It Does:** Low-pass cutoff frequency applied to the binaural crossfeed path so only low/mid energy crosses between ears.
- **Practical Tip:** Default `950 Hz` preserves high-frequency spatial separation while anchoring low-end weight.

### 18. Diffuse-Field EQ Compensation (`hrtf_diffuse_eq`)

- **Type:** Continuous Float Slider
- **Range:** `0.0` to `100.0` %
- **Default:** `35.0` %
- **What It Does:** Applies a diffuse-field equalization curve to balance binaural tonal coloration on flat-response studio headphones.
- **Practical Tip:** Enable (`On`) for neutral tonal balance; disable if your headphone calibration plugin already applies diffuse-field EQ.

### 19. Minimum-Phase HRTF Filter (`hrtf_min_phase`)

- **Type:** Boolean Toggle
- **Range:** Off (0) / On (1)
- **Default:** On
- **What It Does:** Uses minimum-phase filtering for HRTF spectral cues instead of linear-phase, eliminating pre-ringing and keeping real-time latency near zero.
- **Practical Tip:** Leave `On` for live MuseScore playback and low-latency DAW tracking.

### 20. Listener Yaw Calibration (`hrtf_yaw_offset`)

- **Type:** Continuous Float Slider
- **Range:** `-45.0` to `45.0` deg
- **Default:** `0.0` deg
- **What It Does:** Rotates the virtual listener's head left/right (`Yaw` in degrees) across the entire spatial stage.
- **Practical Tip:** Use for head-tracking calibration or subtly shifting the whole orchestra perspective.

### 21. Listener Pitch Calibration (`hrtf_pitch_offset`)

- **Type:** Continuous Float Slider
- **Range:** `-45.0` to `45.0` deg
- **Default:** `0.0` deg
- **What It Does:** Tilts the virtual listener's head up/down (`Pitch` in degrees).
- **Practical Tip:** Default `0°`; helpful when calibrating elevated choir or ceiling Ambisonics domes.

### 22. Listener Roll Calibration (`hrtf_roll_offset`)

- **Type:** Continuous Float Slider
- **Range:** `-45.0` to `45.0` deg
- **Default:** `0.0` deg
- **What It Does:** Tilts the virtual listener's head side-to-side (`Roll` in degrees).
- **Practical Tip:** Keep at `0°` unless matching external head-tracking IMU sensors.

### 23. Use Custom .sofa/.wav HRIR (`hrtf_sofa_enable`)

- **Type:** Boolean Toggle
- **Default:** Off (enabled automatically when you load a `.sofa` or `.wav` HRIR file via **Load .sofa/.wav HRIR...**)
- **What It Does:** Switches `BinauralDSP` from the built-in parametric HRTF model to real-time spherical convolution using your loaded `.sofa` (AES69 HDF5) or stereo `.wav` HRIR dataset, with spherical nearest-neighbor interpolation across azimuth and elevation.

### 24. MagLS Dual-Band Binaural Decode (`hoa_magls_enable`)

- **Type:** Boolean Toggle
- **Default:** On
- **What It Does:** Enables **Magnitude Least-Squares (MagLS)** dual-band binaural refinement: preserves exact interaural phase/ITD below `hoa_magls_xover_hz` while applying energy-preserving orthogonal phase dispersion above the crossover to eliminate high-frequency comb filtering.

### 25. MagLS Phase Crossover (`hoa_magls_xover_hz`)

- **Type:** Continuous Float Slider
- **Range:** `800.0` to `3500.0` Hz
- **Default:** `1800.0` Hz
- **What It Does:** Sets the crossover frequency between phase-exact low-band ITD rendering and MagLS high-band magnitude preservation.

### 26. Headphone Target Curve (`hp_cal_profile`)

- **Type:** Profile Selector (`0` .. `9`, also selectable from the Settings **HP:** dropdown)
- **Profiles:** `0` Flat/Bypass, `1` Harman Over-Ear 2018 Target, `2` Sennheiser HD 650 / 6XX, `3` Sennheiser HD 800S, `4` Beyerdynamic DT 1990 Pro, `5` Beyerdynamic DT 770 Pro, `6` HiFiMAN Sundara, `7` Sony MDR-7506, `8` Audio-Technica ATH-M50x, `9` Apple AirPods Max.

### 27. Headphone EQ Compensation (`hp_cal_strength`)

- **Type:** Continuous Float Slider
- **Range:** `0.0` to `100.0` %
- **Default:** `100.0` %
- **What It Does:** Scales the 5-band parametric EQ compensation gain of the selected headphone target curve from `0%` (dry) to `100%` (full Harman/AutoEq target compensation).
