# Control Center Widget - Files and Waybar Integration Guide

This document explains the Control Center (Action Center) widget architecture and provides a step-by-step guide for integrating it with Waybar.

## What is the Control Center?

The Control Center is a comprehensive system control panel that provides quick access to:
- **WiFi/Network** - Network connection management
- **Bluetooth** - Device pairing and connections
- **Volume** - Audio output control
- **Microphone** - Audio input control
- **Night Mode** - Blue light filter toggle
- **Dark Mode** - Light/Dark theme toggle
- **Brightness** - Display brightness control
- **Battery** - Power management (on supported devices)
- **Do Not Disturb** - Notification control
- **VPN** - VPN connections (when available)

## Architecture Overview

The Control Center is built on a modular architecture with three main layers:

### 1. Services Layer (Data/Logic)
Located in `Services/`, these singletons handle system integration:
- `AudioService.qml` - Audio device and volume management
- `NetworkManagerService.qml` - WiFi and network connections
- `BluetoothService.qml` - Bluetooth device management
- `DisplayService.qml` - Brightness and night mode control
- `SessionData.qml` - Theme state (light/dark mode)
- `SettingsData.qml` - User preferences and configuration

### 2. Control Center Module (UI Components)
Located in `Modules/ControlCenter/`, this contains the widget implementation:

#### Core Files
- **`ControlCenterPopout.qml`** - Main popout window container
- **`Models/WidgetModel.qml`** - Widget definitions and management logic
- **`utils/widgets.js`** - Widget manipulation utilities
- **`utils/layout.js`** - Dynamic grid layout calculator
- **`utils/state.js`** - Popout state management

#### Component Files (`Components/`)
- **`DragDropGrid.qml`** - Draggable grid layout for widgets
- **`DragDropWidgetWrapper.qml`** - Individual widget wrapper with drag support
- **`HeaderPane.qml`** - Header with user info and uptime
- **`PowerButton.qml`** - Power menu button
- **`EditControls.qml`** - Edit mode controls
- **`DetailHost.qml`** - Expanded detail view container

#### Widget Files (`Widgets/`)
Toggle/Connection Widgets:
- **`ToggleButton.qml`** - Large toggle button (50% width)
- **`SmallToggleButton.qml`** - Small toggle button (25% width)
- **`BluetoothPill.qml`** - Bluetooth connection widget
- **`CompoundPill.qml`** - Base component for connection widgets
- **`AudioOutputPill.qml`** - Audio output selector
- **`AudioInputPill.qml`** - Audio input selector
- **`BatteryPill.qml`** - Battery status widget
- **`DiskUsagePill.qml`** - Disk usage monitor

Slider Widgets:
- **`AudioSliderRow.qml`** - Volume slider
- **`InputAudioSliderRow.qml`** - Microphone volume slider
- **`BrightnessSliderRow.qml`** - Brightness slider
- **`CompactSlider.qml`** - Base slider component

Other Widgets:
- **`ColorPickerPill.qml`** - Color picker widget
- **`DetailView.qml`** - Detail expansion container
- **`ErrorPill.qml`** - Error/unavailable state widget

#### Detail Views (`Details/`)
Expanded detail screens for deeper configuration:
- **`NetworkDetail.qml`** - WiFi network list and connection
- **`BluetoothDetail.qml`** - Bluetooth device list and pairing
- **`AudioOutputDetail.qml`** - Audio output device selection
- **`AudioInputDetail.qml`** - Audio input device selection
- **`BatteryDetail.qml`** - Battery stats and power profiles
- **`DiskUsageDetail.qml`** - Detailed disk usage stats
- **`BluetoothCodecSelector.qml`** - Bluetooth audio codec picker

### 3. DankBar Integration
Located in `Modules/DankBar/Widgets/`:
- **`ControlCenterButton.qml`** - Bar widget that triggers the Control Center popout

### 4. Common/Shared Resources
- **`Common/Theme.qml`** - Material Design 3 theme singleton
- **`Widgets/DankIcon.qml`** - Icon component
- **`Widgets/DankSlider.qml`** - Enhanced slider widget
- **`Widgets/DankToggle.qml`** - Toggle switch component
- **`Widgets/StyledRect.qml`** - Themed rectangle component
- **`Widgets/StyledText.qml`** - Themed text component

## Complete File List

### Essential Files (Core Functionality)

#### Services (Backend)
```
Services/AudioService.qml
Services/NetworkManagerService.qml
Services/BluetoothService.qml
Services/DisplayService.qml
Services/SessionData.qml
Services/SettingsData.qml
Services/SessionService.qml
Services/VpnService.qml
Services/DgopService.qml
Services/BatteryService.qml
Services/UserInfoService.qml
```

#### Control Center Module
```
Modules/ControlCenter/ControlCenterPopout.qml
Modules/ControlCenter/Models/WidgetModel.qml
Modules/ControlCenter/utils/widgets.js
Modules/ControlCenter/utils/layout.js
Modules/ControlCenter/utils/state.js
```

#### Components
```
Modules/ControlCenter/Components/DragDropGrid.qml
Modules/ControlCenter/Components/DragDropWidgetWrapper.qml
Modules/ControlCenter/Components/HeaderPane.qml
Modules/ControlCenter/Components/PowerButton.qml
Modules/ControlCenter/Components/EditControls.qml
Modules/ControlCenter/Components/DetailHost.qml
Modules/ControlCenter/Components/DragDropDetailHost.qml
Modules/ControlCenter/Components/ActionTile.qml
Modules/ControlCenter/Components/SizeControls.qml
Modules/ControlCenter/Components/Typography.qml
```

#### Widgets
```
Modules/ControlCenter/Widgets/ToggleButton.qml
Modules/ControlCenter/Widgets/SmallToggleButton.qml
Modules/ControlCenter/Widgets/BluetoothPill.qml
Modules/ControlCenter/Widgets/CompoundPill.qml
Modules/ControlCenter/Widgets/AudioOutputPill.qml
Modules/ControlCenter/Widgets/AudioInputPill.qml
Modules/ControlCenter/Widgets/AudioSliderRow.qml
Modules/ControlCenter/Widgets/InputAudioSliderRow.qml
Modules/ControlCenter/Widgets/BrightnessSliderRow.qml
Modules/ControlCenter/Widgets/CompactSlider.qml
Modules/ControlCenter/Widgets/BatteryPill.qml
Modules/ControlCenter/Widgets/DiskUsagePill.qml
Modules/ControlCenter/Widgets/ColorPickerPill.qml
Modules/ControlCenter/Widgets/DetailView.qml
Modules/ControlCenter/Widgets/ErrorPill.qml
```

#### Detail Views
```
Modules/ControlCenter/Details/NetworkDetail.qml
Modules/ControlCenter/Details/BluetoothDetail.qml
Modules/ControlCenter/Details/AudioOutputDetail.qml
Modules/ControlCenter/Details/AudioInputDetail.qml
Modules/ControlCenter/Details/BatteryDetail.qml
Modules/ControlCenter/Details/DiskUsageDetail.qml
Modules/ControlCenter/Details/BluetoothCodecSelector.qml
```

#### Common/Shared
```
Common/Theme.qml
Common/SettingsData.qml
Common/SessionData.qml
Widgets/DankIcon.qml
Widgets/DankSlider.qml
Widgets/DankToggle.qml
Widgets/StyledRect.qml
Widgets/StyledText.qml
Widgets/DankPopout.qml
Widgets/StateLayer.qml
```

#### DankBar Integration
```
Modules/DankBar/Widgets/ControlCenterButton.qml
```

## How It Works

### Widget System Flow

1. **Widget Definitions** (`WidgetModel.qml`)
   - Defines all available widgets with metadata (icon, text, type, availability)
   - Default widgets: volumeSlider, brightnessSlider, wifi, bluetooth, audioOutput, audioInput, nightMode, darkMode

2. **User Configuration** (`SettingsData.controlCenterWidgets`)
   - User-selected widgets stored in config JSON
   - Each widget has: `id`, `enabled`, `width` (25/50/100 for grid layout)

3. **Dynamic Layout** (`DragDropGrid.qml` + `layout.js`)
   - Calculates responsive grid layout based on widget widths
   - Automatically arranges widgets in rows that fit container width
   - Supports drag-and-drop reordering in edit mode

4. **Widget Rendering** (`DragDropGrid.qml`)
   - Loads appropriate component based on widget ID
   - Maps widget data to component properties
   - Binds to services for reactive updates

5. **Service Binding**
   - Widgets bind directly to service properties
   - Example: `BluetoothService.enabled`, `AudioService.volume`
   - Changes propagate automatically through Qt property system

### Popout Lifecycle

1. **Trigger** - User clicks `ControlCenterButton` in DankBar
2. **Open** - `ControlCenterPopout` becomes visible
3. **Auto-refresh** - Network scanning enabled, uptime fetched
4. **Interaction** - User toggles settings, expands details
5. **Close** - Network scanning disabled, popout hidden

---

## Waybar Integration Guide

⚠️ **Important Limitation**: DankMaterialShell's Control Center is built on **Quickshell** (a QML-based framework). Waybar is a completely different framework that uses GTK/CSS. **Direct integration is not possible** due to fundamental architectural incompatibilities.

However, you have several options:

### Option 1: Use Native Waybar Modules (Recommended)

Waybar has built-in modules for most Control Center features. Configure them in your `~/.config/waybar/config.json`:

```json
{
  "modules-right": [
    "pulseaudio",
    "network",
    "bluetooth",
    "backlight",
    "battery",
    "custom/nightmode",
    "custom/darkmode"
  ],
  
  "pulseaudio": {
    "format": "{icon} {volume}%",
    "format-muted": "󰖁 Muted",
    "format-icons": {
      "default": ["󰕿", "󰖀", "󰕾"]
    },
    "on-click": "pavucontrol",
    "tooltip": true
  },
  
  "network": {
    "format-wifi": "󰖩 {essid}",
    "format-ethernet": "󰈁 Connected",
    "format-disconnected": "󰖪 Disconnected",
    "on-click": "nm-connection-editor",
    "tooltip-format": "{ifname}: {ipaddr}/{cidr}"
  },
  
  "bluetooth": {
    "format": "󰂯 {status}",
    "format-connected": "󰂱 {device_alias}",
    "on-click": "blueman-manager",
    "tooltip-format": "{controller_alias}\t{controller_address}"
  },
  
  "backlight": {
    "format": "{icon} {percent}%",
    "format-icons": ["󰃞", "󰃟", "󰃠"],
    "on-scroll-up": "brightnessctl set +5%",
    "on-scroll-down": "brightnessctl set 5%-"
  },
  
  "battery": {
    "format": "{icon} {capacity}%",
    "format-icons": ["", "", "", "", ""],
    "format-charging": "󰂄 {capacity}%",
    "states": {
      "warning": 30,
      "critical": 15
    }
  },
  
  "custom/nightmode": {
    "format": "{}",
    "exec": "~/.config/waybar/scripts/nightmode-status.sh",
    "on-click": "~/.config/waybar/scripts/nightmode-toggle.sh",
    "interval": 5,
    "return-type": "json"
  },
  
  "custom/darkmode": {
    "format": "{}",
    "exec": "~/.config/waybar/scripts/darkmode-status.sh",
    "on-click": "~/.config/waybar/scripts/darkmode-toggle.sh",
    "interval": 5,
    "return-type": "json"
  }
}
```

#### Helper Scripts

Create these scripts in `~/.config/waybar/scripts/`:

**nightmode-toggle.sh**:
```bash
#!/bin/bash
# Toggle night mode using gammastep or wlsunset
if pgrep gammastep > /dev/null; then
    pkill gammastep
else
    gammastep -O 4500 &
fi
```

**nightmode-status.sh**:
```bash
#!/bin/bash
if pgrep gammastep > /dev/null; then
    echo '{"text": "󰛨", "tooltip": "Night mode enabled", "class": "active"}'
else
    echo '{"text": "󰛨", "tooltip": "Night mode disabled", "class": "inactive"}'
fi
```

**darkmode-toggle.sh**:
```bash
#!/bin/bash
# Toggle GTK theme
current=$(gsettings get org.gnome.desktop.interface color-scheme)
if [[ "$current" == "'prefer-dark'" ]]; then
    gsettings set org.gnome.desktop.interface color-scheme 'prefer-light'
else
    gsettings set org.gnome.desktop.interface color-scheme 'prefer-dark'
fi
```

**darkmode-status.sh**:
```bash
#!/bin/bash
current=$(gsettings get org.gnome.desktop.interface color-scheme)
if [[ "$current" == "'prefer-dark'" ]]; then
    echo '{"text": "󰖔", "tooltip": "Dark mode", "class": "active"}'
else
    echo '{"text": "󰖔", "tooltip": "Light mode", "class": "inactive"}'
fi
```

Make scripts executable:
```bash
chmod +x ~/.config/waybar/scripts/*.sh
```

### Option 2: Use DMS IPC Commands

If you're running DankMaterialShell alongside Waybar, you can control DMS features via IPC:

```json
{
  "custom/dms-nightmode": {
    "format": "󰛨",
    "on-click": "dms ipc call night toggle",
    "tooltip": true
  },
  
  "custom/dms-darkmode": {
    "format": "󰖔",
    "on-click": "dms ipc call theme toggle",
    "tooltip": true
  }
}
```

Available DMS IPC commands (see `docs/IPC.md`):
- `dms ipc call theme toggle` - Toggle dark/light mode
- `dms ipc call night toggle` - Toggle night mode
- `dms ipc call audio volume <0-100>` - Set volume
- `dms ipc call audio mute` - Toggle mute
- `dms ipc call brightness set <0-100>` - Set brightness

### Option 3: Create a Unified Control Panel Script

Create a rofi/wofi menu that mimics Control Center functionality:

**control-center.sh**:
```bash
#!/bin/bash

# Create rofi menu with all options
OPTIONS="󰖩 WiFi Settings
󰂱 Bluetooth
󰕾 Audio Settings
󰃞 Brightness
󰛨 Night Mode
󰖔 Dark Mode
 Battery Info
 System Settings"

SELECTION=$(echo -e "$OPTIONS" | rofi -dmenu -p "Control Center" -theme-str 'window {width: 400px;}')

case "$SELECTION" in
    "󰖩 WiFi Settings")
        nm-connection-editor &
        ;;
    "󰂱 Bluetooth")
        blueman-manager &
        ;;
    "󰕾 Audio Settings")
        pavucontrol &
        ;;
    "󰃞 Brightness")
        # Create brightness control dialog
        current=$(brightnessctl g)
        max=$(brightnessctl m)
        percent=$((current * 100 / max))
        new=$(echo -e "10\n25\n50\n75\n100" | rofi -dmenu -p "Brightness ($percent%)")
        [ -n "$new" ] && brightnessctl set "$new%"
        ;;
    "󰛨 Night Mode")
        if pgrep gammastep > /dev/null; then
            pkill gammastep
            notify-send "Night Mode" "Disabled"
        else
            gammastep -O 4500 &
            notify-send "Night Mode" "Enabled"
        fi
        ;;
    "󰖔 Dark Mode")
        current=$(gsettings get org.gnome.desktop.interface color-scheme)
        if [[ "$current" == "'prefer-dark'" ]]; then
            gsettings set org.gnome.desktop.interface color-scheme 'prefer-light'
            notify-send "Theme" "Light mode enabled"
        else
            gsettings set org.gnome.desktop.interface color-scheme 'prefer-dark'
            notify-send "Theme" "Dark mode enabled"
        fi
        ;;
    " Battery Info")
        gnome-power-statistics &
        ;;
    " System Settings")
        gnome-control-center &
        ;;
esac
```

Add to Waybar config:
```json
{
  "custom/control-center": {
    "format": "󰘳",
    "on-click": "~/.config/waybar/scripts/control-center.sh",
    "tooltip-format": "Control Center"
  }
}
```

### Option 4: Use Existing Control Center Alternatives

Consider these standalone control panel solutions that work with Waybar:

1. **nwg-panel** - Sway-compatible panel with built-in control center
2. **eww** - ElKowar's Wacky Widgets - Scriptable widgets in Yuck/Scheme
3. **ags** - Aylur's GTK Shell - GTK-based widget system similar to Quickshell

---

## Summary

**DankMaterialShell Control Center Files** (for reference/porting):
- **Services**: 11 files (AudioService, NetworkManagerService, BluetoothService, etc.)
- **Control Center Module**: 40+ files (widgets, components, layouts)
- **Common/Shared**: 9 files (Theme, icons, styled components)
- **Total**: ~60 files forming a cohesive QML-based system

**Waybar Integration**:
- ❌ Direct port not possible (QML vs GTK/CSS incompatibility)
- ✅ Use native Waybar modules for similar functionality
- ✅ Use DMS IPC if running both systems
- ✅ Create custom scripts/menus for unified UX
- ✅ Consider GTK-based alternatives (eww, ags) for more direct porting

**Recommended Approach**:
1. Use Waybar's built-in modules (pulseaudio, network, bluetooth, etc.)
2. Add custom modules for night/dark mode toggles
3. Create a rofi/wofi script for a unified control panel experience
4. Style with CSS to match DMS Material Design aesthetic

For the best DankMaterialShell experience, use DankMaterialShell itself as your desktop shell. The Control Center is deeply integrated with the Quickshell framework and designed as part of the complete desktop environment.
