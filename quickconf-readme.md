# Quickconf 🚀

A lightweight, reliable, and highly modular status bar configuration built with [Quickshell](https://github.com/outfoxxed/quickshell) and QML. Designed as a clean, performant, and reliable replacement for **Waybar** and **wlogout**, styled around the elegant **Catppuccin Mocha** palette.

This configuration is entirely modularized, using a global singleton for centralized theming and isolated QML components for managing independent system data processes.

> **Status**: Actively maintained on **pontos** (Framework 13 AMD — Hyprland on Fedora 41). Used daily as the primary desktop shell interface.

---

## ✨ Features

### Hyprland Integration
| Component | Description |
|-----------|-------------|
| **Animated Workspaces** | Interactive workspace switcher featuring smooth Bezier curve width animations, active/hover states, and per-workspace window counts. |
| **Window Title** | Displays the currently active toplevel window name, gracefully truncating long titles with ellipsis. Click to focus. |

### System Statistics
| Component | Description |
|-----------|-------------|
| **CPU Usage** | Efficiently parses aggregate CPU usage ticks from `/proc/stat` via a background timer; updates at 1 Hz. |
| **RAM Usage** | Monitors memory usage using `free`; includes a **click-to-toggle** feature to seamlessly switch between absolute usage (GB) and percentage view (%). |
| **CPU Temperature** | Directly fetches the CPU `Tctl` die temperature using `lm-sensors`. Features a dynamic color cascade shifting text color across thresholds: cold blue → cool cyan → neutral → warm orange → warning red → critical dark red. |

### Connectivity & System Tray
| Component | Description |
|-----------|-------------|
| **Native SNI System Tray** | Fully functional D-Bus StatusNotifierItem tray that natively renders application context menus via `QsMenuAnchor`. Includes an app blacklist for noisy icons. |
| **Network** | Dynamic Wi-Fi signal strength icons (4 levels + disconnected). Click launches `iwgtk` for network management. |
| **Bluetooth** | Adapter status with dynamic icons. Click launches `blueman-manager`. |

### Media & Power Management
| Component | Description |
|-----------|-------------|
| **Audio Controls (Output)** | Sink volume slider with form-factor-aware icons (headphones, speakers, headset). Click opens `pavucontrol`. |
| **Audio Controls (Input)** | Microphone mute toggle with visual state. Click opens `pavucontrol` on the Input tab. |
| **Battery** | Percentage + autonomy (time remaining) with click-to-toggle. Charging/discharging/charged state icons. Critical/low/warning thresholds with color coding. |
| **Power Profiles** | One-click `powerprofilesctl` switcher: **Power Saver** ⚡ / **Balanced** ⚖️ / **Performance** 🚀. Shows active profile badge. |
| **Brightness** | Tracks backlight levels via `brightnessctl`. Scroll to adjust, click to toggle OSD. |

### Utility & Time
| Component | Description |
|-----------|-------------|
| **Caffeine / Idle Inhibitor** | Native Wayland idle inhibitor using the `idle-inhibit-unstable-v1` protocol. Prevents the compositor from putting the system to sleep. Toggle via click; persistent across reloads. |
| **Interactive Clock** | Dynamic real-time clock toggling between standard 12-hour time (`hh:mm AM/PM`) and full 24-hour date/time string (`YYYY-MM-DD HH:mm:ss`) on click. |
| **Power Menu (Shutdown)** | Replaces `wlogout`. Click opens a centered modal with Lock, Logout, Suspend, Hibernate, Reboot, Shutdown — styled identically to the bar. |

### Architecture Highlights
- **Global Singleton Styling** — Centralized `Global.qml` distributes unified font styles (`CaskaydiaCove NF`), colors, weights, spacing, and component sizing across all layouts.
- **Modular Component Design** — Each widget is a standalone QML file in `src/components/` with a single responsibility, communicating via properties and signals.
- **Nix Flake Powered** — Reproducible development shell with pinned Quickshell, QT declarative engines, `qmlls` LSP, and runtime binaries. No global system pollution.
- **Direnv Integration** — Automatic environment loading via `.envrc` for seamless `nix develop` workflow.

---

## 📁 Project Structure

```
quickconf/
├── src/
│   ├── components/              # Extracted standalone widget logic
│   │   ├── Battery.qml          # Battery stats & autonomy toggles
│   │   ├── Bluetooth.qml        # Bluetooth status & manager launcher
│   │   ├── Brightness.qml       # Screen brightness monitor
│   │   ├── Caffeine.qml         # Wayland idle inhibitor toggle
│   │   ├── Calendar.qml         # Interactive clock and date display
│   │   ├── CpuTemp.qml          # Temperature tracking + threshold styling
│   │   ├── CpuUsage.qml         # Active CPU calculation
│   │   ├── InputSound.qml       # Microphone status & pavucontrol launcher
│   │   ├── Network.qml          # WiFi signal & iwgtk launcher
│   │   ├── OutputSound.qml      # Sink volume & form-factor icons
│   │   ├── PowerProfiles.qml    # powerprofilesctl interactive switcher
│   │   ├── RamUsage.qml         # Interactive Memory usage component
│   │   ├── Shutdown.qml         # Power menu trigger (wlogout replacement)
│   │   ├── Tray.qml             # Native SNI System Tray with context menus
│   │   ├── WindowTitle.qml      # Active Hyprland window title
│   │   └── Workspaces.qml       # Animated Hyprland workspace switcher
│   ├── Global.qml               # Project-wide visual definitions (Singleton)
│   └── shell.qml                # Primary panel architecture and zone positioning
├── flake.lock                   # Pinned Nix dependencies
├── flake.nix                    # Development shell and script app wrapper
├── qmldir                       # QML module declaration
├── readme.md                    # This documentation
└── .envrc                       # Direnv integration for flakes
```

---

## 🛠️ Installation & Deployment

### Quick Test (No Clone Required)
Run directly from GitHub via Nix:
```bash
nix run github:TheWhale01/quickconf
```

### Local Development Environment

1. **Clone the repository**
   ```bash
   git clone https://github.com/TheWhale01/quickconf.git
   cd quickconf
   ```

2. **Enter the development shell**
   ```bash
   nix develop
   # Or allow direnv (recommended): direnv allow
   ```
   This automatically exports `QML2_IMPORT_PATH`, sets up `QMLLS_BUILD_DIRS`, and pins all runtime dependencies via the flake.

3. **Launch the bar**
   ```bash
   nix run .
   # Or directly: quickshell --path ./src
   ```

### Permanent Installation (Hyprland on Fedora/NixOS)

**Option A: Via Home Manager (NixOS / nix-darwin)**
```nix
# In your home-manager configuration
home.packages = [ (pkgs.callPackage (builtins.fetchGit { url = "https://github.com/TheWhale01/quickconf"; }) { }) ];
```

**Option B: User systemd service (any distro with Quickshell)**
```ini
# ~/.config/systemd/user/quickconf.service
[Unit]
Description=Quickconf Quickshell Bar
After=graphical-session.target
Wants=graphical-session.target

[Service]
Type=simple
ExecStart=%h/.local/bin/quickconf
Restart=on-failure
RestartSec=2
Environment=QT_QPA_PLATFORM=wayland

[Install]
WantedBy=default.target
```
Enable with: `systemctl --user enable --now quickconf`

**Option C: Hyprland autostart (simplest)**
```bash
# ~/.config/hypr/autostart.conf
exec-once = quickshell --path /path/to/quickconf/src
```

---

## 🎨 Configuration & Customization

### Global Theme (`src/Global.qml`)
All visual constants live here. Modify these to retheme the entire bar:

```qml
pragma Singleton
import QtQuick

QtObject {
    // Catppuccin Mocha palette
    readonly property color rosewater: "#f5e0dc"
    readonly property color flamingo:  "#f2cdcd"
    readonly property color pink:      "#f5c2e7"
    readonly property color mauve:     "#cba6f7"
    readonly property color red:       "#f38ba8"
    readonly property color maroon:    "#eba0ac"
    readonly property color peach:     "#fab387"
    readonly property color yellow:    "#f9e2af"
    readonly property color green:     "#a6e3a1"
    readonly property color teal:      "#94e2d5"
    readonly property color sky:       "#89dceb"
    readonly property color sapphire:  "#74c7ec"
    readonly property color blue:      "#89b4fa"
    readonly property color lavender:  "#b4befe"
    readonly property color text:      "#cdd6f4"
    readonly property color subtext1:  "#bac2de"
    readonly property color subtext0:  "#a6adc8"
    readonly property color overlay2:  "#9399b2"
    readonly property color overlay1:  "#7f849c"
    readonly property color overlay0:  "#6c7086"
    readonly property color surface2:  "#585b70"
    readonly property color surface1:  "#45475a"
    readonly property color surface0:  "#313244"
    readonly property color base:      "#1e1e2e"
    readonly property color mantle:    "#181825"
    readonly property color crust:     "#11111b"

    // Semantic aliases used by components
    readonly property color backgroundColor: crust
    readonly property color surfaceColor:    base
    readonly property color fontColor:       text
    readonly property color accentColor:     mauve
    readonly property color warningColor:    peach
    readonly property color criticalColor:   red
    readonly property color hoverColor:      surface0

    // Typography
    readonly property font font: Qt.font({
        family: "CaskaydiaCove NF",
        pixelSize: 13,
        weight: Font.Bold
    })
    readonly property font fontMono: Qt.font({
        family: "CaskaydiaCove NF",
        pixelSize: 12,
        weight: Font.Normal
    })

    // Spacing & sizing
    readonly property int barHeight: 36
    readonly property int iconSize:  16
    readonly property int spacing:   8
    readonly property int radius:    10
    readonly property real opacity:  0.92
}
```

### Adding / Removing Components
Edit `src/shell.qml` to compose the bar zones:

```qml
// Left zone: workspaces + window title
RowLayout { Workspaces {} ; WindowTitle {} }

// Center zone: (empty by default — add center widgets here)

// Right zone: system widgets
RowLayout {
    Tray {}
    Network {} ; Bluetooth {}
    OutputSound {} ; InputSound {}
    Battery {} ; PowerProfiles {} ; Brightness {}
    CpuUsage {} ; RamUsage {} ; CpuTemp {}
    Caffeine {} ; Calendar {} ; Shutdown {}
}
```

### Component-Specific Configuration
Each component in `src/components/` exposes configurable properties at the top of the file (poll intervals, thresholds, command overrides). Example from `CpuTemp.qml`:

```qml
property int updateInterval: 3000      // ms
property var tempThresholds: [         // [threshold, color]
    [40, Global.blue], [50, Global.green], [60, Global.yellow],
    [70, Global.peach], [80, Global.red], [90, Global.maroon]
]
property string sensorCommand: "sensors -j"
```

---

## 🔧 Requirements

### Runtime Dependencies
| Package | Purpose | Fedora | NixOS |
|---------|---------|--------|-------|
| `quickshell` | QML shell runtime | `quickshell` | `quickshell` |
| `hyprland` | Compositor (workspace/window APIs) | `hyprland` | `hyprland` |
| `lm_sensors` | CPU temperature (`sensors`) | `lm_sensors` | `lm_sensors` |
| `power-profiles-daemon` | Power profile switching | `power-profiles-daemon` | `power-profiles-daemon` |
| `brightnessctl` | Backlight control | `brightnessctl` | `brightnessctl` |
| `pavucontrol` | Audio control GUI | `pavucontrol` | `pavucontrol` |
| `blueman` | Bluetooth manager | `blueman` | `blueman` |
| `iwgtk` | Wi-Fi GUI (optional) | `iwgtk` | `iwgtk` |
| `CaskaydiaCove NF` | Nerd Font for icons | `cascadia-code-fonts` | `nerdfonts.cascadia-code` |

### Development Dependencies (provided by `nix develop`)
- `qmlls` — QML Language Server (LSP)
- `qt6-qmltooling` — QML debugging tools
- `clang-format` — QML/JS formatting (via `.clang-format`)

---

## 🐛 Troubleshooting

| Symptom | Likely Cause | Fix |
|---------|--------------|-----|
| Bar doesn't appear | Quickshell not on PATH / Wayland env missing | Ensure `QT_QPA_PLATFORM=wayland` and `quickshell` in PATH |
| Workspaces empty | Not on Hyprland / `HYPRLAND_INSTANCE_SIGNATURE` unset | Verify `echo $HYPRLAND_INSTANCE_SIGNATURE` |
| Tray icons missing | SNI not registered / `StatusNotifierWatcher` absent | Install `libappindicator-gtk3`; restart bar |
| Temperature shows N/A | `lm_sensors` not configured | Run `sensors-detect`; ensure `coretemp` module loaded |
| Power profiles fail | `power-profiles-daemon` not running | `systemctl --user start power-profiles-daemon` |
| Font icons as squares | Nerd Font not installed / wrong family | Install `CaskaydiaCove NF`; verify `fc-list \| grep Caskaydia` |
| Click actions don't work | Commands not in PATH inside Quickshell env | Use absolute paths in component `command` properties |

### Debug Mode
Launch with verbose logging:
```bash
QSG_INFO=1 QT_LOGGING_RULES="*.debug=true" quickshell --path ./src 2>&1 | less
```

Or attach the QML debugger:
```bash
quickshell --path ./src --qml-debug=127.0.0.1:3768
```

---

## 🗺️ Roadmap / TODO

- [ ] **Notification Daemon** — Implement `Quickshell.Services.Notifications` client inside quickconf (see [blog idea](https://blog.thewhale.fr/ideas/quickshell-notification-client)). Register as `org.freedesktop.Notifications` owner; bottom-right popup stack with inline replies, actions, DND toggle.
- [ ] **Weather Widget** — Open-Meteo integration with Catppuccin-styled forecast cards.
- [ ] **Media Player (MPRIS)** — Now Playing widget with play/pause/next/prev, album art, player selector.
- [ ] **Screen Recorder Indicator** — Visual recording state via `wf-recorder` / `obs` D-Bus.
- [ ] **Keyboard Layout Switcher** — `ibus` / `fcitx5` layout indicator with click-to-cycle.
- [ ] **VPN Status** — `nmcli` / `systemd-resolved` VPN connection indicator with quick-toggle.
- [ ] **Package Update Notifier** — `dnf` / `flatpak` / `nix` update count with click-to-upgrade.

---

## 📚 Related Resources

| Resource | Link |
|----------|------|
| **Quickshell Documentation** | <https://quickshell.outfoxxed.me/> |
| **Quickshell GitHub (mirror)** | <https://github.com/quickshell-mirror/quickshell> |
| **Quickshell Primary Forge** | <https://git.outfoxxed.me/quickshell/quickshell> |
| **Hyprland Wiki** | <https://wiki.hypr.land/> |
| **Catppuccin Palette** | <https://github.com/catppuccin/catppuccin> |
| **Desktop Notifications Spec** | <https://specifications.freedesktop.org/notification-spec/latest/> |
| **mako (reference daemon)** | <https://github.com/emersion/mako> |

---

## 📄 License

MIT License — see [LICENSE](LICENSE) for details.

---

## 🤝 Contributing

Issues and PRs welcome. For major changes, please open an issue first to discuss.

1. Fork the repo
2. Create a feature branch (`git checkout -b feat/amazing-feature`)
3. Commit your changes (`git commit -m 'feat: add amazing feature'`)
4. Push to the branch (`git push origin feat/amazing-feature`)
5. Open a Pull Request

---

**Built with ❤️ for the Hyprland + Quickshell ecosystem**  
*Deployed daily on pontos (Framework 13 AMD • Hyprland • Fedora 41)*