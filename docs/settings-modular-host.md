# 8.5 Modular Host (20 Settings)

Controls the 32-slot VST3 plugin host: DAG topological execution, Plugin Delay Compensation (PDC), MIDI routing, silence auto-bypass, and Cross-Track Bus A–D.

## Quick Reference Table

| # | Setting Name | Key | Type | Range | Default | Unit |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | **Plugin Delay Compensation (PDC)** | `host_pdc_enable` | Toggle | Off / On | On | — |
| 2 | **Auto-Bypass Silent Nodes** | `host_auto_bypass_sil` | Toggle | Off / On | Off | — |
| 3 | **Silence Gate Threshold** | `host_silence_thresh` | Slider | `-120.0` .. `-40.0` | `-90.0` | dBFS |
| 4 | **Multi-Cable Sum Trim** | `host_sum_comp_db` | Slider | `-12.0` .. `0.0` | `0.0` | dB |
| 5 | **Sidechain Pin Highpass** | `host_sc_hpf_hz` | Slider | `20.0` .. `500.0` | `80.0` | Hz |
| 6 | **MIDI Thru to All Nodes** | `host_midi_thru` | Toggle | Off / On | On | — |
| 7 | **MIDI Channel (0=Omni, 1..16)** | `host_midi_chan_filter` | Slider | `0.0` .. `16.0` | `0.0` | ch |
| 8 | **Pass MIDI Program Changes** | `host_prog_chg_pass` | Toggle | Off / On | On | — |
| 9 | **Live Param Detect Sensitivity** | `host_detect_thresh` | Slider | `0.5` .. `10.0` | `1.5` | % |
| 10 | **Param Detect Poll Interval** | `host_detect_poll_ms` | Slider | `20.0` .. `250.0` | `100.0` | ms |
| 11 | **Out-of-Process AU Guard** | `host_au_sandbox_safe` | Toggle | Off / On | On | — |
| 12 | **Hosted VST3 UI HiDPI Scale** | `host_vst3_gui_scale` | Slider | `50.0` .. `200.0` | `100.0` | % |
| 13 | **Realtime Audio Thread Boost** | `host_thread_priority` | Toggle | Off / On | On | — |
| 14 | **Max Block Size Guard** | `host_max_block_guard` | Slider | `512.0` .. `8192.0` | `4096.0` | smp |
| 15 | **Allow L/R Pin Cross-Wiring** | `host_pin_cross_allow` | Toggle | Off / On | On | — |
| 16 | **Strict Feedback Cycle Guard** | `host_cycle_reject` | Toggle | Off / On | On | — |
| 17 | **Equal-Power Wet/Dry Curve** | `host_wet_dry_law` | Toggle | Off / On | On | — |
| 18 | **Solo-in-Place Node Behavior** | `host_solo_in_place` | Toggle | Off / On | On | — |
| 19 | **Auto-Wire New Node to Bus** | `host_auto_wire_new` | Toggle | Off / On | Off | — |
| 20 | **Include AU Instruments/Mixers** | `host_scan_au_musicfx` | Toggle | Off / On | On | — |

---

## Detailed Parameter-by-Parameter Guide

### 1. Plugin Delay Compensation (PDC) (`host_pdc_enable`)

- **Type:** Boolean Toggle
- **Range:** Off (0) / On (1)
- **Default:** On
- **What It Does:** Enables **DAG Plugin Delay Compensation (PDC)** across all Node Graph branches and reports total latency to the host.
- **Practical Tip:** Always leave `On` whenever hosting lookahead or linear-phase VST3 plugins (like `dearVR PRO 2`, which has `1024` samples latency).

### 2. Auto-Bypass Silent Nodes (`host_auto_bypass_sil`)

- **Type:** Boolean Toggle
- **Range:** Off (0) / On (1)
- **Default:** Off
- **What It Does:** Automatically skips processing hosted VST3 nodes when input audio falls below the silence threshold.
- **Practical Tip:** Saves substantial CPU in large MuseScore orchestral scores during tacet measures.

### 3. Silence Gate Threshold (`host_silence_thresh`)

- **Type:** Continuous Float Slider
- **Range:** `-120.0` to `-40.0` dBFS
- **Default:** `-90.0` dBFS
- **What It Does:** Silence gate threshold in dBFS used by Auto-Bypass Silent Nodes.
- **Practical Tip:** Default `-80 dB` safely preserves long reverb tails before sleeping a node.

### 4. Multi-Cable Sum Trim (`host_sum_comp_db`)

- **Type:** Continuous Float Slider
- **Range:** `-12.0` to `0.0` dB
- **Default:** `0.0` dB
- **What It Does:** Automatic gain trim applied when multiple output cables sum into the same input pin.
- **Practical Tip:** Prevents +6 dB jumps when wiring parallel FX chains.

### 5. Sidechain Pin Highpass (`host_sc_hpf_hz`)

- **Type:** Continuous Float Slider
- **Range:** `20.0` to `500.0` Hz
- **Default:** `80.0` Hz
- **What It Does:** High-pass filter cutoff applied to the Sidechain (`SC`) input pin so sub-rumble doesn't false-trigger ducking.
- **Practical Tip:** Set `60–120 Hz` when sidechaining to full-range drum/orchestra buses.

### 6. MIDI Thru to All Nodes (`host_midi_thru`)

- **Type:** Boolean Toggle
- **Range:** Off (0) / On (1)
- **Default:** On
- **What It Does:** Forwards incoming host MIDI events through to all active VST3 nodes even without an explicit MIDI cable.
- **Practical Tip:** Convenient for layering multiple synths; turn `Off` for strict per-pin MIDI cable routing.

### 7. MIDI Channel (0=Omni, 1..16) (`host_midi_chan_filter`)

- **Type:** Continuous Float Slider
- **Range:** `0.0` to `16.0` ch
- **Default:** `0.0` ch
- **What It Does:** Filters incoming MIDI routed to hosted nodes (`0 = Omni` all channels, `1..16` specific MIDI channel).
- **Practical Tip:** Use to isolate multi-timbral score staves.

### 8. Pass MIDI Program Changes (`host_prog_chg_pass`)

- **Type:** Boolean Toggle
- **Range:** Off (0) / On (1)
- **Default:** On
- **What It Does:** Passes MIDI Program Change messages through to hosted VST3 instruments.
- **Practical Tip:** Enable if your score uses Program Changes to switch articulations.

### 9. Live Param Detect Sensitivity (`host_detect_thresh`)

- **Type:** Continuous Float Slider
- **Range:** `0.5` to `10.0` %
- **Default:** `1.5` %
- **What It Does:** Minimum parameter delta required for Live Parameter Detect (`Detect` button on macOS) to lock onto a knob.
- **Practical Tip:** Lower if subtle mouse movements aren't registering.

### 10. Param Detect Poll Interval (`host_detect_poll_ms`)

- **Type:** Continuous Float Slider
- **Range:** `20.0` to `250.0` ms
- **Default:** `100.0` ms
- **What It Does:** Polling interval in milliseconds when Live Parameter Detect scans hosted VST3 parameters.
- **Practical Tip:** Default `40 ms` feels instantaneous with zero audio-thread impact.

### 11. Out-of-Process AU Guard (`host_au_sandbox_safe`)

- **Type:** Boolean Toggle
- **Range:** Off (0) / On (1)
- **Default:** On
- **What It Does:** Legacy compatibility guard flag (Aulos Workstation 4.4 uses VST3 hosting only).
- **Practical Tip:** Kept for `.aulos` patch backwards compatibility.

### 12. Hosted VST3 UI HiDPI Scale (`host_vst3_gui_scale`)

- **Type:** Continuous Float Slider
- **Range:** `50.0` to `200.0` %
- **Default:** `100.0` %
- **What It Does:** HiDPI scale hint passed to hosted third-party VST3 editor windows.
- **Practical Tip:** Adjust if a third-party VST3 UI appears too small or oversized on 4K displays.

### 13. Realtime Audio Thread Boost (`host_thread_priority`)

- **Type:** Boolean Toggle
- **Range:** Off (0) / On (1)
- **Default:** On
- **What It Does:** Requests real-time scheduling priority for audio-graph worker paths.
- **Practical Tip:** Keep `On` to prevent dropouts at low buffer sizes (`64–128` samples).

### 14. Max Block Size Guard (`host_max_block_guard`)

- **Type:** Continuous Float Slider
- **Range:** `512.0` to `8192.0` smp
- **Default:** `4096.0` smp
- **What It Does:** Maximum audio block size (`samples`) pre-allocated for hosted VST3 and Bus A–D buffers.
- **Practical Tip:** Default `8192` handles exotic sample rates and offline MuseScore audio exports safely.

### 15. Allow L/R Pin Cross-Wiring (`host_pin_cross_allow`)

- **Type:** Boolean Toggle
- **Range:** Off (0) / On (1)
- **Default:** On
- **What It Does:** Allows cross-wiring `L → R` or `R → L` pins in the Node Graph.
- **Practical Tip:** Leave `On` for creative mid/side and ping-pong routing.

### 16. Strict Feedback Cycle Guard (`host_cycle_reject`)

- **Type:** Boolean Toggle
- **Range:** Off (0) / On (1)
- **Default:** On
- **What It Does:** Enforces Kahn's topological DAG cycle guard, rejecting feedback loops that would cause infinite oscillation.
- **Practical Tip:** Always keep `On` for stability.

### 17. Equal-Power Wet/Dry Curve (`host_wet_dry_law`)

- **Type:** Boolean Toggle
- **Range:** Off (0) / On (1)
- **Default:** On
- **What It Does:** Uses equal-power (`cos`/`sin`) crossfading for each FX slot's Wet/Dry slider instead of linear.
- **Practical Tip:** Prevents the 3 dB volume dip at `50%` Wet/Dry.

### 18. Solo-in-Place Node Behavior (`host_solo_in_place`)

- **Type:** Boolean Toggle
- **Range:** Off (0) / On (1)
- **Default:** On
- **What It Does:** When a node's `Solo` switch is active, mutes parallel un-soloed FX slots in the graph.
- **Practical Tip:** Ideal for auditioning individual reverb/EQ nodes.

### 19. Auto-Wire New Node to Bus (`host_auto_wire_new`)

- **Type:** Boolean Toggle
- **Range:** Off (0) / On (1)
- **Default:** Off
- **What It Does:** Automatically splices newly loaded VST3 plugins into `Audio In → FX → 3D Spatial` (plus `MIDI`).
- **Practical Tip:** Leave `On` for fast workflow; turn `Off` for manual modular patching.

### 20. Include AU Instruments/Mixers (`host_scan_au_musicfx`)

- **Type:** Boolean Toggle
- **Range:** Off (0) / On (1)
- **Default:** On
- **What It Does:** Legacy scanner flag (Aulos Workstation 4.4 scans and hosts **VST3 plugins only**).
- **Practical Tip:** Kept for `.aulos` patch backwards compatibility.
