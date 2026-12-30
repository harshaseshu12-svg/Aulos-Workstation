# 6. Eclipsa Audio (IAMF), 16ch HOA3 & OSC

Aulos Workstation supports **Google / AOM Eclipsa Audio (IAMF)** spatial export and **3rd-Order Ambisonics (HOA3)** output, plus real-time **OSC** telemetry.

---

## 16-Channel HOA3 & Eclipsa Audio Export Workflow

Because MuseScore Studio 4's mixer is stereo internally, Aulos Workstation provides an integrated **Capture & Offline Eclipsa Export** pipeline:

1. **Arm Capture (`Cap` / `Capture`):**
   - Enable **`Cap`** in the **3D Stage** toolbar (or click **Export Eclipsa** once to arm capture).
   - `appendCapture()` records up to **10 minutes** (`48000 * 600` samples) of mono-summed input during live playback **or during MuseScore's Audio Export** (since MuseScore renders playback through the VST3 chain during export).
2. **Export 16ch HOA3 + IAMF JSON:**
   - Click **Export Eclipsa** (on **Home** or **3D Stage**).
   - `ExportEclipsaHOA3FromMono()` renders your captured audio along your full 3D spatial trajectory and writes:
     - A **16-channel 32-bit IEEE float WAV** (`ACN` channel ordering, `SN3D` normalization, 3rd-Order Ambisonics).
     - A matching **`.eclipsa_iamf.json`** manifest describing the IAMF scene metadata.

---

## Direct 16ch HOA3 Bus Negotiation (DAWs)

In DAWs that support 16-channel Ambisonics tracks (such as Reaper or Nuendo), Aulos Workstation's `setBusArrangements()` negotiates `kAmbi3rdOrderACN` directly as a real-time 16-channel output bus—no offline capture step needed.

---

## Real-Time OSC Telemetry

Aulos Workstation opens a non-blocking UDP OSC socket (`openOscSocket()`) to stream spatial coordinates/automation values to external spatial renderers or companion tools.
