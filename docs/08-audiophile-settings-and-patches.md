# 8. 147 Audiophile Settings & `.aulos` Patches

The **Settings** workspace exposes **147 fine-grained DSP, acoustic, HOA3, MagLS, SOFA HRIR, headphone calibration, modulation, hosting, and UI parameters** (`AudiophileSettingsLibrary`). Every parameter is stored atomically (`std::atomic<float>`), updates in real time without audio dropouts, and persists inside both DAW project state and portable `.aulos` patch files.

---

## Browse All 142 Settings by Category

| Category | Count | Reference Page |
| :--- | :--- | :--- |
| **Binaural & HRTF** | 27 | [8.1 Binaural & HRTF](settings-binaural-hrtf.md) |
| **Room & Reflections** | 22 | [8.2 Room & Reflections](settings-room-reflections.md) |
| **HOA3 & Eclipsa** | 20 | [8.3 HOA3 & Eclipsa](settings-hoa3-eclipsa.md) |
| **DSP & Precision** | 22 | [8.4 DSP & Precision](settings-dsp-precision.md) |
| **Modular Host** | 20 | [8.5 Modular Host](settings-modular-host.md) |
| **Timecode & Mod** | 18 | [8.6 Timecode & Mod](settings-timecode-mod.md) |
| **Creator UI** | 18 | [8.7 Creator UI](settings-creator-ui.md) |

---

## Portable `.aulos` Patches

Save and share complete studio setups across **macOS, Windows, and Linux** using `.aulos` patch files (`SavePatchToFile` / `LoadPatchFromFile`):
- Captures:
  - Spatial coordinates (`Azimuth`, `Elevation`, `Distance`, `Stereo Width`, `Room Reflections`)
  - Trajectory keyframes & pinned `Bar.Beat` anchors
  - MSEG curve breakpoints, `MSEG Beats`, `LFO Beats`, `LFO Shape`
  - All 16 Mod Matrix routes (`enabled`, `src`, `dst`, `min`, `max`, `invert`)
  - Cross-Track `Bus A–D` send/receive assignments
  - All 142 Audiophile Settings
  - Hosted VST3 plugin slot assignments, `Active` / `Solo` / `Wet/Dry` / `Gain`, and per-pin graph cables
- Click **`Save Patch`** or **`Load Patch`** from the **Home** Quick Actions bar.
