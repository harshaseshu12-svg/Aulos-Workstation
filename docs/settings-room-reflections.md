# 8.2 Room & Reflections (22 Settings)

Controls the virtual acoustic room: early reflection tap geometry, wall absorption, pre-delay, Schroeder/FDN diffuse tail, Doppler motion, and air absorption.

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

## Detailed Parameter-by-Parameter Guide

### 1. Early Reflection Pre-Delay (`room_predelay_ms`)

- **Type:** Continuous Float Slider
- **Range:** `0.0` to `60.0` ms
- **Default:** `8.5` ms
- **What It Does:** Sets the time gap in milliseconds between the direct dry signal and the first early reflections from the virtual room walls.
- **Practical Tip:** Short pre-delays (`6–14 ms`) sound like intimate chamber rooms; longer values (`22–45 ms`) create large concert halls while keeping transients crisp.

### 2. Virtual Room Width (`room_width_m`)

- **Type:** Continuous Float Slider
- **Range:** `2.0` to `40.0` m
- **Default:** `11.5` m
- **What It Does:** Physical width of the simulated rectangular acoustic space in meters, determining lateral early-reflection arrival times.
- **Practical Tip:** Use `10–14 m` for chamber groups and `18–28 m` for symphonic halls.

### 3. Virtual Room Depth (`room_depth_m`)

- **Type:** Continuous Float Slider
- **Range:** `2.0` to `40.0` m
- **Default:** `14.0` m
- **What It Does:** Front-to-back depth of the simulated room in meters, scaling rear-wall slap and depth cues.
- **Practical Tip:** Pair `18–30 m` depth with higher distance values (`3–5 m`) for brass and percussion.

### 4. Virtual Room Ceiling Height (`room_height_m`)

- **Type:** Continuous Float Slider
- **Range:** `2.2` to `20.0` m
- **Default:** `4.8` m
- **What It Does:** Ceiling height of the virtual room in meters, governing overhead reflection spacing.
- **Practical Tip:** Higher ceilings (`9–14 m`) open up vertical choir and woodwind airiness.

### 5. Wall Absorption (Low <250Hz) (`room_wall_abs_low`)

- **Type:** Continuous Float Slider
- **Range:** `0.0` to `100.0` %
- **Default:** `18.0` %
- **What It Does:** Low-frequency (`< 250 Hz`) wall absorption coefficient. Higher values absorb bass reflections to prevent muddy buildup.
- **Practical Tip:** Keep around `0.35–0.55` for clean contrabass, cello, and timpani.

### 6. Wall Absorption (Mid 1kHz) (`room_wall_abs_mid`)

- **Type:** Continuous Float Slider
- **Range:** `0.0` to `100.0` %
- **Default:** `32.0` %
- **What It Does:** Mid-band (`~1 kHz`) wall absorption coefficient controlling overall room warmth and body.
- **Practical Tip:** Default `0.45` balances clarity with hall bloom.

### 7. Wall Absorption (High >4kHz) (`room_wall_abs_high`)

- **Type:** Continuous Float Slider
- **Range:** `0.0` to `100.0` %
- **Default:** `48.0` %
- **What It Does:** High-frequency (`> 4 kHz`) wall absorption coefficient simulating curtains, wood paneling, and audience absorption.
- **Practical Tip:** Higher values (`0.60–0.80`) tame harsh string bow noise and brass edge.

### 8. Ceiling Acoustic Damping (`room_ceiling_damp`)

- **Type:** Continuous Float Slider
- **Range:** `0.0` to `100.0` %
- **Default:** `40.0` %
- **What It Does:** Dedicated damping factor for overhead ceiling reflections.
- **Practical Tip:** Increase when placing Choir or Flute high in elevation so ceiling bounce stays natural.

### 9. Floor Acoustic Damping (`room_floor_damp`)

- **Type:** Continuous Float Slider
- **Range:** `0.0` to `100.0` %
- **Default:** `55.0` %
- **What It Does:** Dedicated damping factor for floor bounce reflections (carpet vs. stage wood).
- **Practical Tip:** Lower values simulate resonant wooden concert stages.

### 10. Air HF Absorption (`room_air_abs`)

- **Type:** Continuous Float Slider
- **Range:** `0.0` to `6.0` dB/10m
- **Default:** `1.2` dB/10m
- **What It Does:** Models atmospheric high-frequency air attenuation as sound travels further (`Distance > 3 m`).
- **Practical Tip:** Creates realistic front-to-back depth separation between first-desk strings and rear brass.

### 11. Early Reflection Tap Density (`room_tap_density`)

- **Type:** Continuous Float Slider
- **Range:** `10.0` to `100.0` %
- **Default:** `75.0` %
- **What It Does:** Number of discrete early-reflection taps computed around the source before the diffuse tail begins.
- **Practical Tip:** Higher tap counts (`12–24`) sound smoother on percussive transients at a slight CPU cost.

### 12. All-Pass Diffusion Network (`room_diffusion`)

- **Type:** Continuous Float Slider
- **Range:** `0.0` to `100.0` %
- **Default:** `62.0` %
- **What It Does:** Controls all-pass network smearing inside the room tail. Higher diffusion turns discrete echoes into a lush, smooth wash.
- **Practical Tip:** Keep high (`0.70–0.85`) for orchestral reverb; lower (`0.30–0.50`) for rhythmic slap effects.

### 13. Flutter Echo Suppression (`room_flutter_guard`)

- **Type:** Boolean Toggle
- **Range:** Off (0) / On (1)
- **Default:** On
- **What It Does:** Applies subtle prime-ratio delay modulation to prevent metallic flutter echoes on parallel walls.
- **Practical Tip:** Leave enabled (`On`) for natural concert-hall acoustics.

### 14. L/R Reflection Decorrelation (`room_decorrelation`)

- **Type:** Continuous Float Slider
- **Range:** `0.0` to `100.0` %
- **Default:** `80.0` %
- **What It Does:** Decorrelates left and right early reflections so the virtual room envelops the listener rather than collapsing to mono.
- **Practical Tip:** Default `0.75` yields wide, natural hall immersion.

### 15. Decay Tail Slope (`room_tail_slope`)

- **Type:** Continuous Float Slider
- **Range:** `-60.0` to `-6.0` dB/s
- **Default:** `-24.0` dB/s
- **What It Does:** Controls the exponential decay rate of the late diffuse reverb tail.
- **Practical Tip:** Adjust alongside `Room Reflections` on the 3D Stage to match dry chamber vs. cathedral sustain.

### 16. Distance Roll-off Exponent (`room_dist_law`)

- **Type:** Continuous Float Slider
- **Range:** `0.3` to `2.0` exp
- **Default:** `1.0` exp
- **What It Does:** Exponent for inverse-distance amplitude attenuation (`1.0` = free-field inverse distance law).
- **Practical Tip:** Lower values (`0.5–0.7`) keep distant brass audible in dense mixes; `1.0+` gives dramatic physical falloff.

### 17. Near-Source Gain Clamp (`room_min_dist_clamp`)

- **Type:** Continuous Float Slider
- **Range:** `0.2` to `1.5` m
- **Default:** `0.5` m
- **What It Does:** Minimum clamp distance in meters preventing infinite gain when a source orb is dragged to center.
- **Practical Tip:** Leave at `0.50 m` for safe headroom.

### 18. Far-Field Attenuation Floor (`room_max_dist_atten`)

- **Type:** Continuous Float Slider
- **Range:** `-48.0` to `-6.0` dB
- **Default:** `-24.0` dB
- **What It Does:** Maximum attenuation floor in dB for far-field sources so distant instruments never vanish completely.
- **Practical Tip:** Default `-24 dB` keeps far-back percussion present in the mix.

### 19. Doppler Pitch Shift Strength (`room_doppler_str`)

- **Type:** Continuous Float Slider
- **Range:** `0.0` to `150.0` %
- **Default:** `100.0` %
- **What It Does:** Strength of physical Doppler pitch shift when a source orb moves rapidly across the 3D Stage.
- **Practical Tip:** Set `0.0` for clean, pitch-stable orchestral panning; raise (`0.4–1.0`) for cinematic fly-by sound design.

### 20. Doppler Delay Slew (`room_doppler_smooth`)

- **Type:** Continuous Float Slider
- **Range:** `2.0` to `80.0` ms
- **Default:** `18.0` ms
- **What It Does:** Slew-rate smoothing in milliseconds on Doppler delay-line movement to avoid zipper clicks.
- **Practical Tip:** Keep at `18–35 ms` when automating fast G-Code or MSEG trajectories.

### 21. Speed of Sound Calibration (`room_speed_of_sound`)

- **Type:** Continuous Float Slider
- **Range:** `320.0` to `360.0` m/s
- **Default:** `343.2` m/s
- **What It Does:** Calibrates acoustic propagation velocity (`343 m/s` at 20°C) used for ITD and reflection timing.
- **Practical Tip:** Leave at `343 m/s` unless simulating cold/warm air or creative time-stretching.

### 22. Early Reflection Stereo Width (`room_er_stereo_width`)

- **Type:** Continuous Float Slider
- **Range:** `0.0` to `150.0` %
- **Default:** `100.0` %
- **What It Does:** Controls the stereo spread of the early-reflection cluster independently of the dry direct source.
- **Practical Tip:** Default `0.85` wraps early reflections naturally around the dry instrument.
