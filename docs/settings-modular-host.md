# 8.5 Modular Host (20 Settings)

Controls the 32-slot VST3 plugin host: DAG topological execution, Plugin Delay Compensation (PDC), MIDI event forwarding, multi-channel surround bus negotiation, thread safety, and Cross-Track Bus A–D.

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

## Detailed Parameter Guide

### 1. Plugin Delay Compensation (PDC) (`host_pdc_enable`)

- **Type:** Boolean Toggle
- **Range:** Off (0) / On (1)
- **Default:** On
- **Behavior:** Enables or disables **Plugin Delay Compensation (PDC)** (`Default: On`). Toggling this off bypasses this processing stage or visual feature with zero-allocation atomic state switching.

### 2. Auto-Bypass Silent Nodes (`host_auto_bypass_sil`)

- **Type:** Boolean Toggle
- **Range:** Off (0) / On (1)
- **Default:** Off
- **Behavior:** Enables or disables **Auto-Bypass Silent Nodes** (`Default: Off`). Toggling this off bypasses this processing stage or visual feature with zero-allocation atomic state switching.

### 3. Silence Gate Threshold (`host_silence_thresh`)

- **Type:** Continuous Float Slider
- **Range:** `-120.0` to `-40.0` dBFS
- **Default:** `-90.0` dBFS
- **Behavior:** Configures **in-process VST3 hosting & graph execution** (`-120.0` to `-40.0` `dBFS`, default `-90.0`), affecting hosted plugin buffering, Cross-Track Bus A–D, or DAG routing.

### 4. Multi-Cable Sum Trim (`host_sum_comp_db`)

- **Type:** Continuous Float Slider
- **Range:** `-12.0` to `0.0` dB
- **Default:** `0.0` dB
- **Behavior:** Configures **in-process VST3 hosting & graph execution** (`-12.0` to `0.0` `dB`, default `0.0`), affecting hosted plugin buffering, Cross-Track Bus A–D, or DAG routing.

### 5. Sidechain Pin Highpass (`host_sc_hpf_hz`)

- **Type:** Continuous Float Slider
- **Range:** `20.0` to `500.0` Hz
- **Default:** `80.0` Hz
- **Behavior:** Configures **in-process VST3 hosting & graph execution** (`20.0` to `500.0` `Hz`, default `80.0`), affecting hosted plugin buffering, Cross-Track Bus A–D, or DAG routing.

### 6. MIDI Thru to All Nodes (`host_midi_thru`)

- **Type:** Boolean Toggle
- **Range:** Off (0) / On (1)
- **Default:** On
- **Behavior:** Enables or disables **MIDI Thru to All Nodes** (`Default: On`). Toggling this off bypasses this processing stage or visual feature with zero-allocation atomic state switching.

### 7. MIDI Channel (0=Omni, 1..16) (`host_midi_chan_filter`)

- **Type:** Continuous Float Slider
- **Range:** `0.0` to `16.0` ch
- **Default:** `0.0` ch
- **Behavior:** Configures **in-process VST3 hosting & graph execution** (`0.0` to `16.0` `ch`, default `0.0`), affecting hosted plugin buffering, Cross-Track Bus A–D, or DAG routing.

### 8. Pass MIDI Program Changes (`host_prog_chg_pass`)

- **Type:** Boolean Toggle
- **Range:** Off (0) / On (1)
- **Default:** On
- **Behavior:** Enables or disables **Pass MIDI Program Changes** (`Default: On`). Toggling this off bypasses this processing stage or visual feature with zero-allocation atomic state switching.

### 9. Live Param Detect Sensitivity (`host_detect_thresh`)

- **Type:** Continuous Float Slider
- **Range:** `0.5` to `10.0` %
- **Default:** `1.5` %
- **Behavior:** Configures **in-process VST3 hosting & graph execution** (`0.5` to `10.0` `%`, default `1.5`), affecting hosted plugin buffering, Cross-Track Bus A–D, or DAG routing.

### 10. Param Detect Poll Interval (`host_detect_poll_ms`)

- **Type:** Continuous Float Slider
- **Range:** `20.0` to `250.0` ms
- **Default:** `100.0` ms
- **Behavior:** Configures **in-process VST3 hosting & graph execution** (`20.0` to `250.0` `ms`, default `100.0`), affecting hosted plugin buffering, Cross-Track Bus A–D, or DAG routing.

### 11. Out-of-Process AU Guard (`host_au_sandbox_safe`)

- **Type:** Boolean Toggle
- **Range:** Off (0) / On (1)
- **Default:** On
- **Behavior:** Enables or disables **Out-of-Process AU Guard** (`Default: On`). Toggling this off bypasses this processing stage or visual feature with zero-allocation atomic state switching.

### 12. Hosted VST3 UI HiDPI Scale (`host_vst3_gui_scale`)

- **Type:** Continuous Float Slider
- **Range:** `50.0` to `200.0` %
- **Default:** `100.0` %
- **Behavior:** Configures **in-process VST3 hosting & graph execution** (`50.0` to `200.0` `%`, default `100.0`), affecting hosted plugin buffering, Cross-Track Bus A–D, or DAG routing.

### 13. Realtime Audio Thread Boost (`host_thread_priority`)

- **Type:** Boolean Toggle
- **Range:** Off (0) / On (1)
- **Default:** On
- **Behavior:** Enables or disables **Realtime Audio Thread Boost** (`Default: On`). Toggling this off bypasses this processing stage or visual feature with zero-allocation atomic state switching.

### 14. Max Block Size Guard (`host_max_block_guard`)

- **Type:** Continuous Float Slider
- **Range:** `512.0` to `8192.0` smp
- **Default:** `4096.0` smp
- **Behavior:** Configures **in-process VST3 hosting & graph execution** (`512.0` to `8192.0` `smp`, default `4096.0`), affecting hosted plugin buffering, Cross-Track Bus A–D, or DAG routing.

### 15. Allow L/R Pin Cross-Wiring (`host_pin_cross_allow`)

- **Type:** Boolean Toggle
- **Range:** Off (0) / On (1)
- **Default:** On
- **Behavior:** Enables or disables **Allow L/R Pin Cross-Wiring** (`Default: On`). Toggling this off bypasses this processing stage or visual feature with zero-allocation atomic state switching.

### 16. Strict Feedback Cycle Guard (`host_cycle_reject`)

- **Type:** Boolean Toggle
- **Range:** Off (0) / On (1)
- **Default:** On
- **Behavior:** Enables or disables **Strict Feedback Cycle Guard** (`Default: On`). Toggling this off bypasses this processing stage or visual feature with zero-allocation atomic state switching.

### 17. Equal-Power Wet/Dry Curve (`host_wet_dry_law`)

- **Type:** Boolean Toggle
- **Range:** Off (0) / On (1)
- **Default:** On
- **Behavior:** Enables or disables **Equal-Power Wet/Dry Curve** (`Default: On`). Toggling this off bypasses this processing stage or visual feature with zero-allocation atomic state switching.

### 18. Solo-in-Place Node Behavior (`host_solo_in_place`)

- **Type:** Boolean Toggle
- **Range:** Off (0) / On (1)
- **Default:** On
- **Behavior:** Enables or disables **Solo-in-Place Node Behavior** (`Default: On`). Toggling this off bypasses this processing stage or visual feature with zero-allocation atomic state switching.

### 19. Auto-Wire New Node to Bus (`host_auto_wire_new`)

- **Type:** Boolean Toggle
- **Range:** Off (0) / On (1)
- **Default:** Off
- **Behavior:** Enables or disables **Auto-Wire New Node to Bus** (`Default: Off`). Toggling this off bypasses this processing stage or visual feature with zero-allocation atomic state switching.

### 20. Include AU Instruments/Mixers (`host_scan_au_musicfx`)

- **Type:** Boolean Toggle
- **Range:** Off (0) / On (1)
- **Default:** On
- **Behavior:** Enables or disables **Include AU Instruments/Mixers** (`Default: On`). Toggling this off bypasses this processing stage or visual feature with zero-allocation atomic state switching.
