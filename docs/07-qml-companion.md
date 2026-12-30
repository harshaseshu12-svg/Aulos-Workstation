# 7. QML Companion (MuseScore Global Score Sync)

**`AulosWorkstationCompanion.qml`** is a MuseScore Studio 4 QML dialog plugin that bridges your **entire multi-staff score** with every **Aulos Workstation VST3** instance across your project. Instead of manually typing coordinates and drawing dynamics on 20 separate tracks, you can stage an entire orchestra in one interactive window and sync every VST3 instance in seconds.

---

## 1. Installation & Launching in MuseScore Studio 4

- **Windows:** Installed automatically by `Aulos-Workstation-4.4-Windows-Setup.exe` into `Documents\MuseScore4\Plugins\`.
- **macOS:** Drag `AulosWorkstationCompanion.qml` from the `.dmg` into `~/Documents/MuseScore4/Plugins/`.
- **Linux / Chromebook:** Copy `AulosWorkstationCompanion.qml` (from Release `v4.4.0`) into `~/.local/share/MuseScore/MuseScore4/plugins/`.

To enable it:
1. Open MuseScore Studio 4 → **Plugins → Plugin Manager**.
2. Check **`Aulos Workstation Companion`** and click **OK**.
3. Open any score and click **Plugins → Aulos Workstation Companion**.

---

## 2. Score Scanner (`Scan Score`)

When the dialog opens (or whenever you click **`Scan Score`**), it inspects `curScore`:
- **Staves (`curScore.parts`):** Collects every part's name (`partName`) and index.
- **Rehearsal Marks (`Element.REHEARSAL_MARK`):** Extracts rehearsal letters/markers and converts their measure position into `Bar.Beat` trajectory anchors (`{ bar, beat: 1.0, label }`).
- **Dynamic Markings (`Element.DYNAMIC`):** Scans `Segment.ChordRest` annotations across the score and maps `pp` through `fff` into a normalized **MSEG automation curve** (`0.0–1.0`).

---

## 3. Ensemble Seating Presets (5 Modes)

Use the top-right preset selector to auto-stage all staves for your ensemble:

| Preset | Behavior |
| :--- | :--- |
| **Symphonic Orchestra** | Classical concert seating: Strings left-to-right, Woodwinds center-back, Brass/Timpani rear, Choir elevated; auto-suggests `Bus A` sidechain between Timpani/Percussion (`Send`) and Choir (`Recv`). |
| **String Quartet** | Intimate semi-circle: Violin 1 (`-45°`), Violin 2 (`-15°`), Viola (`+18°`), Cello (`+45°`) at `2.0–2.2 m`. |
| **Choir Arc** | Evenly fans all voices from `-60°` to `+60°` at `+18°` elevation and `44%` spread. |
| **Big Band / Jazz** | Places Drums (`-25°`, `Send → Bus A`), Bass (`+25°`, `Recv ← Bus A`), Piano/Guitar (`-35°`), Saxes (`-18°..+18°`), and Brass rear (`+16°..+46°`, `3.8 m`). |
| **360° Surround Circle** | Distributes all parts evenly around `-180°..+180°` with alternating `+12°` / `-4°` elevation. |

### Default Symphonic Orchestra Seating Table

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

## 4. Interactive 2D Orchestra Stage Map & Fine-Tuning

- **Left Stage Canvas:** Every scanned instrument appears as a labeled glowing orb around the listener. **Click and drag any orb** directly on the stage to reposition its `Azimuth` and `Distance` live.
- **Bottom-Left MSEG & Anchor Preview:** Visualizes the extracted `pp–fff` dynamic curve and displays the count of scanned rehearsal anchors.
- **Right Part List & Sliders:** Click any part row to highlight it on the stage and fine-tune its **`Azimuth` (`-180°..+180°`)**, **`Elevation` (`-90°..+90°`)**, **`Distance` (`0.5–10.0 m`)**, **`Bus Send` (`Off`, `Bus A–D`)**, and **`Bus Recv` (`Off`, `Bus A–D`)**.

### Dynamic (`pp–fff`) to MSEG Mapping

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

## 5. Syncing `aulos_score_sync.json` to Your VST3 Instances

1. Click **`Sync to VST3`** in the QML Companion. It writes a JSON bridge file to:
   - **macOS / Linux:** `/tmp/aulos_score_sync.json`
   - **Windows:** `C:\Users\Public\aulos_score_sync.json`
2. Open any **Aulos Workstation 4.4** VST3 instance on your MuseScore Mixer:
   - On **Home**, click **`Sync QML Score`**.
   - On Windows/Linux, use the **`Part`** dropdown right next to `Sync QML Score` to pick which staff (`Violin 1`, `Cello`, `Flute`, etc.) that specific VST3 instance should load.

### Example `aulos_score_sync.json` Payload
```json
{
  "version": "4.4.0",
  "score": "Symphony No. 1",
  "parts": [
    { "index": 0, "name": "Violin 1", "az": -42, "el": 4, "dist": 2.2, "spread": 34, "room": 0.35, "busSend": 0, "busRecv": 0 },
    { "index": 1, "name": "Timpani",  "az": 0,   "el": 12,"dist": 4.6, "spread": 38, "room": 0.45, "busSend": 1, "busRecv": 0 }
  ],
  "anchors": [
    { "bar": 17, "beat": 1.0, "label": "A" }
  ],
  "mseg": [
    { "x": 0.0, "y": 0.35 },
    { "x": 0.25, "y": 0.72 },
    { "x": 1.0, "y": 0.72 }
  ]
}
```
