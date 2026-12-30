# 8.3 HOA3 & Eclipsa (20 Settings)

Controls 3rd-Order Ambisonics (16-channel ACN/SN3D) spherical harmonic encoding, near-field compensation, binaural HOA decoding, and Google/AOM Eclipsa Audio IAMF export formatting.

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

## Detailed Parameter Guide

### 1. Ambisonics Max Order (`hoa_order_cap`)

- **Type:** Continuous Float Slider
- **Range:** `1.0` to `3.0` ord
- **Default:** `3.0` ord
- **Behavior:** Configures **3rd-Order Ambisonics (HOA3) / Eclipsa IAMF** encoding, channel normalization (`ACN/SN3D`), or export behavior (`1.0` to `3.0` `ord`, default `3.0`).

### 2. ACN Channel Ordering (IAMF) (`hoa_acn_ordering`)

- **Type:** Boolean Toggle
- **Range:** Off (0) / On (1)
- **Default:** On
- **Behavior:** Enables or disables **ACN Channel Ordering (IAMF)** (`Default: On`). Toggling this off bypasses this processing stage or visual feature with zero-allocation atomic state switching.

### 3. SN3D Normalization (IAMF) (`hoa_sn3d_norm`)

- **Type:** Boolean Toggle
- **Range:** Off (0) / On (1)
- **Default:** On
- **Behavior:** Enables or disables **SN3D Normalization (IAMF)** (`Default: On`). Toggling this off bypasses this processing stage or visual feature with zero-allocation atomic state switching.

### 4. Max-rE Dual-Band Weighting (`hoa_maxre_weight`)

- **Type:** Continuous Float Slider
- **Range:** `0.0` to `100.0` %
- **Default:** `85.0` %
- **Behavior:** Configures **3rd-Order Ambisonics (HOA3) / Eclipsa IAMF** encoding, channel normalization (`ACN/SN3D`), or export behavior (`0.0` to `100.0` `%`, default `85.0`).

### 5. Max-rE Crossover Frequency (`hoa_maxre_xover_hz`)

- **Type:** Continuous Float Slider
- **Range:** `300.0` to `1200.0` Hz
- **Default:** `700.0` Hz
- **Behavior:** Configures **3rd-Order Ambisonics (HOA3) / Eclipsa IAMF** encoding, channel normalization (`ACN/SN3D`), or export behavior (`300.0` to `1200.0` `Hz`, default `700.0`).

### 6. In-Phase Decoder Bias (`hoa_inphase_bias`)

- **Type:** Continuous Float Slider
- **Range:** `0.0` to `100.0` %
- **Default:** `20.0` %
- **Behavior:** Configures **3rd-Order Ambisonics (HOA3) / Eclipsa IAMF** encoding, channel normalization (`ACN/SN3D`), or export behavior (`0.0` to `100.0` `%`, default `20.0`).

### 7. Virtual Speaker Array (Ch) (`hoa_virtual_speakers`)

- **Type:** Continuous Float Slider
- **Range:** `8.0` to `32.0` ch
- **Default:** `16.0` ch
- **Behavior:** Configures **3rd-Order Ambisonics (HOA3) / Eclipsa IAMF** encoding, channel normalization (`ACN/SN3D`), or export behavior (`8.0` to `32.0` `ch`, default `16.0`).

### 8. IAMF Profile (0=Simple,1=Base) (`iamf_profile_tier`)

- **Type:** Continuous Float Slider
- **Range:** `0.0` to `1.0` idx
- **Default:** `1.0` idx
- **Behavior:** Configures **3rd-Order Ambisonics (HOA3) / Eclipsa IAMF** encoding, channel normalization (`ACN/SN3D`), or export behavior (`0.0` to `1.0` `idx`, default `1.0`).

### 9. Mix Presentation Target (`iamf_target_lufs`)

- **Type:** Continuous Float Slider
- **Range:** `-24.0` to `-12.0` LUFS
- **Default:** `-18.0` LUFS
- **Behavior:** Configures **3rd-Order Ambisonics (HOA3) / Eclipsa IAMF** encoding, channel normalization (`ACN/SN3D`), or export behavior (`-24.0` to `-12.0` `LUFS`, default `-18.0`).

### 10. True-Peak Limiter Ceiling (`iamf_true_peak_ceil`)

- **Type:** Continuous Float Slider
- **Range:** `-3.0` to `-0.1` dBTP
- **Default:** `-1.0` dBTP
- **Behavior:** Configures **3rd-Order Ambisonics (HOA3) / Eclipsa IAMF** encoding, channel normalization (`ACN/SN3D`), or export behavior (`-3.0` to `-0.1` `dBTP`, default `-1.0`).

### 11. Embed Binaural Render Hint (`iamf_binaural_flag`)

- **Type:** Boolean Toggle
- **Range:** Off (0) / On (1)
- **Default:** On
- **Behavior:** Enables or disables **Embed Binaural Render Hint** (`Default: On`). Toggling this off bypasses this processing stage or visual feature with zero-allocation atomic state switching.

### 12. HOA WAV Bit Depth (16/24/32) (`iamf_export_bitdepth`)

- **Type:** Continuous Float Slider
- **Range:** `16.0` to `32.0` bit
- **Default:** `32.0` bit
- **Behavior:** Shapes the **Interaural Time Difference (ITD)** arrival-time model (`16.0` to `32.0` `bit`, default `32.0`). Higher values widen perceived lateral time-of-arrival cues across the left/right ears.

### 13. Capture Pre-Roll Buffer (`iamf_capture_preroll`)

- **Type:** Continuous Float Slider
- **Range:** `0.0` to `500.0` ms
- **Default:** `50.0` ms
- **Behavior:** Configures **3rd-Order Ambisonics (HOA3) / Eclipsa IAMF** encoding, channel normalization (`ACN/SN3D`), or export behavior (`0.0` to `500.0` `ms`, default `50.0`).

### 14. TPDF Dither on 16/24-bit (`iamf_dither_enable`)

- **Type:** Boolean Toggle
- **Range:** Off (0) / On (1)
- **Default:** On
- **Behavior:** Enables or disables **TPDF Dither on 16/24-bit** (`Default: On`). Toggling this off bypasses this processing stage or visual feature with zero-allocation atomic state switching.

### 15. Psychoacoustic Noise Shaping (`iamf_noise_shaping`)

- **Type:** Continuous Float Slider
- **Range:** `0.0` to `100.0` %
- **Default:** `45.0` %
- **Behavior:** Configures **3rd-Order Ambisonics (HOA3) / Eclipsa IAMF** encoding, channel normalization (`ACN/SN3D`), or export behavior (`0.0` to `100.0` `%`, default `45.0`).

### 16. HOA Bus Output Trim (`iamf_hoa_gain_trim`)

- **Type:** Continuous Float Slider
- **Range:** `-12.0` to `12.0` dB
- **Default:** `0.0` dB
- **Behavior:** Configures **3rd-Order Ambisonics (HOA3) / Eclipsa IAMF** encoding, channel normalization (`ACN/SN3D`), or export behavior (`-12.0` to `12.0` `dB`, default `0.0`).

### 17. W (0th-Order) Omni Trim (`iamf_w_channel_trim`)

- **Type:** Continuous Float Slider
- **Range:** `-6.0` to `6.0` dB
- **Default:** `0.0` dB
- **Behavior:** Configures **3rd-Order Ambisonics (HOA3) / Eclipsa IAMF** encoding, channel normalization (`ACN/SN3D`), or export behavior (`-6.0` to `6.0` `dB`, default `0.0`).

### 18. Invert Z Elevation Axis (`iamf_z_axis_invert`)

- **Type:** Boolean Toggle
- **Range:** Off (0) / On (1)
- **Default:** Off
- **Behavior:** Enables or disables **Invert Z Elevation Axis** (`Default: Off`). Toggling this off bypasses this processing stage or visual feature with zero-allocation atomic state switching.

### 19. Write .eclipsa_iamf.json (`iamf_sidecar_json`)

- **Type:** Boolean Toggle
- **Range:** Off (0) / On (1)
- **Default:** On
- **Behavior:** Enables or disables **Write .eclipsa_iamf.json** (`Default: On`). Toggling this off bypasses this processing stage or visual feature with zero-allocation atomic state switching.

### 20. Auto-Normalize Exported HOA (`iamf_auto_normalize`)

- **Type:** Boolean Toggle
- **Range:** Off (0) / On (1)
- **Default:** Off
- **Behavior:** Enables or disables **Auto-Normalize Exported HOA** (`Default: Off`). Toggling this off bypasses this processing stage or visual feature with zero-allocation atomic state switching.
