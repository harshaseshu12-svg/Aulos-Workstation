# 6. Eclipsa Audio (IAMF), 16ch HOA3 & OSC

Aulos Workstation gives both scorewriters and DAW users a complete **3rd-Order Ambisonics (`HOA3`)** and **Eclipsa Audio (IAMF)** production pipeline—plus real-time **OSC** telemetry.

---

## 1. Why Capture & Offline Eclipsa Export Exists

MuseScore Studio 4's internal mixer routes stereo (`2ch`) audio through each track's VST3 FX slot—even during **File → Export → Audio**. To let MuseScore composers export true **16-channel 3rd-Order Ambisonics** and **Eclipsa Audio (IAMF)** scenes without leaving MuseScore, Aulos Workstation includes an integrated **Capture & Offline HOA3 Renderer**:

### Step-by-Step MuseScore Eclipsa Export Workflow
1. **Stage & Automate:** Set your 3D positions, draw XY/Z paths, pin `Bar.Beat` anchors, or sync from the QML Companion.
2. **Arm Capture (`Cap`):**
   - Enable **`Cap`** in the **3D Stage** toolbar (or click **Export Eclipsa** once to arm capture).
   - While armed, `appendCapture()` records up to **10 minutes** (`48000 * 600` samples) of mono-summed audio at the host sample rate (`capture_sample_rate`).
3. **Play or Export Audio in MuseScore:**
   - Either play through your score in real time, **or** run MuseScore's **File → Export → WAV** (MuseScore renders playback through the VST3 chain during export, filling the capture buffer cleanly at full offline quality).
4. **Export 16ch HOA3 + IAMF JSON:**
   - Click **`Export Eclipsa`** (on **Home** or **3D Stage**) and choose an output `.wav` path.
   - `ExportEclipsaHOA3FromMono()` encodes the entire captured performance along your time-aligned 3D trajectory into 16-channel 3rd-Order Ambisonics.

### One-Click Bus A–D Multi-Stem WAV Export
To bounce separate orchestral stems (e.g., Strings, Brass, Woodwinds, Percussion) in a single pass:
1. Assign each section's Aulos Workstation instance to **`Send → Bus A / B / C / D`** in the **Node Graph** (or QML Companion).
2. In **Settings**, click **`Capture Stems (Bus A-D)`** so it shows `Capturing Stems (On)`, and play your score.
3. Click **`Export Bus A-D Stems...`** and pick an output folder to write `BusA_Stem.wav`–`BusD_Stem.wav` (32-bit IEEE float stereo WAVs).

---

## 2. Output File Formats (`ACN` / `SN3D` + `.eclipsa_iamf.json`)

Every Eclipsa export produces **two synchronized files**:

1. **`<name>.wav` — 16-Channel 32-Bit IEEE Float WAV (`AmbiX`)**
   - **Channels `0..15`:** 3rd-Order Ambisonics (`(3 + 1)² = 16` channels).
   - **Ordering:** **ACN** (Ambisonics Channel Number `0..15`).
   - **Normalization:** **SN3D** (Schmidt Semi-Normalized).
   - **Sample Format:** 32-bit IEEE float (or 16/24-bit via `iamf_export_bitdepth` in Settings).
2. **`<name>.eclipsa_iamf.json` — Eclipsa / IAMF Scene Manifest**
   - Records `ambisonics_order: 3`, `channel_count: 16`, `channel_ordering: "ACN"`, `normalization: "SN3D"`, sample rate, sample count, IAMF profile tier, target LUFS (`iamf_target_lufs`), true-peak ceiling (`iamf_true_peak_ceil`), and binaural-render hint.

---

## 3. Direct Real-Time 16ch HOA3 in DAWs

In VST3 hosts that natively support 16-channel Ambisonics tracks (such as **Reaper**, **Nuendo**, or **Cubase Pro**):
- `setBusArrangements()` negotiates `SpeakerArr::kAmbi3rdOrderACN` (`16ch`) directly as the plugin's live output bus (`hoa_output_mode = true`).
- Aulos Workstation outputs real-time 16-channel ACN/SN3D audio directly to the DAW track without needing the offline capture step.
- It can also decode incoming **1st-order (`4ch`), 2nd-order (`9ch`), or 3rd-order (`16ch`)** HOA buses down to binaural stereo when monitoring on headphones!

---

## 4. Real-Time UDP OSC Telemetry

Aulos Workstation opens a non-blocking UDP OSC socket (`openOscSocket()`) to stream live spatial coordinates and automation values to external spatial renderers, lighting desks, or VR engines.
- Configure transmission rate (`osc_rate_hz`), timestamped `#bundle` framing (`osc_bundle_enable`), and `0..1` normalization (`osc_normalize_01`) under **Settings → Timecode & Mod**.
