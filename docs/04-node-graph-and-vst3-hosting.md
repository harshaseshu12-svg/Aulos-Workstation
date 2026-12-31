# 4. Modular Node Graph & VST3 Hosting

The **Node Graph** turns Aulos Workstation into an in-process modular **VST3** workstation directly inside MuseScore Studio 4 or any DAW. Instead of being locked into a rigid serial mixer strip, you can wire up to **32 third-party VST3 plugins** in series, parallel, split-band, or sidechain topologies—complete with **per-pin MIDI routing**, **multi-channel surround bus negotiation**, and **DAG Plugin Delay Compensation (PDC)**.

> **VST3 Hosting Only:** Built-in third-party plugin hosting supports **VST3 plugins only** (macOS, Windows, and Linux). Audio Units (AU) are not supported. `Aulos Workstation.vst3` is automatically skipped during scanning to prevent self-recursion.

---

## 1. Graph Architecture (35 Nodes & 5 Pin Types)

Every Aulos Workstation instance owns an independent, lock-free-evaluated audio/MIDI Directed Acyclic Graph (`kNumGraphNodes = 35`):

| Node ID | Name | Role | Inputs | Outputs |
| :--- | :--- | :--- | :--- | :--- |
| `0` | **Audio In** (`kNodeAudioIn`) | Receives host stereo audio + `Bus A–D` receive + host `IEventList` MIDI | — | `L`, `R`, `MIDI` |
| `1..32` | **FX 1 – FX 32** (`kNodeSlotBase`) | Up to 32 hosted third-party VST3 plugin slots | `L`, `R`, `SC`, `MIDI`, `CV` | `L`, `R`, `MIDI`, `CV` |
| `33` | **3D Spatial** (`kNodeSpatial`) | Internal 3D Binaural HRTF / 16ch HOA3 Spatializer | `L`, `R` | `L`, `R` |
| `34` | **Audio Out** (`kNodeAudioOut`) | Final master output returned to MuseScore / your DAW | `L`, `R` | — |

### Per-Pin Signal Types
1. **`L` (`kPinAudioL`, Cyan):** Left audio channel.
2. **`R` (`kPinAudioR`, Blue):** Right audio channel.
3. **`SC` (`kPinSidechain`, Orange):** Sidechain audio input (sums into the slot's sidechain/auxiliary input, optionally high-pass filtered via `host_sc_hpf_hz`).
4. **`M` (`kPinMIDI`, Green):** Sample-accurate VST3 MIDI event stream (`Steinberg::Vst::IEventList`: Note On, Note Off, Poly Pressure, CC, Pitch Bend).
5. **`CV` (`kPinModCV`, Purple):** Control-voltage modulation pin.

Multiple cables can **sum** into any input pin (with optional `host_sum_comp_db` headroom compensation) or **split** out of any output pin to feed parallel processing chains.

### One-Click FX Chain Freeze (`Freeze FX`)
Click **`Freeze FX`** in the Node Graph toolbar to capture the rendered stereo output of your active 32-slot VST3 chain into RAM (`Capturing`), then click **`Lock Frozen`** to switch to **0% FX CPU Frozen Playback** (bypassing heavy synths/reverbs while playing back the captured audio). Click **`Unfreeze FX`** at any time to return to live processing.

---

## 2. Topological Execution & Cycle Guard

During every audio block (`process()`), Aulos Workstation runs **Kahn's topological sort** (`indeg[]` + queue) across all 35 nodes:
- Pre-allocated per-node buffers (`node_in_l_`, `node_in_r_`, `node_out_l_`, `node_out_r_`) eliminate heap allocations on the real-time audio thread.
- **Strict Cycle Guard (`host_cycle_reject`):** Feedback loops are automatically rejected so a mis-wired cable can never cause an infinite feedback explosion or freeze your DAW.
- **Per-Node Mixing:** Each FX slot applies equal-power (`cos`/`sin`) **Wet/Dry** blending (`0–100%`) and **Output Gain** (`0.00x–2.00x`), plus **Active** (bypass) and **Solo** (`Solo-in-Place` mutes parallel un-soloed FX slots).

---

## 3. Toolbar & Canvas Controls

- **`+ Add Plugin Node`:** Activates the next free slot (`FX 1..32`) on the canvas and focuses it in the right-hand **FX Inspector**.
- **`Auto-Layout`:** Cleanly arranges `Audio In`, active `FX` nodes, `3D Spatial`, and `Audio Out` in a readable left-to-right grid.
- **`Reset Cables`:** Restores the clean default stereo routing (`Audio In → 3D Spatial → Audio Out`).
- **`Bus Send` / `Bus Recv`:** Connects this track to any of the 4 global **Cross-Track Buses (`Bus A–D`)**.
- **`PDC: X smp` Badge:** Displays the total DAG Plugin Delay Compensation latency reported to MuseScore / your DAW.
- **Mouse Controls:**
  - **Click a node card:** Selects it in the **FX Inspector**.
  - **Drag a node card:** Repositions it freely on the canvas.
  - **Click Output Pin → Click Input Pin:** Draws a new bezier cable between those exact pins.
  - **Right-click a cable** *(macOS)*: Deletes that cable.

---

## 4. FX Inspector & Native `Open UI`

Selecting any `FX` node opens its **FX Inspector** on the right:

### Google-Style Plugin Search
Type into the search box to filter installed VST3 plugins immediately:
- **Multi-word:** `reverb hall` matches plugins containing both words.
- **Exclusion:** `reverb -delay` hides delay plugins.
- **Fuzzy matching:** `dvrp` finds `dearVR PRO 2`.

### Native Third-Party Editor Windows (`Open UI`)
Click **`Open UI`** to launch the hosted VST3 plugin's own graphical interface in a floating native window:
- **macOS:** Creates a Cocoa `NSWindow` (`kPlatformTypeNSView`) *before* calling `IPlugView::attached()`, supporting both single-component and **separate-component VST3 plugins** (such as `dearVR PRO 2.vst3`) via full `HostAppContext` (`IHostApplication` + `IComponentHandler`), `IConnectionPoint::connect()`, and initial `getState()` → `setComponentState()` synchronization.
- **Windows:** Creates a top-level Win32 `HWND` (`kPlatformTypeHWND`) sized to `vstView->getSize()`, pumped inside the plugin's Win32 message loop.
- **Linux / Chromebook:** Dynamically loads `libX11.so.6`, creates a top-level X11 window (`kPlatformTypeX11EmbedWindowID`) with `WM_DELETE_WINDOW` handling, and attaches the VST3 view cleanly.

---

## 5. MIDI Routing, Multi-Channel Surround Negotiation & DAG PDC

### Per-Pin MIDI Routing (`HostEventList`)
- Incoming `data.inputEvents` from MuseScore or your DAW are copied into `node_midi_out_[kNodeAudioIn]` using a lock-free, pre-allocated `256`-event `HostEventList` (`IEventList`).
- Newly auto-wired FX slots automatically receive `{Audio In, FX, kPinMIDI, kPinMIDI}`.
- When `slot.process()` runs, `pd.inputEvents` delivers Note On/Off, Poly Pressure, CC, and Pitch Bend to the hosted VST3, and `pd.outputEvents` captures any generated MIDI to forward along downstream `MIDI` cables.

### Multi-Channel / Surround Bus Negotiation (Up to 16 Channels)
- When loading a VST3 plugin (`loadVST3Locked()`), Aulos Workstation negotiates the best supported speaker arrangement via `setBusArrangements()` / `getBusArrangement()`, probing `kStereo` (`2ch`), `k71_4` (`12ch`), `k51` (`6ch`), `kAmbi3rdOrderACN` (`16ch`), and `kMono` (`1ch`).
- Pre-allocated channel buffers (`kMaxHostedChannels = 16`) ensure surround/spatial third-party VST3 plugins initialize cleanly and fold down smoothly to stereo when feeding stereo graph edges.

### DAG Plugin Delay Compensation (PDC)
- Every loaded VST3 slot reports its internal latency (`vst_proc_->getLatencySamples()`, e.g., `1024` samples for `dearVR PRO 2.vst3`).
- Before executing nodes each block, Aulos Workstation computes each node's cumulative `arrival_lat[u]` in topological order:
  $$\text{arrival\_lat}[u] = \max_{(p \to u)} (\text{arrival\_lat}[p] + \text{node\_lat}[p])$$
- Any faster/parallel branch arriving early at node `u` is automatically delayed by `arrival_lat[u] - (arrival_lat[p] + node_lat[p])` samples using pre-allocated `PdcDelayLine` ring buffers (up to `48,000` samples), eliminating comb filtering and phasing on parallel splits.
- The total end-to-end graph latency (`arrival_lat[kNodeAudioOut]`) is reported to MuseScore / your DAW via `getLatencySamples()`.
