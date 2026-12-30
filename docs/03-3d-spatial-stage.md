# 3. 3D Spatial Stage, Paths, Anchors & G-Code

The **3D Stage** lets you place any track or mix bus anywhere in 3D space around the listener and automate smooth trajectories synced to your score or DAW timeline.

---

## Spatial Engine Modes

- **Binaural HRTF (2ch Stereo Output):** Models interaural time difference (ITD), frequency-dependent head-shadowing ILD, pinna elevation notches, front/back spectral tilt, near-field proximity bass, and directional room reflections.
- **3rd-Order Ambisonics (`HOA3`, 16ch Output):** Automatically activates when the host negotiates `kAmbi3rdOrderACN` (16 channels, ACN channel order, SN3D normalization). Also supports decoding incoming 1st/2nd/3rd-order HOA streams to binaural stereo.

---

## Stage Interaction Modes

- **`Move Orb`:** Click and drag the glowing cyan source orb to set **Azimuth** (`-180°` to `+180°`) and **Distance** (`0.5 m` to `10.0 m`) in real time.
- **`Predraw XY`:** Sketch a freehand horizontal trajectory around the listener.
- **`Draw Z (Vertical)`** *(macOS split-pane 3D viewport)*: Sketch vertical elevation paths (`-90°` underneath to `+90°` overhead).
- **`Latch Record`:** Records live orb movement into keyframes as playback runs.
- **`Loop` / `Sync Host`:** Loops the drawn path continuously or locks path playback strictly to the DAW/MuseScore musical beat clock.
- **`Clear Path`:** Clears all recorded/drawn trajectory keyframes.

---

## Bar.Beat Anchors & Constant-Speed Retiming

1. Draw or load a spatial trajectory.
2. Enter a musical target position (for example, `5.1` or `16.0` quarter notes) in **Bar.Beat Anchor** and click **Pin End & Retime Path** (or click any point on macOS to open the **Bar.Beat + Ext** pill).
3. `retimeByAnchors()` rescales `beat_pos` and `time_sec` across all keyframes using **arc-length proportionality**, keeping spatial movement speed smooth and constant between pinned musical anchors.

---

## G-Code Trajectory Import & Export (`G0`–`G3`)

Aulos Workstation natively parses and exports standard 3D CNC G-Code motion paths as spatial trajectories:
- Supported commands: `G0` (rapid), `G1` (linear move), `G2` (clockwise arc with `I`/`J`), `G3` (counter-clockwise arc with `I`/`J`), `G90`/`G91` (absolute/relative), and `G20`/`G21` (inches/mm).
- **`Load G-Code`** / **`G-Code+`**: Loads `.gcode` / `.nc` / `.txt` files, normalizes bounding volume around the listener, and populates keyframes.
- **`Save G-Code`** / **`Save G`**: Exports your current spatial path as a portable `.gcode` file.
