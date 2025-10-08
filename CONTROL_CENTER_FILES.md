# Control Center Files Documentation

This document lists all the files that constitute the Control Center (action center-like widget) which provides system controls for WiFi, Bluetooth, volume, microphone, night mode, dark mode, and more.

## Overview

The Control Center is DankMaterialShell's quick settings panel, similar to Windows Action Center or GNOME's Quick Settings. It provides quick access to system controls and settings through a popout interface.

## File Structure Tree

```
Modules/ControlCenter/
├── ControlCenterPopout.qml          # Main popout component
├── PowerMenu.qml                     # Power menu modal
│
├── Models/
│   └── WidgetModel.qml              # Widget definitions and configuration
│
├── Widgets/                          # Individual control widgets
│   ├── ToggleButton.qml             # Base toggle (Night Mode, Dark Mode, DND, etc.)
│   ├── SmallToggleButton.qml        # Compact toggle variant
│   ├── CompoundPill.qml             # Base for connection widgets
│   ├── BluetoothPill.qml            # Bluetooth control
│   ├── AudioOutputPill.qml          # Audio output device selection
│   ├── AudioInputPill.qml           # Audio input device selection
│   ├── AudioSliderRow.qml           # Volume control slider
│   ├── InputAudioSliderRow.qml      # Microphone volume slider
│   ├── BrightnessSliderRow.qml      # Brightness control slider
│   ├── CompactSlider.qml            # Reusable compact slider
│   ├── BatteryPill.qml              # Battery status widget
│   ├── SmallBatteryButton.qml       # Compact battery variant
│   ├── DiskUsagePill.qml            # Disk usage widget
│   ├── ColorPickerPill.qml          # Color picker widget
│   ├── ErrorPill.qml                # Error state display
│   └── DetailView.qml               # Container for expanded views
│
├── Details/                          # Expanded detail panels
│   ├── NetworkDetail.qml            # WiFi network list and management
│   ├── BluetoothDetail.qml          # Bluetooth device management
│   ├── BluetoothCodecSelector.qml   # Bluetooth codec selection
│   ├── AudioOutputDetail.qml        # Audio output device list
│   ├── AudioInputDetail.qml         # Audio input device list
│   ├── BatteryDetail.qml            # Battery info and power profiles
│   └── DiskUsageDetail.qml          # Filesystem usage details
│
├── Components/                       # UI/Layout components
│   ├── DragDropGrid.qml             # Widget grid with drag-and-drop
│   ├── DragDropWidgetWrapper.qml    # Draggable widget wrapper
│   ├── DragDropDetailHost.qml       # Detail view drag host
│   ├── DetailHost.qml               # Detail view container
│   ├── HeaderPane.qml               # Control Center header
│   ├── EditControls.qml             # Widget editing controls
│   ├── SizeControls.qml             # Widget size controls
│   ├── PowerButton.qml              # Power menu button
│   ├── ActionTile.qml               # Reusable action tile
│   └── Typography.qml               # Typography utilities
│
├── BuiltinPlugins/
│   └── VpnWidget.qml                # VPN connection widget
│
└── utils/                            # JavaScript utilities
    ├── widgets.js                   # Widget management
    ├── layout.js                    # Layout calculations
    └── state.js                     # State management

Related Files:
├── Modules/DankBar/Widgets/
│   └── ControlCenterButton.qml      # Bar button that opens Control Center
│
├── Modules/Plugins/
│   └── PluginControlCenterWrapper.qml  # Plugin widget wrapper
│
└── DMSShellIPC.qml                   # IPC integration (control-center commands)
```

## Main Entry Point

### Core Control Center File
- **`Modules/ControlCenter/ControlCenterPopout.qml`** - Main popout component that orchestrates the Control Center interface. Handles visibility, positioning, expansion states, and loads all sub-components.

## Widget Configuration & Models

### Widget Models and Definitions
- **`Modules/ControlCenter/Models/WidgetModel.qml`** - Defines all available Control Center widgets including:
  - `nightMode` - Blue light filter toggle
  - `darkMode` - System theme toggle
  - `doNotDisturb` - Notification blocking toggle
  - `idleInhibitor` - Screen timeout prevention
  - `wifi` - Network/Wi-Fi connection controls
  - `bluetooth` - Bluetooth device management
  - `audioOutput` - Speaker/audio output settings
  - `audioInput` - Microphone/audio input settings
  - `volumeSlider` - Audio volume control slider
  - `brightnessSlider` - Display brightness control slider
  - `inputVolumeSlider` - Microphone volume control slider
  - `battery` - Battery and power management
  - `diskUsage` - Filesystem usage monitoring
  - `colorPicker` - Color palette picker
  - `builtin_vpn` - VPN connection management

### Utility Scripts
- **`Modules/ControlCenter/utils/widgets.js`** - Widget management utilities:
  - Widget addition/removal
  - Widget sizing and reordering
  - Default widget configuration
  - Unique ID generation for multi-instance widgets

- **`Modules/ControlCenter/utils/layout.js`** - Layout calculation utilities:
  - Dynamic row/column layout calculations
  - Widget width calculations (25%, 50%, 75%, 100%)
  - Expanded widget row tracking

- **`Modules/ControlCenter/utils/state.js`** - State management utilities:
  - Trigger position calculations
  - Section opening/closing logic
  - Section toggling

## Widget Components

### Toggle Widgets (Simple On/Off Controls)
- **`Modules/ControlCenter/Widgets/ToggleButton.qml`** - Base toggle button component
  - Used for: Night Mode, Dark Mode, Do Not Disturb, Keep Awake
  - Features: Icon, primary/secondary text, active state styling

- **`Modules/ControlCenter/Widgets/SmallToggleButton.qml`** - Compact toggle variant

### Connection Widgets (Expandable for Device Selection)
- **`Modules/ControlCenter/Widgets/CompoundPill.qml`** - Base component for connection widgets
  - Features: Toggle area, expand area, active state, icon, primary/secondary text
  - Used as base for WiFi, Bluetooth, Audio widgets

- **`Modules/ControlCenter/Widgets/BluetoothPill.qml`** - Bluetooth control widget
  - Shows: Bluetooth on/off state, connected device name
  - Expands to: Device list with pairing/connection controls

### Audio Control Widgets
- **`Modules/ControlCenter/Widgets/AudioOutputPill.qml`** - Audio output selection widget
  - Shows: Current output device (speakers, headphones, etc.)
  - Expands to: List of available audio output devices

- **`Modules/ControlCenter/Widgets/AudioInputPill.qml`** - Audio input selection widget
  - Shows: Current input device (microphone, line-in, etc.)
  - Expands to: List of available audio input devices

- **`Modules/ControlCenter/Widgets/AudioSliderRow.qml`** - Volume control slider
  - Features: Mute toggle icon, volume percentage slider
  - Direct volume adjustment for audio output

- **`Modules/ControlCenter/Widgets/InputAudioSliderRow.qml`** - Microphone volume slider
  - Features: Mute toggle icon, input volume percentage slider
  - Direct volume adjustment for audio input

- **`Modules/ControlCenter/Widgets/BrightnessSliderRow.qml`** - Display brightness slider
  - Features: Brightness icon, brightness percentage slider
  - Requires DisplayService brightness support

- **`Modules/ControlCenter/Widgets/CompactSlider.qml`** - Reusable compact slider component

### Other Widget Types
- **`Modules/ControlCenter/Widgets/BatteryPill.qml`** - Battery status and power profile widget
- **`Modules/ControlCenter/Widgets/SmallBatteryButton.qml`** - Compact battery variant
- **`Modules/ControlCenter/Widgets/DiskUsagePill.qml`** - Disk usage monitoring widget
- **`Modules/ControlCenter/Widgets/ColorPickerPill.qml`** - Theme color picker widget
- **`Modules/ControlCenter/Widgets/ErrorPill.qml`** - Error state display widget
- **`Modules/ControlCenter/Widgets/DetailView.qml`** - Container for expanded detail views

## Detail Views (Expanded Panels)

### Network & Connectivity Details
- **`Modules/ControlCenter/Details/NetworkDetail.qml`** - Wi-Fi network list and connection management
  - Network scanning, saved networks, connection status
  
- **`Modules/ControlCenter/Details/BluetoothDetail.qml`** - Bluetooth device management
  - Device scanning, pairing, connection, trusted devices
  
- **`Modules/ControlCenter/Details/BluetoothCodecSelector.qml`** - Bluetooth audio codec selection

### Audio Details
- **`Modules/ControlCenter/Details/AudioOutputDetail.qml`** - Audio output device selection
  - List of speakers, headphones, HDMI audio, etc.
  
- **`Modules/ControlCenter/Details/AudioInputDetail.qml`** - Audio input device selection
  - List of microphones, line-in devices, etc.

### Other Details
- **`Modules/ControlCenter/Details/BatteryDetail.qml`** - Battery information and power profiles
- **`Modules/ControlCenter/Details/DiskUsageDetail.qml`** - Filesystem usage details

## UI Components

### Layout Components
- **`Modules/ControlCenter/Components/DragDropGrid.qml`** - Drag-and-drop widget grid layout
  - Handles widget reordering in edit mode
  - Calculates responsive row/column layout

- **`Modules/ControlCenter/Components/DragDropWidgetWrapper.qml`** - Wrapper for draggable widgets
  - Provides drag handles and edit controls
  
- **`Modules/ControlCenter/Components/DragDropDetailHost.qml`** - Host for detail view drag operations

- **`Modules/ControlCenter/Components/DetailHost.qml`** - Container for detail views

### UI Elements
- **`Modules/ControlCenter/Components/HeaderPane.qml`** - Control Center header
  - User info, edit mode toggle, power button, lock button

- **`Modules/ControlCenter/Components/EditControls.qml`** - Widget editing controls
  - Add widget menu, reset to defaults, clear all

- **`Modules/ControlCenter/Components/SizeControls.qml`** - Widget size adjustment controls

- **`Modules/ControlCenter/Components/PowerButton.qml`** - Power menu button

- **`Modules/ControlCenter/Components/ActionTile.qml`** - Reusable action tile component

- **`Modules/ControlCenter/Components/Typography.qml`** - Typography utilities

## Integration Components

### DankBar Button
- **`Modules/DankBar/Widgets/ControlCenterButton.qml`** - Bar widget that opens Control Center
  - Shows: Network, Bluetooth, and Audio status icons
  - Click action: Opens Control Center popout
  - Scroll action: Volume adjustment on audio icon

### Built-in Plugins
- **`Modules/ControlCenter/BuiltinPlugins/VpnWidget.qml`** - VPN connection widget (built-in plugin)

### Plugin System Integration
- **`Modules/Plugins/PluginControlCenterWrapper.qml`** - Wrapper for external plugin widgets in Control Center

## Power Menu (Related)
- **`Modules/ControlCenter/PowerMenu.qml`** - Power menu modal (shutdown, restart, sleep, etc.)
  - Opened from Control Center header

## IPC Integration
- **`DMSShellIPC.qml`** - Provides IPC commands for Control Center:
  - `control-center.open()` - Open Control Center
  - `control-center.close()` - Close Control Center
  - `control-center.toggle()` - Toggle Control Center visibility

## Feature Summary

### WiFi (Network)
- **Widget**: Uses CompoundPill base, defined in WidgetModel as `wifi`
- **Detail View**: `NetworkDetail.qml` - Network scanning, connection, saved networks
- **Service**: Integrates with `NetworkManagerService` (Services/NetworkManagerService.qml)

### Bluetooth
- **Widget**: `BluetoothPill.qml` (CompoundPill-based)
- **Detail View**: `BluetoothDetail.qml` - Device pairing, connection, management
- **Codec Selector**: `BluetoothCodecSelector.qml` - Audio codec selection
- **Service**: Integrates with `BluetoothService` (Services/BluetoothService.qml)

### Volume (Audio Output)
- **Widget**: `AudioOutputPill.qml` (device selection) + `AudioSliderRow.qml` (volume control)
- **Detail View**: `AudioOutputDetail.qml` - Output device selection
- **Service**: Integrates with `AudioService` (Services/AudioService.qml) via PipeWire

### Microphone (Audio Input)
- **Widget**: `AudioInputPill.qml` (device selection) + `InputAudioSliderRow.qml` (volume control)
- **Detail View**: `AudioInputDetail.qml` - Input device selection
- **Service**: Integrates with `AudioService` for input devices

### Night Mode
- **Widget**: `ToggleButton.qml` (configured as `nightMode` in WidgetModel)
- **Feature**: Blue light filter toggle
- **Service**: Integrates with `DisplayService.automationAvailable` (Services/DisplayService.qml)

### Dark Mode
- **Widget**: `ToggleButton.qml` (configured as `darkMode` in WidgetModel)
- **Feature**: System theme toggle (light/dark)
- **Service**: Integrates with `Theme` singleton (Common/Theme.qml)

## File Count Summary

- **Total Control Center QML files**: 38
- **Core Components**: 11
- **Widgets**: 16
- **Detail Views**: 7
- **Utility Scripts**: 3
- **Related Integration**: 1 (ControlCenterButton.qml)

## Key Services Used

The Control Center integrates with these service singletons:
- `NetworkManagerService` - WiFi and network management
- `BluetoothService` - Bluetooth device management
- `AudioService` - Audio input/output and volume control
- `DisplayService` - Brightness and night mode
- `BatteryService` - Battery status and power profiles
- `VpnService` - VPN connections
- `SessionService` - Idle inhibitor (Keep Awake)
- `NotificationService` - Do Not Disturb
- `Theme` - Dark mode toggle
- `SettingsData` - Widget configuration persistence
- `PluginService` - External plugin integration

## Architecture Pattern

The Control Center follows a modular architecture:

1. **Main Popout** (`ControlCenterPopout.qml`) - Container and orchestrator
2. **Widget Model** (`WidgetModel.qml`) - Widget definitions and configuration
3. **Layout System** (`DragDropGrid.qml` + layout.js) - Responsive grid layout
4. **Widget Components** - Individual control widgets (pills, sliders, toggles)
5. **Detail Views** - Expanded panels for complex controls
6. **Services Integration** - Binds to system services for functionality
7. **Edit Mode** - Drag-and-drop customization system

This architecture allows for:
- User customization of widget layout
- Responsive widget sizing (25%, 50%, 75%, 100% width)
- Expandable detail views for complex controls
- Plugin system integration
- Service-based reactivity
