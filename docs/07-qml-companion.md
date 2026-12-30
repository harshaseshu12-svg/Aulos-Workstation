# 7. QML Companion (MuseScore Global Score Sync)

**`AulosWorkstationCompanion.qml`** bridges your entire MuseScore Studio 4 score with every **Aulos Workstation VST3** instance in your project.

---

## Opening the Companion

In MuseScore Studio 4, open **Plugins → Aulos Workstation Companion** (after enabling it in **Plugins → Plugin Manager**). When launched, it automatically scans the active score (`curScore`).

---

## Features Inside the QML Companion

1. **Score Scanner (`Scan Score`):**
   - Reads all staves (`curScore.parts`), classifies each instrument, and extracts:
     - **Rehearsal Marks (`REHEARSAL_MARK`)** → `Bar.Beat` trajectory anchors.
     - **Score Dynamics (`pp` through `fff`)** → Dynamic `MSEG` automation curve.
2. **5 Ensemble Seating Presets:**
   - `Symphonic Orchestra` (Strings left-to-right, Woodwinds center-back, Brass/Timpani rear, Choir elevated; auto-suggests `Bus A` sidechain between Timpani/Percussion and Choir)
   - `String Quartet`
   - `Choir Arc`
   - `Big Band / Jazz`
   - `360° Surround Circle`
3. **Interactive 2D Orchestra Stage Map:**
   - Visualizes every scanned part as a labeled orb around the listener.
   - **Click and drag any orb** on the stage to reposition its `Azimuth` and `Distance` live.
4. **Per-Part Fine Tuning & Bus A–D Routing:**
   - Click any part in the right-hand list to adjust its **`Azimuth`**, **`Elevation`**, **`Distance`**, **`Bus Send` (`Off`, `Bus A–D`)**, and **`Bus Recv` (`Off`, `Bus A–D`)**.
5. **Dynamic MSEG & Anchors Preview:**
   - Displays the extracted `pp–fff` dynamic curve and rehearsal-mark anchor count before syncing.

---

## Default Symphonic Orchestra Seating Table

When **Symphonic Orchestra** is selected, `classifyByPreset()` assigns each matched instrument staff the following defaults:

| Instrument Match | Azimuth | Elevation | Distance | Spread | Room | Bus Suggestion |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `Violin 1` / `Violins I` | `-42°` | `+4°` | `2.2 m` | `34%` | `0.35` | — |
| `Violin 2` / `Violins II` | `-22°` | `+4°` | `2.3 m` | `32%` | `0.35` | — |
| `Viola` | `+12°` | `+3°` | `2.4 m` | `28%` | `0.35` | — |
| `Cello` / `Violoncello` | `+38°` | `0°` | `2.3 m` | `26%` | `0.38` | — |
| `Contrabass` / `Double Bass` | `+52°` | `-4°` | `2.8 m` | `20%` | `0.32` | — |
| `Flute` / `Piccolo` | `-16°` | `+10°` | `3.0 m` | `22%` | `0.42` | — |
| `Oboe` / `Clarinet` / `Bassoon` | `+14°` | `+8°` | `3.1 m` | `22%` | `0.42` | — |
| `Horn` | `-28°` | `+14°` | `4.2 m` | `30%` | `0.48` | — |
| `Trumpet` / `Trombone` / `Tuba` | `+28°` | `+14°` | `4.2 m` | `30%` | `0.48` | — |
| `Timpani` / `Perc` / `Drum` | `0°` | `+12°` | `4.6 m` | `38%` | `0.45` | `Send → Bus A` |
| `Choir` / `Soprano` / `Alto` / `Tenor` / `Vocal` | `0°` | `+28°` | `2.6 m` | `48%` | `0.50` | `Recv ← Bus A` |

---

## Score Dynamic (`pp–fff`) to MSEG Mapping

When scanning `Segment.ChordRest` annotations, `Element.DYNAMIC` markings map to normalized MSEG curve points (`0.0–1.0`):

| Dynamic Marking | MSEG Y Value |
| :--- | :--- |
| `pp` | `0.22` |
| `p` | `0.32` |
| `mp` | `0.48` |
| `mf` | `0.60` |
| `f` | `0.72` |
| `ff` | `0.85` |
| `fff` | `0.95` |

---

## Syncing to Your VST3 Instances

1. Click **`Sync to VST3`** in the QML Companion.
   - Writes `aulos_score_sync.json` to:
     - **macOS / Linux:** `/tmp/aulos_score_sync.json`
     - **Windows:** `C:\Users\Public\aulos_score_sync.json`
2. Inside any **Aulos Workstation** VST3 window:
   - On **Home**, click **`Sync QML Score`**.
   - On Windows/Linux, use the **`Part`** dropdown next to `Sync QML Score` to select which staff from the score (`Violin 1`, `Cello`, `Flute`, etc.) to apply to that VST3 instance.
