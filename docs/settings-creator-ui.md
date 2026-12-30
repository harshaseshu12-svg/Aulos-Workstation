# 8.7 Creator UI (18 Settings)

Controls the 3D Stage viewport rendering, source orb glow & trail persistence, grid subdivisions, meter ballistics, and desktop window scaling.

## Quick Reference Table

| # | Setting Name | Key | Type | Range | Default | Unit |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | **Liquid-Glass Backdrop Opacity** | `ui_glass_blur` | Slider | `20.0` .. `100.0` | `85.0` | % |
| 2 | **OLED Black Contrast Boost** | `ui_oled_contrast` | Slider | `50.0` .. `120.0` | `100.0` | % |
| 3 | **3D Stage Grid Subdivisions** | `ui_stage_grid_density` | Slider | `4.0` .. `24.0` | `10.0` | div |
| 4 | **3D Source Orb Glow Radius** | `ui_orb_glow_radius` | Slider | `4.0` .. `32.0` | `14.0` | px |
| 5 | **Distance Ring Count** | `ui_dist_ring_count` | Slider | `1.0` .. `8.0` | `4.0` | rings |
| 6 | **Coordinate Readout Decimals** | `ui_coord_precision` | Slider | `0.0` .. `3.0` | `1.0` | dec |
| 7 | **Node Cable Bezier Tension** | `ui_cable_tension` | Slider | `10.0` .. `100.0` | `55.0` | % |
| 8 | **Node Cable Stroke Width** | `ui_cable_thickness` | Slider | `1.0` .. `5.0` | `2.4` | px |
| 9 | **Show Gold Modulation Cables** | `ui_show_mod_cables` | Toggle | Off / On | On | — |
| 10 | **Show Per-Pin L/R/SC/MIDI Labels** | `ui_show_pin_labels` | Toggle | Off / On | On | — |
| 11 | **Show Node Graph Dot Grid** | `ui_graph_dot_grid` | Toggle | Off / On | On | — |
| 12 | **3D Viewport Refresh Rate** | `ui_fps_cap` | Slider | `15.0` .. `120.0` | `60.0` | fps |
| 13 | **Auto-Snapshot Interval** | `ui_autosave_sec` | Slider | `10.0` .. `300.0` | `60.0` | s |
| 14 | **Tooltip Hover Delay** | `ui_tooltip_delay_ms` | Slider | `100.0` .. `1500.0` | `450.0` | ms |
| 15 | **Reopen Last Active Workspace** | `ui_remember_page` | Toggle | Off / On | Off | — |
| 16 | **Confirm Before Removing Node** | `ui_confirm_remove` | Toggle | Off / On | Off | — |
| 17 | **Peak Meter Hold Time** | `ui_meter_peak_hold` | Slider | `200.0` .. `3000.0` | `1200.0` | ms |
| 18 | **Compact Inspector Sliders** | `ui_compact_insp` | Toggle | Off / On | Off | — |

---

## Detailed Parameter Guide

### 1. Liquid-Glass Backdrop Opacity (`ui_glass_blur`)

- **Type:** Continuous Float Slider
- **Range:** `20.0` to `100.0` %
- **Default:** `85.0` %
- **Behavior:** Customizes **visual rendering & UI responsiveness** (`20.0` to `100.0` `%`, default `85.0`) in the desktop plugin window without affecting the audio DSP thread.

### 2. OLED Black Contrast Boost (`ui_oled_contrast`)

- **Type:** Continuous Float Slider
- **Range:** `50.0` to `120.0` %
- **Default:** `100.0` %
- **Behavior:** Customizes **visual rendering & UI responsiveness** (`50.0` to `120.0` `%`, default `100.0`) in the desktop plugin window without affecting the audio DSP thread.

### 3. 3D Stage Grid Subdivisions (`ui_stage_grid_density`)

- **Type:** Continuous Float Slider
- **Range:** `4.0` to `24.0` div
- **Default:** `10.0` div
- **Behavior:** Customizes **visual rendering & UI responsiveness** (`4.0` to `24.0` `div`, default `10.0`) in the desktop plugin window without affecting the audio DSP thread.

### 4. 3D Source Orb Glow Radius (`ui_orb_glow_radius`)

- **Type:** Continuous Float Slider
- **Range:** `4.0` to `32.0` px
- **Default:** `14.0` px
- **Behavior:** Customizes **visual rendering & UI responsiveness** (`4.0` to `32.0` `px`, default `14.0`) in the desktop plugin window without affecting the audio DSP thread.

### 5. Distance Ring Count (`ui_dist_ring_count`)

- **Type:** Continuous Float Slider
- **Range:** `1.0` to `8.0` rings
- **Default:** `4.0` rings
- **Behavior:** Customizes **visual rendering & UI responsiveness** (`1.0` to `8.0` `rings`, default `4.0`) in the desktop plugin window without affecting the audio DSP thread.

### 6. Coordinate Readout Decimals (`ui_coord_precision`)

- **Type:** Continuous Float Slider
- **Range:** `0.0` to `3.0` dec
- **Default:** `1.0` dec
- **Behavior:** Customizes **visual rendering & UI responsiveness** (`0.0` to `3.0` `dec`, default `1.0`) in the desktop plugin window without affecting the audio DSP thread.

### 7. Node Cable Bezier Tension (`ui_cable_tension`)

- **Type:** Continuous Float Slider
- **Range:** `10.0` to `100.0` %
- **Default:** `55.0` %
- **Behavior:** Customizes **visual rendering & UI responsiveness** (`10.0` to `100.0` `%`, default `55.0`) in the desktop plugin window without affecting the audio DSP thread.

### 8. Node Cable Stroke Width (`ui_cable_thickness`)

- **Type:** Continuous Float Slider
- **Range:** `1.0` to `5.0` px
- **Default:** `2.4` px
- **Behavior:** Customizes **visual rendering & UI responsiveness** (`1.0` to `5.0` `px`, default `2.4`) in the desktop plugin window without affecting the audio DSP thread.

### 9. Show Gold Modulation Cables (`ui_show_mod_cables`)

- **Type:** Boolean Toggle
- **Range:** Off (0) / On (1)
- **Default:** On
- **Behavior:** Enables or disables **Show Gold Modulation Cables** (`Default: On`). Toggling this off bypasses this processing stage or visual feature with zero-allocation atomic state switching.

### 10. Show Per-Pin L/R/SC/MIDI Labels (`ui_show_pin_labels`)

- **Type:** Boolean Toggle
- **Range:** Off (0) / On (1)
- **Default:** On
- **Behavior:** Enables or disables **Show Per-Pin L/R/SC/MIDI Labels** (`Default: On`). Toggling this off bypasses this processing stage or visual feature with zero-allocation atomic state switching.

### 11. Show Node Graph Dot Grid (`ui_graph_dot_grid`)

- **Type:** Boolean Toggle
- **Range:** Off (0) / On (1)
- **Default:** On
- **Behavior:** Enables or disables **Show Node Graph Dot Grid** (`Default: On`). Toggling this off bypasses this processing stage or visual feature with zero-allocation atomic state switching.

### 12. 3D Viewport Refresh Rate (`ui_fps_cap`)

- **Type:** Continuous Float Slider
- **Range:** `15.0` to `120.0` fps
- **Default:** `60.0` fps
- **Behavior:** Customizes **visual rendering & UI responsiveness** (`15.0` to `120.0` `fps`, default `60.0`) in the desktop plugin window without affecting the audio DSP thread.

### 13. Auto-Snapshot Interval (`ui_autosave_sec`)

- **Type:** Continuous Float Slider
- **Range:** `10.0` to `300.0` s
- **Default:** `60.0` s
- **Behavior:** Customizes **visual rendering & UI responsiveness** (`10.0` to `300.0` `s`, default `60.0`) in the desktop plugin window without affecting the audio DSP thread.

### 14. Tooltip Hover Delay (`ui_tooltip_delay_ms`)

- **Type:** Continuous Float Slider
- **Range:** `100.0` to `1500.0` ms
- **Default:** `450.0` ms
- **Behavior:** Customizes **visual rendering & UI responsiveness** (`100.0` to `1500.0` `ms`, default `450.0`) in the desktop plugin window without affecting the audio DSP thread.

### 15. Reopen Last Active Workspace (`ui_remember_page`)

- **Type:** Boolean Toggle
- **Range:** Off (0) / On (1)
- **Default:** Off
- **Behavior:** Enables or disables **Reopen Last Active Workspace** (`Default: Off`). Toggling this off bypasses this processing stage or visual feature with zero-allocation atomic state switching.

### 16. Confirm Before Removing Node (`ui_confirm_remove`)

- **Type:** Boolean Toggle
- **Range:** Off (0) / On (1)
- **Default:** Off
- **Behavior:** Enables or disables **Confirm Before Removing Node** (`Default: Off`). Toggling this off bypasses this processing stage or visual feature with zero-allocation atomic state switching.

### 17. Peak Meter Hold Time (`ui_meter_peak_hold`)

- **Type:** Continuous Float Slider
- **Range:** `200.0` to `3000.0` ms
- **Default:** `1200.0` ms
- **Behavior:** Customizes **visual rendering & UI responsiveness** (`200.0` to `3000.0` `ms`, default `1200.0`) in the desktop plugin window without affecting the audio DSP thread.

### 18. Compact Inspector Sliders (`ui_compact_insp`)

- **Type:** Boolean Toggle
- **Range:** Off (0) / On (1)
- **Default:** Off
- **Behavior:** Enables or disables **Compact Inspector Sliders** (`Default: Off`). Toggling this off bypasses this processing stage or visual feature with zero-allocation atomic state switching.
