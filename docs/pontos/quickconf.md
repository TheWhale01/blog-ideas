---
title: Quickconf (pontos)
created: 2026-11-26
updated: 2026-11-26
type: entity
tags: [documentation, homelab, networking, infrastructure, nixos]
sources: [raw/articles/quickconf-github.md]
confidence: high
---

# Quickconf — pontos Desktop Shell

**Quickconf** is the modular [Quickshell](https://quickshell.outfoxxed.me/) + QML status bar configuration deployed on **pontos** (Framework 13 AMD Ryzen AI 9 HX 370, Hyprland on Fedora 41). It serves as a complete replacement for **Waybar** (status bar) and **wlogout** (power menu), styled consistently around the **Catppuccin Mocha** color palette.

> **Repository:** <https://github.com/TheWhale01/quickconf>  
> **Upstream:** <https://quickshell.outfoxxed.me/> (canonical), <https://github.com/quickshell-mirror/quickshell> (mirror)  
> **Machine:** pontos (daily-driver laptop)  
> **Compositor:** Hyprland (Wayland)  
> **Status:** Active, daily-driven

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                        Quickshell Runtime                       │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │                    shell.qml (Panel)                       │  │
│  │  ┌─────────┐ ┌──────────────┐ ┌────────────────────────┐  │  │
│  │  │ LEFT    │ │ CENTER       │ │ RIGHT                  │  │  │
│  │  │ Work-   │ │ (reserved)   │ │ Tray, Net, BT, Audio,  │  │  │
│  │  │ spaces  │ │              │ │ Battery, Power, Bright │  │  │
│  │  │ Window  │ │              │ │ CPU, RAM, Temp, Caff,  │  │  │
│  │  │ Title   │ │              │ │ Clock, Shutdown        │  │  │
│  │  └─────────┘ └──────────────┘ └────────────────────────┘  │  │
│  └───────────────────────────────────────────────────────────┘  │
│                              │                                  │
│         ┌────────────────────┼────────────────────┐             │
│         ▼                    ▼                    ▼             │
│  ┌─────────────┐    ┌───────────────┐    ┌─────────────┐       │
│  │ Global.qml  │    │ Hyprland IPC  │    │ System APIs │       │
│  │ (Singleton) │    │ (workspaces,  │    │ (/proc,     │       │
│  │ Theme,      │    │  windows,     │    │  sensors,   │       │
│  │ fonts,      │    │  layers)      │    │  D-Bus,     │       │
│  │ spacing)    │    │               │    │  UPower,    │       │
│  └─────────────┘    └───────────────┘    │  brightness)│       │
│                                           └─────────────┘       │
└─────────────────────────────────────────────────────────────────┘
```

### Core Design Principles

1. **Modularity** — Each widget is a standalone QML component in `src/components/` with a single responsibility.
2. **Centralized Theming** — `Global.qml` (singleton) owns all colors, fonts, spacing, and sizing. Components import it via `import "." as Global`.
3. **Declarative Data** — Components poll system state via timers (`Timer { interval: X; repeat: true; onTriggered: update() }`) and expose properties for the UI to bind.
4. **Hyprland-Native** — Workspace and window data consumed via Quickshell's Hyprland integration (`Hyprland.workspaces`, `Hyprland.activeWindow`).
5. **Nix-Reproducible** — Flake provides pinned Quickshell, QT tooling, `qmlls`, and all runtime deps. No global pollution.

---

## Component Reference

### Left Zone

#### Workspaces (`src/components/Workspaces.qml`)
- **Source:** `Hyprland.workspaces` model
- **Features:** 
  - Bezier-curve width animation on active/hover (`Behavior on width { NumberAnimation { duration: 200; easing.type: Easing.OutCubic } }`)
  - Per-workspace window count badge
  - Click to switch, scroll to cycle
  - Special styling for urgent workspaces
- **Config:** `animationDuration` (default 200ms), `showWindowCount` (bool)

#### Window Title (`src/components/WindowTitle.qml`)
- **Source:** `Hyprland.activeWindow.title`
- **Features:** Ellipsis truncation at 60 chars, click to focus, tooltip shows full title
- **Config:** `maxLength` (default 60)

### Right Zone (left-to-right order)

#### Tray (`src/components/Tray.qml`)
- **Backend:** `StatusNotifierItem` + `StatusNotifierWatcher` via Quickshell's `SNI` module
- **Features:** Native context menus via `QsMenuAnchor`, app blacklist (`["kdeconnect", "nm-applet"]`), icon scaling
- **Config:** `blacklist` (string array), `iconSize` (default 16)

#### Network (`src/components/Network.qml`)
- **Backend:** `NetworkManager` D-Bus (`org.freedesktop.NetworkManager`)
- **Features:** 4-level signal strength icons (▁▂▃▄), disconnected state, click → `iwgtk`, tooltip with SSID + signal %
- **Config:** `updateInterval` (default 5000ms)

#### Bluetooth (`src/components/Bluetooth.qml`)
- **Backend:** `bluez` D-Bus (`org.bluez`)
- **Features:** Adapter on/off, connected device count, click → `blueman-manager`
- **Config:** `updateInterval` (default 10000ms)

#### OutputSound / InputSound (`src/components/OutputSound.qml`, `InputSound.qml`)
- **Backend:** `PipeWire` / `WirePlumber` via `pactl` / `wpctl`
- **Features:** 
  - Volume slider (0–150%), form-factor icons (🎧 headphones, 🔊 speakers, 🎙️ headset)
  - Mute toggle, click → `pavucontrol` (Output) or `pavucontrol -t 4` (Input)
  - Per-device switching via scroll
- **Config:** `maxVolume` (default 1.5), `step` (default 0.05)

#### Battery (`src/components/Battery.qml`)
- **Backend:** `UPower` D-Bus (`org.freedesktop.UPower`)
- **Features:** Percentage + autonomy (time remaining), click toggles view, charging/discharging/charged icons, color thresholds (critical <10%, low <20%, warning <35%)
- **Config:** `criticalThreshold`, `lowThreshold`, `warningThreshold`

#### PowerProfiles (`src/components/PowerProfiles.qml`)
- **Backend:** `power-profiles-daemon` D-Bus (`org.freedesktop.UPower.Profiles`)
- **Features:** Three-mode toggle (Power Saver ⚡ / Balanced ⚖️ / Performance 🚀), active badge, tooltip with profile description
- **Config:** None (uses system daemon)

#### Brightness (`src/components/Brightness.qml`)
- **Backend:** `brightnessctl` (sysfs `/sys/class/backlight/`)
- **Features:** Scroll to adjust (±5%), click toggles OSD, percentage display, icon reflects level
- **Config:** `step` (default 5), `device` (auto-detect)

#### CpuUsage / RamUsage / CpuTemp (`src/components/CpuUsage.qml`, `RamUsage.qml`, `CpuTemp.qml`)
- **Backends:** `/proc/stat`, `free`, `lm-sensors` (`sensors -j`)
- **Features:**
  - **CPU:** 1 Hz poll, aggregate usage %
  - **RAM:** Click toggles GB ↔ %, color-coded (green <60%, yellow <80%, red ≥80%)
  - **Temp:** `Tctl` die temp, 6-color cascade (blue → cyan → neutral → orange → red → maroon), 3s poll
- **Config:** `updateInterval`, `tempThresholds` (array of `[threshold, color]`)

#### Caffeine (`src/components/Caffeine.qml`)
- **Backend:** Wayland `idle-inhibit-unstable-v1` protocol via Quickshell's `IdleInhibit` module
- **Features:** Toggle inhibitor, persistent state (survives reload), icon reflects active/inactive
- **Config:** None

#### Calendar (`src/components/Calendar.qml`)
- **Backend:** `Qt.locale()` + `Date`
- **Features:** Click toggles 12h (`hh:mm AP`) ↔ 24h full (`yyyy-MM-dd HH:mm:ss`), tooltip shows full date
- **Config:** `timeFormat12h`, `timeFormat24h`

#### Shutdown (`src/components/Shutdown.qml`)
- **Backend:** `systemctl` / `loginctl` / `hyprctl`
- **Features:** Centered modal popup (replaces `wlogout`), 6 actions:
  - 🔒 Lock (`loginctl lock-session`)
  - 🚪 Logout (`hyprctl dispatch exit`)
  - 💤 Suspend (`systemctl suspend`)
  - 🌙 Hibernate (`systemctl hibernate`)
  - 🔄 Reboot (`systemctl reboot`)
  - ⏻ Shutdown (`systemctl poweroff`)
- **Config:** `commands` (overridable per-action)

#### Notifications (`src/components/Notifications.qml`)
- **Backend:** `Quickshell.Services.Notifications` module — owns `org.freedesktop.Notifications` on the session bus
- **Features:** Bottom-right popup stack anchored above the bar; `Repeater` binds to `NotificationServer.trackedNotifications()`; new-arrival animation on `notification` signal; per-card dismissal via `dismiss()`/`expire()`; action buttons from `notification.actions`; inline reply field when `hasInlineReply`; urgency-styled accent stripes (low/normal/critical); DND toggle via `Global.qml` property + bell widget beside Caffeine; max visible stack capped at 5
- **Config:** `maxVisible` (default 5), `animationDuration` (default 200ms), `dndEnabled` (bound to `Global.dndEnabled`)

---

## Configuration Files

### `src/Global.qml` — Theme Singleton
```qml
pragma Singleton
import QtQuick
QtObject {
    // Catppuccin Mocha
    readonly property color crust:     "#11111b"
    readonly property color mantle:    "#181825"
    readonly property color base:      "#1e1e2e"
    // ... full palette
    readonly property color backgroundColor: crust
    readonly property color fontColor:       "#cdd6f4"
    readonly property color accentColor:     "#cba6f7"
    readonly property font font: Qt.font({
        family: "CaskaydiaCove NF",
        pixelSize: 13,
        weight: Font.Bold
    })
    readonly property int barHeight: 36
    readonly property int radius:    10
    readonly property real opacity:  0.92
}
```

### `src/shell.qml` — Panel Composition
```qml
import QtQuick
import QtQuick.Layouts
import "." as Global

PanelWindow {
    id: root
    anchors.fill: parent
    layer: "top"
    exclusive: true
    color: "transparent"

    RowLayout {
        anchors.fill: parent
        spacing: Global.spacing

        // LEFT
        RowLayout { Workspaces {} ; WindowTitle {} }

        // CENTER (spacer)
        Item { Layout.fillWidth: true }

        // RIGHT
        RowLayout {
            spacing: Global.spacing
            Tray {}
            Network {} ; Bluetooth {}
            OutputSound {} ; InputSound {}
            Battery {} ; PowerProfiles {} ; Brightness {}
            CpuUsage {} ; RamUsage {} ; CpuTemp {}
            Caffeine {} ; Calendar {} ; Shutdown {}
        }
    }
}
```

### `flake.nix` — Reproducible Environment
```nix
{
  description = "Quickconf - Quickshell status bar for pontos";
  inputs = {
    nixpkgs.url = "github:NixOS/nixpkgs/nixos-24.11";
    quickshell.url = "github:outfoxxed/quickshell";
    quickshell.inputs.nixpkgs.follows = "nixpkgs";
  };
  outputs = { self, nixpkgs, quickshell }: {
    devShells.x86_64-linux.default = nixpkgs.mkShell {
      buildInputs = with nixpkgs; [
        quickshell.packages.x86_64-linux.default
        qt6.qmlls
        qt6.qtdeclarative
        lm_sensors
        power-profiles-daemon
        brightnessctl
        pavucontrol
        blueman
        cascadia-code-fonts
        direnv
      ];
      shellHook = ''
        export QML2_IMPORT_PATH="${PWD}/src:${QML2_IMPORT_PATH}"
        export QMLLS_BUILD_DIRS="${PWD}/src"
      '';
    };
    packages.x86_64-linux.default = nixpkgs.writeShellApplication {
      name = "quickconf";
      runtimeInputs = with nixpkgs; [
        quickshell.packages.x86_64-linux.default
        lm_sensors power-profiles-daemon brightnessctl pavucontrol blueman
        cascadia-code-fonts
      ];
      text = ''
        #!${nixpkgs.runtimeShell}
        export QML2_IMPORT_PATH="${PWD}/src:${QML2_IMPORT_PATH}"
        exec quickshell --path "${PWD}/src"
      '';
    };
  };
}
```

---

## Deployment on Pontos

### Current Setup (Fedora 41 + Hyprland)
```bash
# ~/.config/hypr/autostart.conf
exec-once = quickshell --path ~/code/quickconf/src
```

### NixOS Alternative (if migrating pontos to NixOS)
```nix
# In pontos configuration.nix or home-manager
home.packages = [ (pkgs.callPackage (builtins.fetchGit {
  url = "https://github.com/TheWhale01/quickconf";
}) { }) ];

# Or as a systemd user service
systemd.user.services.quickconf = {
  description = "Quickconf Quickshell Bar";
  after = [ "graphical-session.target" ];
  wants = [ "graphical-session.target" ];
  serviceConfig = {
    Type = "simple";
    ExecStart = "${pkgs.quickconf}/bin/quickconf";
    Restart = "on-failure";
    Environment = [ "QT_QPA_PLATFORM=wayland" ];
  };
  wantedBy = [ "default.target" ];
};
```

### Required System Services (Fedora)
```bash
# Enable required daemons
sudo systemctl enable --now power-profiles-daemon
sudo systemctl enable --now bluetooth
# NetworkManager, PipeWire/WirePlumber, UPower are default on Fedora Workstation
```

### Font Installation
```bash
# Fedora
sudo dnf install cascadia-code-fonts
# Or manually: download CaskaydiaCove NF from nerdfonts.com
fc-cache -fv
fc-list | grep -i caskaydia  # verify
```

---

## Troubleshooting Guide

| Issue | Diagnosis | Resolution |
|-------|-----------|------------|
| Bar invisible | Quickshell crashed or not started | Check `journalctl --user -u quickconf` or run manually |
| Workspaces empty | `$HYPRLAND_INSTANCE_SIGNATURE` unset | Ensure Hyprland exports it; `echo $HYPRLAND_INSTANCE_SIGNATURE` |
| Tray missing icons | SNI watcher not running | `busctl --user status org.kde.StatusNotifierWatcher`; restart bar |
| Temp = N/A | `lm_sensors` not configured | `sudo sensors-detect`; `modprobe coretemp`; verify `sensors -j` |
| Power profiles stuck | `power-profiles-daemon` inactive | `systemctl --user status power-profiles-daemon` |
| Font squares | Nerd Font missing | Install `CaskaydiaCove NF`; `fc-cache -fv` |
| Click actions fail | Commands not in PATH | Use absolute paths in component `command` properties |
| High CPU | Poll intervals too aggressive | Increase `updateInterval` in component files |

### Debug Commands
```bash
# Run with verbose logging
QSG_INFO=1 QT_LOGGING_RULES="*.debug=true" quickshell --path ~/code/quickconf/src

# Test individual component (if isolated)
quickshell --path ~/code/quickconf/src/components/Battery.qml

# Check D-Bus names
busctl --user list | grep -E "(NetworkManager|bluez|UPower|StatusNotifier)"

# Verify Hyprland IPC
hyprctl workspaces
hyprctl activewindow
```

---

## Future Work / Roadmap

| Task | Description | Priority | Related |
|------|-------------|----------|---------|
| ~~**Notification Daemon**~~ | ✅ **IMPLEMENTED** — `Quickshell.Services.Notifications` client; registers as `org.freedesktop.Notifications` owner; bottom-right popup stack with inline replies, actions, DND toggle | ~~High~~ Done | — |
| **Weather Widget** | Open-Meteo integration with Catppuccin-styled forecast cards | Medium | — |
| **Media Player (MPRIS)** | Now Playing widget with play/pause/next/prev, album art, player selector | Medium | — |
| **Screen Recorder Indicator** | Visual recording state via `wf-recorder` / `obs` D-Bus | Low | — |
| **Keyboard Layout Switcher** | `ibus` / `fcitx5` layout indicator with click-to-cycle | Low | — |
| **VPN Status** | `nmcli` / `systemd-resolved` VPN connection indicator with quick-toggle | Low | — |
| **Package Update Notifier** | `dnf` / `flatpak` / `nix` update count with click-to-upgrade | Low | — |

---

## Related Pages

- [[docs/erebos/services/hermes-dashboard]] — Similar Quickshell-based dashboard on Erebos (reference)
- [[ideas/chezmoi-pontos]] — Dotfiles management for pontos (notification daemon config would live here)
- [[todo/pontos-wifi-drop]] — Wi-Fi stability issue on pontos (Network widget UX relevance)

---

## External References

- **Quickshell** — <https://quickshell.outfoxxed.me/> · <https://github.com/quickshell-mirror/quickshell> · <https://git.outfoxxed.me/quickshell/quickshell>
- **Quickshell Notifications Module** — <https://github.com/quickshell-mirror/quickshell/tree/master/src/services/notifications>
- **quickconf Repository** — <https://github.com/TheWhale01/quickconf>
- **Desktop Notifications Spec** — <https://specifications.freedesktop.org/notification-spec/latest/>
- **mako (Reference Daemon)** — <https://github.com/emersion/mako>
- **Qt QML Documentation** — <https://doc.qt.io/qt-6/qtqml-index.html>
- **Hyprland Wiki** — <https://wiki.hypr.land/>
- **Catppuccin Palette** — <https://github.com/catppuccin/catppuccin>

---

*Last verified: 2026-11-26 • Deployed on pontos (Framework 13 AMD • Hyprland • Fedora 41)*