# 1. Installation & First-Time Setup

Download the latest installers for your operating system from the [v4.5.0 Releases Page](https://github.com/harshaseshu12-svg/Aulos-Workstation/releases/tag/v4.5.0).

---

## macOS (Universal: Apple Silicon `arm64` + Intel `x86_64`)

### Option A: `.dmg` Installer (Recommended)
1. Download **`Aulos-Workstation-4.5-macOS-Universal.dmg`**.
2. Open the `.dmg` and drag:
   - **`Aulos Workstation.vst3`** → **`VST3`** (`/Library/Audio/Plug-Ins/VST3` or `~/Library/Audio/Plug-Ins/VST3`) for MuseScore Studio 4, Reaper, Ableton Live, Cubase, etc.
   - **`Aulos Workstation.component`** → **`Components`** (`/Library/Audio/Plug-Ins/Components` or `~/Library/Audio/Plug-Ins/Components`) for **Logic Pro** and **GarageBand** (`Audio Units → Aulos → Aulos Workstation`).
3. To install the QML Companion, copy **`AulosWorkstationCompanion.qml`** into `~/Documents/MuseScore4/Plugins/`.

### Option B: `.zip` Archives
1. Download **`Aulos-Workstation-4.5-macOS-Universal.vst3.zip`** and/or **`Aulos-Workstation-4.5-macOS-Universal.component.zip`** and extract them.
2. Move `Aulos Workstation.vst3` to `~/Library/Audio/Plug-Ins/VST3/` and `Aulos Workstation.component` to `~/Library/Audio/Plug-Ins/Components/`.

> **Gatekeeper Note:** If macOS blocks an unsigned/ad-hoc bundle on first scan, run:
> ```bash
> xattr -cr ~/Library/Audio/Plug-Ins/VST3/"Aulos Workstation.vst3" ~/Library/Audio/Plug-Ins/Components/"Aulos Workstation.component"
> ```

---

## Windows (x64)

### Option A: Automated `.exe` Installer (Recommended)
1. Download and run **`Aulos-Workstation-4.4-Windows-Setup.exe`**.
2. It automatically installs:
   - `Aulos Workstation.vst3` (including `onnxruntime.dll` and the ONNX intent model) to `C:\Program Files\Common Files\VST3\Aulos Workstation.vst3`
   - `AulosWorkstationCompanion.qml` to `Documents\MuseScore4\Plugins\`

### Option B: Portable `.vst3.zip`
1. Download **`Aulos-Workstation-4.4-Windows-x64.vst3.zip`**.
2. Extract `Aulos Workstation.vst3` into `C:\Program Files\Common Files\VST3\`.

---

## Linux (`x86_64` and `ARM64` / Chromebook Crostini)

### One-Line Install (Chromebook Crostini ARM64)
Open the **Linux Terminal** app (not `crosh`) and paste with `Ctrl + Shift + V`:
```bash
sudo apt update && sudo apt install -y curl libx11-6 libgl1 && mkdir -p ~/.vst3 && curl -L -o ~/Aulos-Workstation-4.4-Linux-ARM64.vst3.tar.gz https://github.com/harshaseshu12-svg/Aulos-Workstation/releases/download/v4.4.0/Aulos-Workstation-4.4-Linux-ARM64.vst3.tar.gz && tar -xzf ~/Aulos-Workstation-4.4-Linux-ARM64.vst3.tar.gz -C ~/.vst3 && ls -la ~/.vst3/"Aulos Workstation.vst3"/Contents/aarch64-linux/
```

### Standard Linux (`x86_64`)
```bash
sudo apt update && sudo apt install -y curl libx11-6 libgl1
mkdir -p ~/.vst3
curl -L -o ~/Aulos-Workstation-4.4-Linux-x86_64.vst3.tar.gz https://github.com/harshaseshu12-svg/Aulos-Workstation/releases/download/v4.4.0/Aulos-Workstation-4.4-Linux-x86_64.vst3.tar.gz
tar -xzf ~/Aulos-Workstation-4.4-Linux-x86_64.vst3.tar.gz -C ~/.vst3
```

> **Note on `tar` warnings:** If Linux `tar` prints `ignoring unknown extended header keyword`, that is harmless—GNU `tar` simply skips macOS metadata tags while extracting all plugin files cleanly.

---

## Enabling in MuseScore Studio 4 & DAWs

1. **VST3 Plugin:** Open **MuseScore Studio 4 → Mixer** (or your DAW's FX rack), rescan VST3 plugins if needed, and insert **Aulos Workstation 4.4** on any track or master bus.
2. **QML Companion (MuseScore only):**
   - Place `AulosWorkstationCompanion.qml` in `~/Documents/MuseScore4/Plugins/` (macOS/Windows) or `~/.local/share/MuseScore/MuseScore4/plugins/` (Linux).
   - Open **Plugins → Plugin Manager**, check **Aulos Workstation Companion**, and click **OK**.
   - Launch it anytime from **Plugins → Aulos Workstation Companion**.
