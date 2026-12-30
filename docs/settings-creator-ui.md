# 8.7 Creator UI (18 Settings)

Controls the 3D Stage viewport rendering, source orb glow, grid subdivisions, cable styling, meter ballistics, and desktop performance.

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

## Detailed Parameter-by-Parameter Guide

### 1. Liquid-Glass Backdrop Opacity (`ui_glass_blur`)

- **Type:** Continuous Float Slider
- **Range:** `20.0` to `100.0` %
- **Default:** `85.0` %
- **What It Does:** Controls the translucency/blur opacity of inspector panels on the macOS Liquid-Glass UI.
- **Practical Tip:** Lower for higher contrast; raise for subtle frosted glass.

### 2. OLED Black Contrast Boost (`ui_oled_contrast`)

- **Type:** Continuous Float Slider
- **Range:** `50.0` to `120.0` %
- **Default:** `100.0` %
- **What It Does:** Boosts deep obsidian black background contrast (`0.0–1.0`) for OLED/HDR displays.
- **Practical Tip:** Default `0.85` makes cyan waveforms and nodes pop cleanly.

### 3. 3D Stage Grid Subdivisions (`ui_stage_grid_density`)

- **Type:** Continuous Float Slider
- **Range:** `4.0` to `24.0` div
- **Default:** `10.0` div
- **What It Does:** Number of grid subdivisions drawn on the 3D Stage floor.
- **Practical Tip:** Increase for finer visual alignment when drawing paths.

### 4. 3D Source Orb Glow Radius (`ui_orb_glow_radius`)

- **Type:** Continuous Float Slider
- **Range:** `4.0` to `32.0` px
- **Default:** `14.0` px
- **What It Does:** Radius of the cyan radial halo around the active 3D Source Orb.
- **Practical Tip:** Purely visual—does not affect audio.

### 5. Distance Ring Count (`ui_dist_ring_count`)

- **Type:** Continuous Float Slider
- **Range:** `1.0` to `8.0` rings
- **Default:** `4.0` rings
- **What It Does:** Number of concentric meter rings drawn around the listener on the 3D Stage.
- **Practical Tip:** Default `5` rings (`2 m, 4 m, 6 m, 8 m, 10 m`).

### 6. Coordinate Readout Decimals (`ui_coord_precision`)

- **Type:** Continuous Float Slider
- **Range:** `0.0` to `3.0` dec
- **Default:** `1.0` dec
- **What It Does:** Number of decimal places displayed on Azimuth, Elevation, and Distance readouts.
- **Practical Tip:** Use `1` for clean reading or `2` for surgical G-Code calibration.

### 7. Node Cable Bezier Tension (`ui_cable_tension`)

- **Type:** Continuous Float Slider
- **Range:** `10.0` to `100.0` %
- **Default:** `55.0` %
- **What It Does:** Horizontal bezier control-point curvature for Node Graph cables.
- **Practical Tip:** Higher values create sweeping curved patch cords; lower values look taut.

### 8. Node Cable Stroke Width (`ui_cable_thickness`)

- **Type:** Continuous Float Slider
- **Range:** `1.0` to `5.0` px
- **Default:** `2.4` px
- **What It Does:** Stroke width in pixels of Node Graph audio, MIDI, and CV cables.
- **Practical Tip:** Increase on 4K/HiDPI screens for easier visual tracing.

### 9. Show Gold Modulation Cables (`ui_show_mod_cables`)

- **Type:** Boolean Toggle
- **Range:** Off (0) / On (1)
- **Default:** On
- **What It Does:** Shows or hides gold modulation routing indicators on the Node Graph canvas.
- **Practical Tip:** Toggle `Off` to declutter dense 32-slot graphs.

### 10. Show Per-Pin L/R/SC/MIDI Labels (`ui_show_pin_labels`)

- **Type:** Boolean Toggle
- **Range:** Off (0) / On (1)
- **Default:** On
- **What It Does:** Displays `L`, `R`, `SC`, `M`, and `CV` text labels next to node pins.
- **Practical Tip:** Helpful while learning custom routing; hide for ultra-compact nodes.

### 11. Show Node Graph Dot Grid (`ui_graph_dot_grid`)

- **Type:** Boolean Toggle
- **Range:** Off (0) / On (1)
- **Default:** On
- **What It Does:** Toggles the subtle background alignment grid on the Node Graph canvas.
- **Practical Tip:** Purely visual.

### 12. 3D Viewport Refresh Rate (`ui_fps_cap`)

- **Type:** Continuous Float Slider
- **Range:** `15.0` to `120.0` fps
- **Default:** `60.0` fps
- **What It Does:** Target UI redraw frame rate (`30–120 FPS`).
- **Practical Tip:** Lower to `30 FPS` on laptops/Chromebooks to save battery without affecting audio.

### 13. Auto-Snapshot Interval (`ui_autosave_sec`)

- **Type:** Continuous Float Slider
- **Range:** `10.0` to `300.0` s
- **Default:** `60.0` s
- **What It Does:** Interval in seconds for automatic UI state snapshots.
- **Practical Tip:** Protects complex 32-node graphs while editing.

### 14. Tooltip Hover Delay (`ui_tooltip_delay_ms`)

- **Type:** Continuous Float Slider
- **Range:** `100.0` to `1500.0` ms
- **Default:** `450.0` ms
- **What It Does:** Hover delay in milliseconds before parameter tooltips appear.
- **Practical Tip:** Lower for faster discovery; raise to keep tooltips out of the way.

### 15. Reopen Last Active Workspace (`ui_remember_page`)

- **Type:** Boolean Toggle
- **Range:** Off (0) / On (1)
- **Default:** Off
- **What It Does:** Reopens the last active workspace tab (`Home`, `3D Stage`, `Node Graph`, `Mod Matrix`, `Settings`) when reopening the plugin window.
- **Practical Tip:** Keep `On` for fast workflow.

### 16. Confirm Before Removing Node (`ui_confirm_remove`)

- **Type:** Boolean Toggle
- **Range:** Off (0) / On (1)
- **Default:** Off
- **What It Does:** Prompts for confirmation before deleting a populated FX slot from the Node Graph.
- **Practical Tip:** Prevents accidental removal of configured VST3 chains.

### 17. Peak Meter Hold Time (`ui_meter_peak_hold`)

- **Type:** Continuous Float Slider
- **Range:** `200.0` to `3000.0` ms
- **Default:** `1200.0` ms
- **What It Does:** Hold duration in milliseconds for peak meter indicators.
- **Practical Tip:** Default `800–1200 ms` makes transient peaks easy to spot.

### 18. Compact Inspector Sliders (`ui_compact_insp`)

- **Type:** Boolean Toggle
- **Range:** Off (0) / On (1)
- **Default:** Off
- **What It Does:** Switches inspector parameter sliders to a tighter vertical pitch so more VST3 knobs fit on screen at once.
- **Practical Tip:** Great for plugins with 30+ parameters like `dearVR PRO 2`.
