# 8.2 Room & Reflections (22 Settings)

Controls the virtual acoustic room: early reflection tap geometry, wall absorption, pre-delay, Schroeder/FDN diffuse tail, stereo width decorrelation, and air absorption.

## Quick Reference Table

| # | Setting Name | Key | Type | Range | Default | Unit |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | **Early Reflection Pre-Delay** | `room_predelay_ms` | Slider | `0.0` .. `60.0` | `8.5` | ms |
| 2 | **Virtual Room Width** | `room_width_m` | Slider | `2.0` .. `40.0` | `11.5` | m |
| 3 | **Virtual Room Depth** | `room_depth_m` | Slider | `2.0` .. `40.0` | `14.0` | m |
| 4 | **Virtual Room Ceiling Height** | `room_height_m` | Slider | `2.2` .. `20.0` | `4.8` | m |
| 5 | **Wall Absorption (Low <250Hz)** | `room_wall_abs_low` | Slider | `0.0` .. `100.0` | `18.0` | % |
| 6 | **Wall Absorption (Mid 1kHz)** | `room_wall_abs_mid` | Slider | `0.0` .. `100.0` | `32.0` | % |
| 7 | **Wall Absorption (High >4kHz)** | `room_wall_abs_high` | Slider | `0.0` .. `100.0` | `48.0` | % |
| 8 | **Ceiling Acoustic Damping** | `room_ceiling_damp` | Slider | `0.0` .. `100.0` | `40.0` | % |
| 9 | **Floor Acoustic Damping** | `room_floor_damp` | Slider | `0.0` .. `100.0` | `55.0` | % |
| 10 | **Air HF Absorption** | `room_air_abs` | Slider | `0.0` .. `6.0` | `1.2` | dB/10m |
| 11 | **Early Reflection Tap Density** | `room_tap_density` | Slider | `10.0` .. `100.0` | `75.0` | % |
| 12 | **All-Pass Diffusion Network** | `room_diffusion` | Slider | `0.0` .. `100.0` | `62.0` | % |
| 13 | **Flutter Echo Suppression** | `room_flutter_guard` | Toggle | Off / On | On | — |
| 14 | **L/R Reflection Decorrelation** | `room_decorrelation` | Slider | `0.0` .. `100.0` | `80.0` | % |
| 15 | **Decay Tail Slope** | `room_tail_slope` | Slider | `-60.0` .. `-6.0` | `-24.0` | dB/s |
| 16 | **Distance Roll-off Exponent** | `room_dist_law` | Slider | `0.3` .. `2.0` | `1.0` | exp |
| 17 | **Near-Source Gain Clamp** | `room_min_dist_clamp` | Slider | `0.2` .. `1.5` | `0.5` | m |
| 18 | **Far-Field Attenuation Floor** | `room_max_dist_atten` | Slider | `-48.0` .. `-6.0` | `-24.0` | dB |
| 19 | **Doppler Pitch Shift Strength** | `room_doppler_str` | Slider | `0.0` .. `150.0` | `100.0` | % |
| 20 | **Doppler Delay Slew** | `room_doppler_smooth` | Slider | `2.0` .. `80.0` | `18.0` | ms |
| 21 | **Speed of Sound Calibration** | `room_speed_of_sound` | Slider | `320.0` .. `360.0` | `343.2` | m/s |
| 22 | **Early Reflection Stereo Width** | `room_er_stereo_width` | Slider | `0.0` .. `150.0` | `100.0` | % |

---

## Detailed Parameter Guide

### 1. Early Reflection Pre-Delay (`room_predelay_ms`)

- **Type:** Continuous Float Slider
- **Range:** `0.0` to `60.0` ms
- **Default:** `8.5` ms
- **Behavior:** Adjusts the **directional room & reflection engine** (`0.0` to `60.0` `ms`, default `8.5`), shaping virtual room size, early reflection timing, wall damping, or diffuse tail density.

### 2. Virtual Room Width (`room_width_m`)

- **Type:** Continuous Float Slider
- **Range:** `2.0` to `40.0` m
- **Default:** `11.5` m
- **Behavior:** Adjusts the **directional room & reflection engine** (`2.0` to `40.0` `m`, default `11.5`), shaping virtual room size, early reflection timing, wall damping, or diffuse tail density.

### 3. Virtual Room Depth (`room_depth_m`)

- **Type:** Continuous Float Slider
- **Range:** `2.0` to `40.0` m
- **Default:** `14.0` m
- **Behavior:** Adjusts the **directional room & reflection engine** (`2.0` to `40.0` `m`, default `14.0`), shaping virtual room size, early reflection timing, wall damping, or diffuse tail density.

### 4. Virtual Room Ceiling Height (`room_height_m`)

- **Type:** Continuous Float Slider
- **Range:** `2.2` to `20.0` m
- **Default:** `4.8` m
- **Behavior:** Adjusts the **directional room & reflection engine** (`2.2` to `20.0` `m`, default `4.8`), shaping virtual room size, early reflection timing, wall damping, or diffuse tail density.

### 5. Wall Absorption (Low <250Hz) (`room_wall_abs_low`)

- **Type:** Continuous Float Slider
- **Range:** `0.0` to `100.0` %
- **Default:** `18.0` %
- **Behavior:** Adjusts the **directional room & reflection engine** (`0.0` to `100.0` `%`, default `18.0`), shaping virtual room size, early reflection timing, wall damping, or diffuse tail density.

### 6. Wall Absorption (Mid 1kHz) (`room_wall_abs_mid`)

- **Type:** Continuous Float Slider
- **Range:** `0.0` to `100.0` %
- **Default:** `32.0` %
- **Behavior:** Adjusts the **directional room & reflection engine** (`0.0` to `100.0` `%`, default `32.0`), shaping virtual room size, early reflection timing, wall damping, or diffuse tail density.

### 7. Wall Absorption (High >4kHz) (`room_wall_abs_high`)

- **Type:** Continuous Float Slider
- **Range:** `0.0` to `100.0` %
- **Default:** `48.0` %
- **Behavior:** Adjusts the **directional room & reflection engine** (`0.0` to `100.0` `%`, default `48.0`), shaping virtual room size, early reflection timing, wall damping, or diffuse tail density.

### 8. Ceiling Acoustic Damping (`room_ceiling_damp`)

- **Type:** Continuous Float Slider
- **Range:** `0.0` to `100.0` %
- **Default:** `40.0` %
- **Behavior:** Adjusts the **directional room & reflection engine** (`0.0` to `100.0` `%`, default `40.0`), shaping virtual room size, early reflection timing, wall damping, or diffuse tail density.

### 9. Floor Acoustic Damping (`room_floor_damp`)

- **Type:** Continuous Float Slider
- **Range:** `0.0` to `100.0` %
- **Default:** `55.0` %
- **Behavior:** Adjusts the **directional room & reflection engine** (`0.0` to `100.0` `%`, default `55.0`), shaping virtual room size, early reflection timing, wall damping, or diffuse tail density.

### 10. Air HF Absorption (`room_air_abs`)

- **Type:** Continuous Float Slider
- **Range:** `0.0` to `6.0` dB/10m
- **Default:** `1.2` dB/10m
- **Behavior:** Adjusts the **directional room & reflection engine** (`0.0` to `6.0` `dB/10m`, default `1.2`), shaping virtual room size, early reflection timing, wall damping, or diffuse tail density.

### 11. Early Reflection Tap Density (`room_tap_density`)

- **Type:** Continuous Float Slider
- **Range:** `10.0` to `100.0` %
- **Default:** `75.0` %
- **Behavior:** Adjusts the **directional room & reflection engine** (`10.0` to `100.0` `%`, default `75.0`), shaping virtual room size, early reflection timing, wall damping, or diffuse tail density.

### 12. All-Pass Diffusion Network (`room_diffusion`)

- **Type:** Continuous Float Slider
- **Range:** `0.0` to `100.0` %
- **Default:** `62.0` %
- **Behavior:** Adjusts the **directional room & reflection engine** (`0.0` to `100.0` `%`, default `62.0`), shaping virtual room size, early reflection timing, wall damping, or diffuse tail density.

### 13. Flutter Echo Suppression (`room_flutter_guard`)

- **Type:** Boolean Toggle
- **Range:** Off (0) / On (1)
- **Default:** On
- **Behavior:** Enables or disables **Flutter Echo Suppression** (`Default: On`). Toggling this off bypasses this processing stage or visual feature with zero-allocation atomic state switching.

### 14. L/R Reflection Decorrelation (`room_decorrelation`)

- **Type:** Continuous Float Slider
- **Range:** `0.0` to `100.0` %
- **Default:** `80.0` %
- **Behavior:** Adjusts the **directional room & reflection engine** (`0.0` to `100.0` `%`, default `80.0`), shaping virtual room size, early reflection timing, wall damping, or diffuse tail density.

### 15. Decay Tail Slope (`room_tail_slope`)

- **Type:** Continuous Float Slider
- **Range:** `-60.0` to `-6.0` dB/s
- **Default:** `-24.0` dB/s
- **Behavior:** Adjusts the **directional room & reflection engine** (`-60.0` to `-6.0` `dB/s`, default `-24.0`), shaping virtual room size, early reflection timing, wall damping, or diffuse tail density.

### 16. Distance Roll-off Exponent (`room_dist_law`)

- **Type:** Continuous Float Slider
- **Range:** `0.3` to `2.0` exp
- **Default:** `1.0` exp
- **Behavior:** Adjusts the **directional room & reflection engine** (`0.3` to `2.0` `exp`, default `1.0`), shaping virtual room size, early reflection timing, wall damping, or diffuse tail density.

### 17. Near-Source Gain Clamp (`room_min_dist_clamp`)

- **Type:** Continuous Float Slider
- **Range:** `0.2` to `1.5` m
- **Default:** `0.5` m
- **Behavior:** Adjusts the **directional room & reflection engine** (`0.2` to `1.5` `m`, default `0.5`), shaping virtual room size, early reflection timing, wall damping, or diffuse tail density.

### 18. Far-Field Attenuation Floor (`room_max_dist_atten`)

- **Type:** Continuous Float Slider
- **Range:** `-48.0` to `-6.0` dB
- **Default:** `-24.0` dB
- **Behavior:** Adjusts the **directional room & reflection engine** (`-48.0` to `-6.0` `dB`, default `-24.0`), shaping virtual room size, early reflection timing, wall damping, or diffuse tail density.

### 19. Doppler Pitch Shift Strength (`room_doppler_str`)

- **Type:** Continuous Float Slider
- **Range:** `0.0` to `150.0` %
- **Default:** `100.0` %
- **Behavior:** Adjusts the **directional room & reflection engine** (`0.0` to `150.0` `%`, default `100.0`), shaping virtual room size, early reflection timing, wall damping, or diffuse tail density.

### 20. Doppler Delay Slew (`room_doppler_smooth`)

- **Type:** Continuous Float Slider
- **Range:** `2.0` to `80.0` ms
- **Default:** `18.0` ms
- **Behavior:** Adjusts the **directional room & reflection engine** (`2.0` to `80.0` `ms`, default `18.0`), shaping virtual room size, early reflection timing, wall damping, or diffuse tail density.

### 21. Speed of Sound Calibration (`room_speed_of_sound`)

- **Type:** Continuous Float Slider
- **Range:** `320.0` to `360.0` m/s
- **Default:** `343.2` m/s
- **Behavior:** Adjusts the **directional room & reflection engine** (`320.0` to `360.0` `m/s`, default `343.2`), shaping virtual room size, early reflection timing, wall damping, or diffuse tail density.

### 22. Early Reflection Stereo Width (`room_er_stereo_width`)

- **Type:** Continuous Float Slider
- **Range:** `0.0` to `150.0` %
- **Default:** `100.0` %
- **Behavior:** Adjusts the **directional room & reflection engine** (`0.0` to `150.0` `%`, default `100.0`), shaping virtual room size, early reflection timing, wall damping, or diffuse tail density.
