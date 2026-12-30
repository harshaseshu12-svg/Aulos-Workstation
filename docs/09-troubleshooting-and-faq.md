# 9. Troubleshooting, DAW Notes & FAQ

### Does Aulos Workstation work with Logic Pro, GarageBand, and other DAWs?
Yes. On macOS it ships as both a **native Audio Unit (`Aulos Workstation.component`, `aufx / AuWS / Auls`, `auval`-validated)** for **Logic Pro** and **GarageBand** (with `HostCallbacks` beat/tempo sync) and a standard **VST3** plugin for Reaper, Ableton Live, Cubase, Nuendo, FL Studio, Studio One, Bitwig, Ardour, and MuseScore Studio 4.

### Does it work with exotic sample rates (e.g., 88.2 kHz, 96 kHz, 192 kHz)?
Yes. `setupProcessing()` configures the spatial DSP, envelope followers, and hosted VST3 `ProcessSetup` to the host's exact `sampleRate` dynamically.

### Why should I pick `[VST3] dearVR PRO 2` (or VST3 plugins only) inside the Node Graph?
While Aulos Workstation *itself* ships as both a VST3 and a macOS Audio Unit (`.component`), its internal 32-slot Node Graph supports **VST3 hosting only** (not Audio Units / AU). Separate-component VST3 plugins like `dearVR PRO 2.vst3` are fully supported—including all parameters, native `Open UI` editor windows, surround bus negotiation, and 1024-sample PDC alignment.

### Chromebook Crostini: `Error 62 (NEED_UPDATE)` when opening Terminal
- ChromeOS has a pending update or `cros-termina` mismatch.
- Do a full **Restart** (Power → Restart, not closing the lid), check `chrome://components` → **`cros-termina` → Check for update**, or run `vmc stop termina` in `crosh` (`Ctrl + Alt + T`) before reopening the Linux Terminal app.

### Chromebook Crostini: `Ctrl + V` doesn't paste into Terminal
- In ChromeOS Terminal, use **`Ctrl + Shift + V`** or **two-finger tap / right-click** to paste.

### Linux: `tar` prints `ignoring unknown extended header keyword`
- Harmless—GNU `tar` ignores macOS `xattr` metadata headers while extracting `Aulos Workstation.vst3` normally.

### Why is `Aulos-Workstation` freeware instead of open-source?
Aulos Workstation is distributed as **freeware** (free for personal and commercial use), while the C++ plugin source code is kept private in `Aulos-Workstation-Source`. The public `Aulos-Workstation` repository hosts the documentation, trailer, QML companion, and compiled cross-platform releases.
