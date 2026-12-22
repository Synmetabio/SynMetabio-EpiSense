# SynMetabio-EpiSense User Manual V1.0.0

[Back to downloads](./README.md) · [Download the complete PDF](https://github.com/Synmetabio/SynMetabio-EpiSense/releases/download/v1.0.0/User_Manual_SynMetabio_EpiSense_v1.0_EN.pdf)

> This searchable preview is designed for copying commands and text. Download the PDF for the original layout, screenshots, or printing.

**Hardware:** 8×8 flexible capacitive tactile array (single board)  
**Communication:** `921600 baud`, `8N1`, v3 frame protocol  
**UI languages:** Chinese / English  
**Release packages:** Windows x64 / Linux x64 / macOS x64

## Contents

1. [Overview](#1-overview)
2. [Installation and start-up](#2-installation-and-start-up)
3. [Quick start](#3-quick-start)
4. [Main window](#4-main-window)
5. [Settings](#5-settings)
6. [Diagnostics](#6-diagnostics)
7. [Recording](#7-recording)
8. [Playback](#8-playback)
9. [Action templates](#9-action-templates)
10. [Language and display](#10-language-and-display)
11. [Troubleshooting](#11-troubleshooting)
12. [Specifications](#12-specifications)
13. [Version and support](#13-version-and-support)

## 1. Overview

SynMetabio-EpiSense is real-time monitoring software for an 8×8 flexible capacitive tactile array. It receives array frames over a serial port and displays:

- Capacitance change `ΔC` of every sensing cell;
- Contact position, strength, area and peak;
- 2D heatmap and 3D surface / point cloud;
- Real-time action recognition results;
- Recording and playback.

This product edition is fixed to 8×8, `921600 baud`, normal measurement mode. Module switching, simulated data, firmware self-test, temperature display and dual-board stitching are not part of this edition.

The sensor sampling rate is about 400+ fps (measured around 416–418 fps here); the UI refresh rate is fixed at 30 Hz, about one update every 33 ms. Acquisition and decisions run at the sensor rate, while the screen updates at 30 Hz.

The normal workflow has only three steps:

1. Connect the serial port.
2. Calibrate the baseline with no load.
3. Touch the array and observe, or start recording.

## 2. Installation and start-up

### 2.1 Windows

The release is portable:

```text
SynMetabio-EpiSense-1.0.0-windows-x64.zip
```

Unzip the entire archive and double-click:

```text
SynMetabio-EpiSense-1.0.0.exe
```

Do not copy only the `exe`; `platforms/`, `translations/`, `libraries/` and the Qt DLLs must remain next to the `exe`.

### 2.2 Linux

```bash
tar -xzf SynMetabio-EpiSense-1.0.0-linux-x64.tar.gz
cd SynMetabio-EpiSense-1.0.0-linux-x64
./run.sh
```

`run.sh` sets the bundled Qt library and plugin paths. No system Qt installation is required.

To connect a serial device on start-up:

```bash
./run.sh --serial=/dev/ttyUSB0
```

The user must have read/write permission for the serial device. If needed, add the user to the `dialout` group or install a `udev` rule.

### 2.3 macOS

The macOS release is a ZIP:

```text
SynMetabio-EpiSense-1.0.0-macos-x64.zip
```

Unzip it and double-click:

```text
SynMetabio-EpiSense-1.0.0.app
```

If macOS says the developer cannot be verified:

1. Double-click the app once and let macOS block it.
2. Open **System Settings → Privacy & Security**.
3. In **Security**, click **Open Anyway**.
4. Enter your login password or use Touch ID.

If the app is still blocked by its quarantine attribute:

```bash
xattr -dr com.apple.quarantine "/Applications/SynMetabio-EpiSense-1.0.0.app"
open "/Applications/SynMetabio-EpiSense-1.0.0.app"
```

### 2.4 Sample data

- Windows package: `录取的数据/示例数据.csv`
- macOS ZIP: `sample-data/` and `install-sample-data.command`
- The Linux package includes `sample-data/`. The first `./run.sh` automatically installs it to `~/.local/share/SynMetabio/SynMetabio-EpiSense/录取的数据/` and does not overwrite existing files.

Install the sample data on macOS:

```bash
bash "/unzipped-folder/install-sample-data.command"
```

Destination:

```text
~/Library/Application Support/SynMetabio/SynMetabio-EpiSense/录取的数据/
```

The sample is a 300-frame, roughly 10-second, 30-fps demo recording, not real measurement data. The actual sensor sampling rate is about 400+ fps.

## 3. Quick start

### Step 1: Connect the hardware

1. Connect the 8×8 array board over USB.
2. Click **Connect** in the top-right corner.
3. Choose the serial port: `COM12` on Windows, or `/dev/ttyUSB0` and `/dev/cu.usbserial-*` on Linux/macOS.
4. When connected, the top bar shows **Serial COMxx** and the button changes to **Disconnect**.

The product edition is fixed at `921600 baud`; no baud-rate setting is required.

### Step 2: Calibrate the baseline

Keep your hand away from the sensor and click **Calibrate baseline** at the bottom right.

After calibration:

- The button shows **✓ Calibrated**;
- Sensor status shows **Idle**;
- Total energy is close to `0.0 pF`;
- The heatmap returns to neutral colors.

Recalibrate when starting a new measurement, moving the board, after a significant temperature/humidity change, or when the unloaded values drift.

### Step 3: Start measuring

Touch the array and observe:

- The 2D heatmap;
- The **Sensor status** card: position, force, energy, area and peak;
- The **Action recognition** card.

To save data, click **● Start recording**.

## 4. Main window

### 4.1 Top status bar

| Element | Description |
|---|---|
| Run status | Draw time and sensor/processing frame rate, e.g. `Running \| 2.5 ms · 418 fps`; sensor about 400+ fps, UI refreshes at 30 Hz |
| Dropped | Dropped-frame counter; should stay at `0` |
| Serial pill | Current port; a green dot means connected |
| Disconnect | Close the serial port |
| Language menu | Globe icon + current language (Chinese / English) |
| Device note | Add a device note |

### 4.2 2D heatmap

The main area starts as a 2D heatmap:

- **Raw:** each cell shows absolute capacitance in pF;
- **ΔC:** change relative to the baseline; close to `0` with no contact;
- Click a cell to see its value bubble;
- Row/column labels are `C1...C8` and `R1...R8`;
- The bottom scale maps blue to negative change and green/yellow/red to positive change.

### 4.3 3D view

Right-click the heatmap → **3D view**, then choose:

- **Surface:** height represents ΔC magnitude;
- **Point cloud:** 3D point rendering.

3D controls:

- Hold the left mouse button and drag to rotate;
- Use the mouse wheel to zoom;
- Use the right-click menu to return to 2D view or change the background color.

### 4.4 Sensor status

The **Sensor status** card shows:

| Field | Meaning |
|---|---|
| Idle / Local / Large area | Current contact extent |
| Force | Contact-strength band |
| Total energy · pF | Sum of ΔC over the array |
| Area · cells | Number of cells above the trigger threshold |
| Centroid R·C (cells) | Centre of the contact region |
| Peak · R4C3 | Largest single-cell change and its position |

### 4.5 Action recognition

The **Action recognition** card shows:

- Current action class (normally **No change**);
- Recognition result and confidence;
- **Template wizard**, **Import library**, **Export library**.

The release includes one action class: **Stretch (22 templates)**.

Legacy "diagonal stretch" templates are merged into **Stretch** and are not shown as a separate class.

### 4.6 Bottom tabs

| Tab | Contents |
|---|---|
| Settings | Six measurement parameters, calibration, save, data folder, recording |
| Diagnostics | Draw time, sensor frame rate, received frames, drops, checksum, sync, raw serial bytes |
| Playback | Import CSV, play/pause, speed, loop |
| Log | Runtime events and alerts |

## 5. Settings

The **Settings** tab contains six parameters in a 2×3 grid:

| Parameter | Default | Purpose | When to change |
|---|---|---|---|
| Sensitivity (ΔC) | `0.30 pF` | Display range for colour and 3D height | Colours saturate or look too pale |
| Full scale | Auto | Upper limit for colour scale and 3D height; **Auto** follows sensitivity | When a fixed display range is needed |
| Trigger | `0.25 pF` | Minimum single-cell ΔC counted as contact | Lower for light touches; raise if idle values jump |
| Adaptive base | On | Tracks baseline drift while idle; freezes during contact | Normally keep on |
| Common-mode subtraction | Off | Removes low-level common-mode interference by sampling column groups; keep unloaded briefly after enabling | Enable when entire rows/columns move together |
| Adaptive filter | Off | Smooths values and reduces jitter; response becomes slightly slower | On for noisy data; off for fast actions |

Sensitivity controls the display range; Trigger controls whether a cell is treated as contact. They are independent.

Click **Save settings** to store the current values. Full scale, Adaptive base and Common-mode subtraction take effect immediately and are saved automatically; Sensitivity, Trigger and Adaptive filter need **Save settings** to persist.

Bottom buttons:

- **Calibrate baseline:** set the current unloaded state as zero;
- **Save settings:** save the current parameters;
- **Data folder:** open the recording-data folder;
- **● Start recording / Stop recording:** record a CSV;
- **Note:** add a note for the next recording; the note is included in the file name.

## 6. Diagnostics

Use **Diagnostics** to verify the link and protocol:

| Field | Normal value |
|---|---|
| Draw time | About 2-6 ms (machine-dependent) |
| Sensor frame rate | About 400+ fps (measured around 416–418 fps here) |
| UI refresh rate | Fixed at 30 Hz (about one update every 33 ms) |
| Received frames | Continuously increasing, about 400+ frames/s |
| Dropped frames | `0` |
| Checksum failures | `0` |
| Sync status | `AA55` synced |
| Baud rate | `921600` |
| Protocol frame length | `137 B` (64 lines) |

The raw serial-byte panel shows recently received bytes; the `AA55` frame header is highlighted in red. If sync, checksum or frame length is wrong, check:

1. The selected serial port;
2. The USB cable/adapter;
3. That the board firmware uses the v3 protocol;
4. That no other serial tool is holding the port.

## 7. Recording

### 7.1 Start / stop

1. Click **Note** first if you need a description.
2. Click **● Start recording**; the button changes to a timer.
3. Click it again to stop.

### 7.2 Data location

| Platform | Data folder |
|---|---|
| Windows | `录取的数据/` next to `SynMetabio-EpiSense-1.0.0.exe` |
| Linux | `~/.local/share/SynMetabio/SynMetabio-EpiSense/录取的数据/` |
| macOS | `~/Library/Application Support/SynMetabio/SynMetabio-EpiSense/录取的数据/` |

Each recording produces:

```text
<timestamp>.csv
<timestamp>.meta.json
```

The CSV is UTF-8 with BOM and 134 columns:

- Firmware timestamp, time, packet sequence, action recognition, trigger threshold;
- Active-cell count;
- `R1C1...R8C8` measured values;
- `base_R1C1...base_R8C8` baseline values.

The meta file records the processing configuration, version and sampling information.

Stop recording before closing the application to avoid losing the final segment.

## 8. Playback

1. Open the **Playback** tab.
2. Click **Import playback data...** and select a `.csv` file.
3. Use play/pause, previous/next frame and the progress slider.
4. Adjust playback speed if needed.
5. Enable **Loop** for repeated playback.

The 2D/3D views and diagnostics remain available during playback. The **Baseline frame** control selects the reference frame used in playback.

Sample data:

- **Windows:** open `录取的数据/示例数据.csv`;
- **macOS:** run `install-sample-data.command`, then import from the data folder;
- **Linux:** the package includes `sample-data/`. The first `./run.sh` installs it to the default data folder, and it can then be imported on the Playback tab.

## 9. Action templates

### 9.1 Current action class

The release contains one action class: **Stretch (22 templates)**.

"Diagonal stretch" is a legacy name and is merged into **Stretch**; it no longer exists as a separate class.

### 9.2 Capture a template

1. Click **Template wizard** in the **Action recognition** card.
2. Select the class **Stretch**.
3. Follow the wizard: keep the sensor unloaded or perform the requested stretch.
4. Enter a template name and capture.
5. Close the wizard when finished.

### 9.3 Import / export

- **Import library:** import a JSON template library; choose whether to replace or merge with the current one.
- **Export library:** save the current library as JSON for backup or use on another computer.

Legacy libraries are migrated on load: missing kinds are filled in, directional stretch aliases are merged into **Stretch**, and the migration result is written to the log. Current-format libraries round-trip unchanged.

## 10. Language and display

### 10.1 Language

Use the globe icon + current language in the top right:

- 中文
- English

Select a language and restart the application when prompted.

### 10.2 Theme and background

Right-click the heatmap:

- **Dark mode:** toggle dark/light theme;
- **2D view / 3D view**;
- **Background color:** follow theme, black, white, light grey or custom.

These options affect display only; they do not change acquisition, decisions or recordings.

## 11. Troubleshooting

| Symptom | Cause / action |
|---|---|
| Serial port not listed | Check cable, driver and port usage; on Linux check `/dev/ttyUSB*` permissions |
| Connected but values stay 0/unchanged | Verify the board/firmware, replug USB, check the selected port |
| Idle values jump | Raise **Trigger**; enable **Adaptive filter**; check grounding/interference |
| Light touch produces no response | Lower **Trigger**; verify the baseline is calibrated |
| Colours always saturate/too pale | Adjust **Sensitivity** or **Full scale** |
| Action recognition does not trigger | Calibrate first; increase motion amplitude; recapture the template |
| Common-mode subtraction has no visible effect | Keep the sensor unloaded for a few seconds after enabling; normally keep it off |
| macOS refuses to open the app | **System Settings → Privacy & Security → Open Anyway**; or clear the quarantine attribute |
| Missing DLL/plugin | Unzip the full package; do not copy only the EXE |
| Cannot find recordings | Click **Data folder**; Windows uses the EXE folder; macOS/Linux use the user data directory |
| Log shows warnings | Check sync/checksum/frame length in **Diagnostics**, then read the log message |

## 12. Specifications

| Item | Specification |
|---|---|
| Array | 8×8 single board |
| Communication | Serial `921600 baud`, `8N1` |
| Protocol | v3, `137 B / 64 lines`, `AA55` sync header |
| Sensor sampling rate | About 400+ fps (measured around 416–418 fps here) |
| UI refresh rate | Fixed at 30 Hz |
| Recording format | CSV + `meta.json`, 134 columns |
| Action class | Stretch (22 templates) |
| Display | 2D heatmap / 3D surface / 3D point cloud |
| Language | Chinese / English |
| Version | v1.0.0 |

## 13. Version and support

**Product:** SynMetabio-EpiSense  
**Subtitle:** EpiSense·V1.0.0  
**Build date:** 2026-12-21

`release-manifest.json` in the package records the build channel, platform, dependencies and source hash.

The package includes `SHA256SUMS`, listing the SHA-256 of the three platform packages and both manuals. On Windows, compare with `certutil -hashfile <file> SHA256`; on macOS/Linux, run `shasum -a 256 -c SHA256SUMS` in the package folder.

When reporting an issue, include:

1. Operating system and version;
2. Software version (bottom of Settings / log);
3. Serial port and baud rate;
4. Diagnostics screenshot;
5. Log contents;
6. The relevant CSV + meta file from `录取的数据` if reproducible.

---

[Back to downloads](./README.md) · [Download the complete PDF](https://github.com/Synmetabio/SynMetabio-EpiSense/releases/download/v1.0.0/User_Manual_SynMetabio_EpiSense_v1.0_EN.pdf)
