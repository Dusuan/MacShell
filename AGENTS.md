# AGENTS.md — Porting & Integration Guide: MacShell on driftwm

This document provides complete architectural analysis, compatibility findings, and an actionable execution plan for any AI agent or software engineer adapting **MacShell** to run natively on the **driftwm** Wayland compositor.

---

## 1. Executive Summary & Context

* **Repository**: [Dusuan/MacShell](https://github.com/Dusuan/MacShell) (Forked from `0-ss/MacShell`)
* **Target Host OS**: Arch Linux (`x86_64`, Kernel 7.2.x, `SMP PREEMPT_DYNAMIC`)
* **Compositor**: **`driftwm`** (An experimental, Rust/Smithay-based infinite 2D canvas Wayland compositor)
* **Shell Runtime**: **Quickshell 0.3.1+** (Qt 6 / QML declarative toolkit for Wayland layer-shell)
* **Hardware Context**: AMD Ryzen 9 7900X, NVIDIA RTX 5060 Ti (Proprietary 615.x driver, CUDA 13.4), Dual Displays:
  * Primary: `DP-6` (2560x1440 @ 180Hz)
  * Secondary: `HDMI-A-2` (1920x1080)
* **Goal**: Implement MacShell's macOS visual aesthetic (MacBar menu bar, MacDock, Control Center, Spotlight search, liquid glass shaders, desktop widgets) on top of `driftwm` **without modifying or breaking the existing system configurations or user environment**.

---

## 2. Architectural Comparison: Hyprland vs. driftwm

MacShell was originally written exclusively for **Hyprland 0.55+ (Lua config era)**. The table below outlines how fundamental concepts differ between Hyprland and `driftwm`:

| System Subsystem | Hyprland (Original MacShell Target) | driftwm (Current Host Environment) | Impact on MacShell |
| :--- | :--- | :--- | :--- |
| **Window Layout Model** | Tiling / Floating across discrete numbered workspaces (1–10) | **Infinite 2D Euclidean Canvas** with absolute coordinates `[x, y]` and camera viewport | Workspace switchers in `MacBar` have no equivalent; windows do not belong to static desktop indices. |
| **Active Window Tracking** | `hyprctl -j activewindow` and `Quickshell.Hyprland` | `driftwm msg subscribe --json` or `driftwm msg state --json` | Active window titles and menu items will be blank until bridged to `driftwm msg`. |
| **Window Actions & Dispatch** | `Hyprland.dispatch("hl.dsp.window.close({ ... })")` | `driftwm msg close [--id <id>]`, `driftwm msg focus [--id <id>]` | Dock clicks and menu bar actions fail silently when attempting Hyprland Lua dispatches. |
| **Window Geometry for Glass** | `geoProc` running `hyprctl -j monitors; hyprctl -j clients` | `driftwm msg state --json` | `sharedHub.monData` and `glassClients` stay empty; glass shader lacks coordinate mapping. |
| **Window Decorations** | `WindowDecor.qml` overlays custom titlebars via `hl.dsp.window.set_prop` | Managed natively by `driftwm` (`corner_radius = 10`, `border_width = 0` in `config.toml`) | `WindowDecor.qml` conflicts with canvas coordinates and should be disabled. |
| **Layer Shell Support** | `wlr-layer-shell` + Hyprland blur layer rules | `zwlr_layer_surface_v1` + native compositor blur shaders | Shell surfaces (top bar, dock, widgets) anchor to physical screens correctly! |

---

## 3. Deep-Dive: Specific Compatibility & Clash Points

### 3.1. What Works Out of the Box
1. **Quickshell Runtime (`quickshell`)**: Quickshell 0.3.1 is already installed and runs natively on this system.
2. **Layer-Shell Surface Positioning**: `wlr-layer-shell` (`zwlr_layer_surface_v1`) is implemented in `driftwm`. The top bar (`MacBar`) and bottom dock (`MacDock`) anchor to screen edges and remain pinned while the canvas camera pans and zooms underneath them.
3. **Core QML Services**:
   * `Quickshell.Services.Pipewire` (Volume and audio sink control)
   * `Quickshell.Services.UPower` (Battery status)
   * `Quickshell.Services.SystemTray` (StatusNotifierItem system tray items)
   * `Quickshell.Services.Notifications` (Desktop notification daemon)
   * `Quickshell.Services.Mpris` (Media player playback controls)
4. **Qt Quick Shaders (`.frag.qsb` / `.vert.qsb`)**: Pre-compiled SPIR-V shaders load directly in Qt Quick RHI.

### 3.2. Critical Failure Points (The Clashes)

#### Clash 1: `import Quickshell.Hyprland`
* **Files affected**:
  * `MacShell/shell.qml` (line 22)
  * `MacShell/MacBar.qml` (line 71)
  * `MacShell/MacDock.qml` (line 26)
  * `MacShell/ClockApp.qml` (line 14)
  * `MacShell/AboutApp.qml` (line 15)
  * `MacShell/WindowDecor.qml` (line 25)
  * `MacShell/WindowBar.qml` (line 13)
* **Behavior on `driftwm`**:
  When Quickshell starts without Hyprland, `$HYPRLAND_INSTANCE_SIGNATURE` is unset.
  ```
  WARN: $HYPRLAND_INSTANCE_SIGNATURE is unset. Cannot connect to hyprland.
  DEBUG: Hyprland.monitors.values.length = 0
  DEBUG: Hyprland.toplevels.values.length = 0
  ```
  The shell loads, but all Hyprland data structures remain permanently empty.

#### Clash 2: Hardcoded `hyprctl` Processes
* **`MacShell/shell.qml` (line 151)**:
  ```qml
  Process {
      id: geoProc
      command: ["sh", "-c", "printf '{\"m\":'; hyprctl -j monitors; printf ',\"c\":'; hyprctl -j clients; printf '}']
  }
  ```
  `hyprctl` does not exist or fails to connect to any socket. `sharedHub.glassClients` is never populated.
* **`MacShell/MacBar.qml` (line 2222)**:
  ```qml
  Process {
      id: awProc
      command: ["hyprctl", "-j", "activewindow"]
  }
  ```
  This causes the top menu bar to show no active application title or application menus.

#### Clash 3: Lua Dispatch Calls
* In `MacDock.qml` and `MacBar.qml`, window operations call:
  `Hyprland.dispatch('hl.dsp.focus({ ' + sel + ' })')`
  `Hyprland.dispatch('hl.dsp.window.close({ ' + sel + ' })')`
  `Hyprland.dispatch('hl.dsp.window.move({ ... })')`
  In `driftwm`, these must be replaced with `driftwm msg focus`, `driftwm msg close`, `driftwm msg move`, etc.

#### Clash 4: `install.sh` Overwrites Hyprland Configs
* `install.sh` specifically checks for Hyprland 0.55+ and edits `~/.config/hypr/hyprland.lua`.
* **DO NOT RUN `install.sh` AS-IS**. It will fail to configure `driftwm` and may corrupt Hyprland files.

---

## 4. Existing Working Reference: `jes` on this Machine

The host system currently runs **JES** (`~/.config/quickshell/jes`), which already implements clean, robust IPC bridges to `driftwm`.

The next agent should inspect and mirror these patterns:

1. **Active Window Streaming**:
   Path: `~/.config/quickshell/jes/scripts/active_window-driftwm.sh`
   ```bash
   stdbuf -oL driftwm msg subscribe --json | while IFS= read -r line; do
       name=$(echo "$line" | jq -r '.State.windows[] | select(.is_focused==true) | .app_id // .title // ""')
       echo "$name"
   done
   ```
2. **Camera & Canvas Telemetry**:
   Path: `~/.config/quickshell/jes/scripts/camera-driftwm.sh`
   ```bash
   stdbuf -oL driftwm msg subscribe --json | while IFS= read -r line; do
       echo "$line" | jq -r '.State | "\(.camera[0]) \(.camera[1]) \(.zoom)"'
   done
   ```
3. **Full Window Inventory**:
   Path: `~/.config/quickshell/jes/scripts/minimap-driftwm.sh`
   ```bash
   stdbuf -oL driftwm msg subscribe --json | while IFS= read -r line; do
       echo "$line" | jq -c '.State.windows'
   done
   ```

---

## 5. Step-by-Step Implementation Roadmap for the Next Agent

### Step 1: Create a Compositor Adapter Layer (`DriftwmBridge.qml`)
Create a dedicated component in `MacShell/MacShell/DriftwmBridge.qml` that exposes a mock interface matching what `MacShell` expects:
```qml
import QtQuick
import Quickshell
import Quickshell.Io

Item {
    id: bridge

    property var windows: []
    property var activeWindow: null
    property var camera: ({ x: 0, y: 0, zoom: 1 })
    property string activeLayout: "us"

    Process {
        id: streamProc
        command: ["sh", "-c", "driftwm msg subscribe --json"]
        running: true
        stdout: SplitParser {
            onRead: data => {
                try {
                    var parsed = JSON.parse(data);
                    if (parsed.State) {
                        bridge.windows = parsed.State.windows || [];
                        bridge.camera = {
                            x: parsed.State.camera[0],
                            y: parsed.State.camera[1],
                            zoom: parsed.State.zoom
                        };
                        for (var i = 0; i < bridge.windows.length; i++) {
                            if (bridge.windows[i].is_focused) {
                                bridge.activeWindow = bridge.windows[i];
                                break;
                            }
                        }
                    }
                } catch(e) {}
            }
        }
    }

    function focusWindow(id) {
        Quickshell.execDetached(["driftwm", "msg", "focus", "--id", String(id)]);
    }

    function closeWindow(id) {
        Quickshell.execDetached(["driftwm", "msg", "close", "--id", String(id)]);
    }

    function zoom(level) {
        Quickshell.execDetached(["driftwm", "msg", "zoom", String(level)]);
    }
}
```

### Step 2: Decouple `Quickshell.Hyprland`
1. In `shell.qml`, instantiate `DriftwmBridge { id: driftBridge }` inside `ShellRoot`.
2. Wrap or comment out `import Quickshell.Hyprland` references.
3. Replace `geoProc` command with a parser that reads from `driftBridge.windows` and formats it into `sharedHub.glassClients`.

### Step 3: Adapt `MacBar.qml` (Top Menu Bar)
1. Bind the Apple Menu's active app title to `driftBridge.activeWindow ? driftBridge.activeWindow.app_id : "Finder"`.
2. Replace `awProc` (`hyprctl activewindow`) with the reactive property from `DriftwmBridge`.
3. In the workspace indicator section:
   * Replace Hyprland numbered workspaces with **Bookmarks** (`driftwm msg bookmark`) or a mini canvas radar / coordinate indicator (`[X: -5863, Y: 2444]`).

### Step 4: Adapt `MacDock.qml` (Bottom Dock)
1. Running Application Indicators: Iterate through `driftBridge.windows` instead of `Hyprland.toplevels.values`.
2. App Click Handling:
   * If app is already open on canvas: `driftBridge.focusWindow(win.id)`. This causes `driftwm` to smoothly pan the camera to that window.
   * If app is not open: launch `.desktop` entry via `Quickshell.execDetached([exec])`.
3. Mission Control Icon: Configure a click action to toggle zoom (`zoom(0.4)` vs `zoom(1.0)`).

### Step 5: Disable / Adapt Window Decoration Overlays
* In `shell.qml`, comment out `WindowDecor {}`.
* Let `driftwm`'s native window rules handle corner radii and blur via `~/.config/driftwm/config.toml`:
  ```toml
  [decorations]
  corner_radius = 10
  ```

### Step 6: Isolated Testing Without Modifying Current Shell
Do not overwrite `~/.config/quickshell/jes`.
Test MacShell in isolation by running:
```bash
quickshell -c /home/dusuan/git_projects/MacShell/MacShell
```
or create a test launcher script:
```bash
./test-macshell.sh
```

---

## 6. Verification Checklist for the Next Agent

- [ ] `quickshell -c /home/dusuan/git_projects/MacShell/MacShell` starts without fatal QML import errors.
- [ ] Top `MacBar` renders on physical outputs (`DP-6` and `HDMI-A-2`) and stays anchored during canvas panning.
- [ ] Active window title updates dynamically as focus moves across windows.
- [ ] Bottom `MacDock` displays pinned apps and active dots for running processes.
- [ ] Clicking a running app in `MacDock` pans the `driftwm` camera and focuses the window.
- [ ] Control Center toggles (Audio, Bluetooth, Network) interact with PipeWire and NetworkManager.
- [ ] Spotlight search opens and launches applications cleanly.
- [ ] Existing `jes` setup in `~/.config/quickshell/jes` remains 100% intact and unaffected.
