# 8.3 HOA3 & Eclipsa (20 Settings)

Controls 3rd-Order Ambisonics (16-channel ACN/SN3D) spherical harmonic encoding, Max-rE decoding, and Google/AOM Eclipsa Audio IAMF export formatting.

## Quick Reference Table

| # | Setting Name | Key | Type | Range | Default | Unit |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | **Ambisonics Max Order** | `hoa_order_cap` | Slider | `1.0` .. `3.0` | `3.0` | ord |
| 2 | **ACN Channel Ordering (IAMF)** | `hoa_acn_ordering` | Toggle | Off / On | On | — |
| 3 | **SN3D Normalization (IAMF)** | `hoa_sn3d_norm` | Toggle | Off / On | On | — |
| 4 | **Max-rE Dual-Band Weighting** | `hoa_maxre_weight` | Slider | `0.0` .. `100.0` | `85.0` | % |
| 5 | **Max-rE Crossover Frequency** | `hoa_maxre_xover_hz` | Slider | `300.0` .. `1200.0` | `700.0` | Hz |
| 6 | **In-Phase Decoder Bias** | `hoa_inphase_bias` | Slider | `0.0` .. `100.0` | `20.0` | % |
| 7 | **Virtual Speaker Array (Ch)** | `hoa_virtual_speakers` | Slider | `8.0` .. `32.0` | `16.0` | ch |
| 8 | **IAMF Profile (0=Simple,1=Base)** | `iamf_profile_tier` | Slider | `0.0` .. `1.0` | `1.0` | idx |
| 9 | **Mix Presentation Target** | `iamf_target_lufs` | Slider | `-24.0` .. `-12.0` | `-18.0` | LUFS |
| 10 | **True-Peak Limiter Ceiling** | `iamf_true_peak_ceil` | Slider | `-3.0` .. `-0.1` | `-1.0` | dBTP |
| 11 | **Embed Binaural Render Hint** | `iamf_binaural_flag` | Toggle | Off / On | On | — |
| 12 | **HOA WAV Bit Depth (16/24/32)** | `iamf_export_bitdepth` | Slider | `16.0` .. `32.0` | `32.0` | bit |
| 13 | **Capture Pre-Roll Buffer** | `iamf_capture_preroll` | Slider | `0.0` .. `500.0` | `50.0` | ms |
| 14 | **TPDF Dither on 16/24-bit** | `iamf_dither_enable` | Toggle | Off / On | On | — |
| 15 | **Psychoacoustic Noise Shaping** | `iamf_noise_shaping` | Slider | `0.0` .. `100.0` | `45.0` | % |
| 16 | **HOA Bus Output Trim** | `iamf_hoa_gain_trim` | Slider | `-12.0` .. `12.0` | `0.0` | dB |
| 17 | **W (0th-Order) Omni Trim** | `iamf_w_channel_trim` | Slider | `-6.0` .. `6.0` | `0.0` | dB |
| 18 | **Invert Z Elevation Axis** | `iamf_z_axis_invert` | Toggle | Off / On | Off | — |
| 19 | **Write .eclipsa_iamf.json** | `iamf_sidecar_json` | Toggle | Off / On | On | — |
| 20 | **Auto-Normalize Exported HOA** | `iamf_auto_normalize` | Toggle | Off / On | Off | — |

---

## Detailed Parameter-by-Parameter Guide

### 1. Ambisonics Max Order (`hoa_order_cap`)

- **Type:** Continuous Float Slider
- **Range:** `1.0` to `3.0` ord
- **Default:** `3.0` ord
- **What It Does:** Caps the maximum Ambisonics encoding order (`1` = 4ch, `2` = 9ch, `3` = 16ch HOA3).
- **Practical Tip:** Keep at `3` for full 3rd-Order Ambisonics precision and Eclipsa IAMF compatibility.

### 2. ACN Channel Ordering (IAMF) (`hoa_acn_ordering`)

- **Type:** Boolean Toggle
- **Range:** Off (0) / On (1)
- **Default:** On
- **What It Does:** Enforces AmbiX **ACN** (Ambisonics Channel Number) channel ordering (`0..15`) required by Eclipsa Audio / IAMF.
- **Practical Tip:** Leave `On` for all modern spatial renderers, YouTube/Eclipsa, and Reaper.

### 3. SN3D Normalization (IAMF) (`hoa_sn3d_norm`)

- **Type:** Boolean Toggle
- **Range:** Off (0) / On (1)
- **Default:** On
- **What It Does:** Enforces **SN3D** (Schmidt Semi-Normalized) spherical harmonic scaling required by the AmbiX and IAMF standards.
- **Practical Tip:** Leave `On` alongside ACN ordering.

### 4. Max-rE Dual-Band Weighting (`hoa_maxre_weight`)

- **Type:** Continuous Float Slider
- **Range:** `0.0` to `100.0` %
- **Default:** `85.0` %
- **What It Does:** Applies dual-band **Max-rE** spatial weighting during HOA decoding to sharpen localization and reduce side-lobe leakage.
- **Practical Tip:** Leave `On` for tighter phantom imaging on headphones and speaker arrays.

### 5. Max-rE Crossover Frequency (`hoa_maxre_xover_hz`)

- **Type:** Continuous Float Slider
- **Range:** `300.0` to `1200.0` Hz
- **Default:** `700.0` Hz
- **What It Does:** Crossover frequency separating basic velocity decoding (lows) from Max-rE energy-vector decoding (highs).
- **Practical Tip:** Default `700 Hz` matches human low/high-frequency spatial hearing.

### 6. In-Phase Decoder Bias (`hoa_inphase_bias`)

- **Type:** Continuous Float Slider
- **Range:** `0.0` to `100.0` %
- **Default:** `20.0` %
- **What It Does:** Biases the Ambisonics decoder toward an in-phase response, suppressing out-of-phase rear lobes at a slight cost to sharpness.
- **Practical Tip:** Increase slightly (`0.15–0.30`) if listeners sit off-center in speaker rigs.

### 7. Virtual Speaker Array (Ch) (`hoa_virtual_speakers`)

- **Type:** Continuous Float Slider
- **Range:** `8.0` to `32.0` ch
- **Default:** `16.0` ch
- **What It Does:** Number of virtual loudspeaker points used by the internal HOA-to-binaural decoder.
- **Practical Tip:** Default `16–24` virtual speakers gives smooth 360° spherical coverage.

### 8. IAMF Profile (0=Simple,1=Base) (`iamf_profile_tier`)

- **Type:** Continuous Float Slider
- **Range:** `0.0` to `1.0` idx
- **Default:** `1.0` idx
- **What It Does:** Selects the IAMF profile metadata written to `.eclipsa_iamf.json` (`0 = Simple`, `1 = Base`).
- **Practical Tip:** Use `0` for single-presentation HOA3 scenes; `1` for multi-element Eclipsa mixes.

### 9. Mix Presentation Target (`iamf_target_lufs`)

- **Type:** Continuous Float Slider
- **Range:** `-24.0` to `-12.0` LUFS
- **Default:** `-18.0` LUFS
- **What It Does:** Target integrated loudness (`LUFS`) recorded in the Eclipsa IAMF presentation metadata.
- **Practical Tip:** Standard streaming/Eclipsa targets are `-14` to `-18 LUFS`.

### 10. True-Peak Limiter Ceiling (`iamf_true_peak_ceil`)

- **Type:** Continuous Float Slider
- **Range:** `-3.0` to `-0.1` dBTP
- **Default:** `-1.0` dBTP
- **What It Does:** True-peak ceiling (`dBTP`) metadata and limiter threshold for exported HOA3 scenes.
- **Practical Tip:** Keep at `-1.0 dBTP` to prevent inter-sample clipping after opus/AAC encoding.

### 11. Embed Binaural Render Hint (`iamf_binaural_flag`)

- **Type:** Boolean Toggle
- **Range:** Off (0) / On (1)
- **Default:** On
- **What It Does:** Embeds a binaural-render hint inside the IAMF manifest for headphone playback devices.
- **Practical Tip:** Leave `On` for headphone-first Eclipsa distribution.

### 12. HOA WAV Bit Depth (16/24/32) (`iamf_export_bitdepth`)

- **Type:** Continuous Float Slider
- **Range:** `16.0` to `32.0` bit
- **Default:** `32.0` bit
- **What It Does:** Bit depth of the exported 16-channel HOA3 WAV (`16`, `24`, or `32`-bit IEEE float).
- **Practical Tip:** Use `32` (IEEE Float) for lossless archival and DAW mastering; `24` for smaller delivery files.

### 13. Capture Pre-Roll Buffer (`iamf_capture_preroll`)

- **Type:** Continuous Float Slider
- **Range:** `0.0` to `500.0` ms
- **Default:** `50.0` ms
- **What It Does:** Pre-roll buffer in milliseconds captured before playback stabilization when arming Eclipsa Capture.
- **Practical Tip:** Helps avoid clipped first-beat attacks when MuseScore starts playback.

### 14. TPDF Dither on 16/24-bit (`iamf_dither_enable`)

- **Type:** Boolean Toggle
- **Range:** Off (0) / On (1)
- **Default:** On
- **What It Does:** Applies TPDF dither when exporting 16-bit or 24-bit HOA WAV files (automatically bypassed for 32-bit float).
- **Practical Tip:** Keep `On` whenever exporting 16-bit or 24-bit.

### 15. Psychoacoustic Noise Shaping (`iamf_noise_shaping`)

- **Type:** Continuous Float Slider
- **Range:** `0.0` to `100.0` %
- **Default:** `45.0` %
- **What It Does:** Shapes quantization noise into less audible ultra-high frequencies during 16-bit/24-bit export.
- **Practical Tip:** Leave `On` for 16-bit deliverables; optional for 24-bit.

### 16. HOA Bus Output Trim (`iamf_hoa_gain_trim`)

- **Type:** Continuous Float Slider
- **Range:** `-12.0` to `12.0` dB
- **Default:** `0.0` dB
- **What It Does:** Master output trim in dB applied to the 16-channel HOA3 bus.
- **Practical Tip:** Use to match headroom across multi-track Ambisonics stems.

### 17. W (0th-Order) Omni Trim (`iamf_w_channel_trim`)

- **Type:** Continuous Float Slider
- **Range:** `-6.0` to `6.0` dB
- **Default:** `0.0` dB
- **What It Does:** Fine-tunes the 0th-order omnidirectional `W` channel gain relative to directional harmonics (`X, Y, Z...`).
- **Practical Tip:** Keep at `0.0 dB` for accurate AmbiX balance; boost slightly for extra diffuse center weight.

### 18. Invert Z Elevation Axis (`iamf_z_axis_invert`)

- **Type:** Boolean Toggle
- **Range:** Off (0) / On (1)
- **Default:** Off
- **What It Does:** Inverts the vertical `Z` Ambisonics axis (`+El` ↔ `-El`) if integrating with non-standard coordinate hosts.
- **Practical Tip:** Keep `Off` for standard ACN/SN3D.

### 19. Write .eclipsa_iamf.json (`iamf_sidecar_json`)

- **Type:** Boolean Toggle
- **Range:** Off (0) / On (1)
- **Default:** On
- **What It Does:** Writes the companion `.eclipsa_iamf.json` metadata manifest alongside every exported 16ch HOA WAV.
- **Practical Tip:** Leave `On` for Eclipsa Audio / IAMF workflows.

### 20. Auto-Normalize Exported HOA (`iamf_auto_normalize`)

- **Type:** Boolean Toggle
- **Range:** Off (0) / On (1)
- **Default:** Off
- **What It Does:** Automatically normalizes the exported 16-channel HOA WAV peak to the True-Peak Ceiling after capture.
- **Practical Tip:** Useful when exporting quiet solo passages; turn `Off` to preserve exact multi-stem relative levels.
