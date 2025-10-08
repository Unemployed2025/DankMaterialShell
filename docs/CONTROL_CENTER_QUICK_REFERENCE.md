# Control Center Quick Reference

## Feature-to-File Mapping

This table shows which files handle each Control Center feature.

| Feature | Widget Component | Service Backend | Detail View | IPC Command |
|---------|-----------------|-----------------|-------------|-------------|
| **WiFi/Network** | `BluetoothPill.qml` (via CompoundPill) | `NetworkManagerService.qml` | `NetworkDetail.qml` | `dms ipc call network ...` |
| **Bluetooth** | `BluetoothPill.qml` | `BluetoothService.qml` | `BluetoothDetail.qml` | N/A |
| **Volume** | `AudioSliderRow.qml` | `AudioService.qml` | N/A | `dms ipc call audio volume <0-100>` |
| **Microphone** | `InputAudioSliderRow.qml` | `AudioService.qml` | N/A | N/A |
| **Audio Output** | `AudioOutputPill.qml` | `AudioService.qml` | `AudioOutputDetail.qml` | N/A |
| **Audio Input** | `AudioInputPill.qml` | `AudioService.qml` | `AudioInputDetail.qml` | N/A |
| **Brightness** | `BrightnessSliderRow.qml` | `DisplayService.qml` | N/A | `dms ipc call brightness set <0-100>` |
| **Night Mode** | `ToggleButton.qml` or `SmallToggleButton.qml` | `DisplayService.qml` | N/A | `dms ipc call night toggle` |
| **Dark Mode** | `ToggleButton.qml` or `SmallToggleButton.qml` | `SessionData.qml`, `Theme.qml` | N/A | `dms ipc call theme toggle` |
| **Battery** | `BatteryPill.qml` | `BatteryService.qml` | `BatteryDetail.qml` | N/A |
| **Do Not Disturb** | `ToggleButton.qml` or `SmallToggleButton.qml` | `SessionData.qml` | N/A | N/A |
| **Keep Awake** | `ToggleButton.qml` or `SmallToggleButton.qml` | `SessionService.qml` | N/A | N/A |
| **Disk Usage** | `DiskUsagePill.qml` | `DgopService.qml` | `DiskUsageDetail.qml` | N/A |
| **Color Picker** | `ColorPickerPill.qml` | `Theme.qml` | N/A | N/A |
| **VPN** | `VpnWidget.qml` (builtin plugin) | `VpnService.qml` | N/A | N/A |

## Widget Type Mapping

| Widget ID | Type | Component | Width Options |
|-----------|------|-----------|---------------|
| `volumeSlider` | Slider | `AudioSliderRow.qml` | 100% only |
| `brightnessSlider` | Slider | `BrightnessSliderRow.qml` | 100% only |
| `inputVolumeSlider` | Slider | `InputAudioSliderRow.qml` | 100% only |
| `wifi` | Connection | `BluetoothPill.qml` (CompoundPill) | 50%, 100% |
| `bluetooth` | Connection | `BluetoothPill.qml` | 50%, 100% |
| `audioOutput` | Connection | `AudioOutputPill.qml` | 50%, 100% |
| `audioInput` | Connection | `AudioInputPill.qml` | 50%, 100% |
| `nightMode` | Toggle | `ToggleButton.qml` / `SmallToggleButton.qml` | 25%, 50%, 100% |
| `darkMode` | Toggle | `ToggleButton.qml` / `SmallToggleButton.qml` | 25%, 50%, 100% |
| `doNotDisturb` | Toggle | `ToggleButton.qml` / `SmallToggleButton.qml` | 25%, 50%, 100% |
| `idleInhibitor` | Toggle | `ToggleButton.qml` / `SmallToggleButton.qml` | 25%, 50%, 100% |
| `battery` | Action | `BatteryPill.qml` | 50%, 100% |
| `diskUsage` | Action | `DiskUsagePill.qml` | 50%, 100% |
| `colorPicker` | Action | `ColorPickerPill.qml` | 50%, 100% |

## Service Property Reference

### AudioService
```qml
property var sink          // Current audio output device
property var source        // Current audio input device
property real volume       // Output volume (0.0 - 1.0)
property real inputVolume  // Input volume (0.0 - 1.0)
property bool muted        // Output mute state
property bool inputMuted   // Input mute state
property var sinks         // List of available output devices
property var sources       // List of available input devices
```

### NetworkManagerService
```qml
property bool wifiEnabled         // WiFi radio state
property bool wifiAvailable       // WiFi hardware available
property string networkStatus     // "connected" | "disconnected" | "connecting"
property string wifiSignalIcon    // Icon name for signal strength
property var accessPoints         // List of available networks
property var activeConnection     // Current connection info
```

### BluetoothService
```qml
property bool available     // Bluetooth hardware available
property bool enabled       // Bluetooth radio state
property var adapter        // Bluetooth adapter object
property var devices        // Map of paired/discovered devices
```

### DisplayService
```qml
property bool brightnessAvailable    // Brightness control available
property int brightnessLevel         // Current brightness (0-100)
property bool nightModeEnabled       // Night mode state
property bool automationAvailable    // Night mode automation available
property int nightModeTemperature    // Color temperature (K)
```

### SessionData
```qml
property bool isLightMode           // Light/dark theme state
property bool doNotDisturb          // DND notification state
property bool nightModeAutoEnabled  // Night mode automation enabled
property int nightModeTemperature   // Night mode temperature
```

### BatteryService
```qml
property bool batteryAvailable  // Battery hardware present
property int batteryLevel       // Battery percentage (0-100)
property bool isCharging        // Charging state
property string powerProfile    // "performance" | "balanced" | "power-saver"
property int timeRemaining      // Estimated time (seconds)
```

## Common File Dependencies

Every Control Center widget/component typically imports:

```qml
import QtQuick                    // Core QML types
import qs.Common                  // Theme singleton
import qs.Services                // All services
import qs.Widgets                 // Shared widgets (DankIcon, etc.)
import qs.Modules.ControlCenter.Widgets  // CC-specific widgets
```

## Styling Constants (from Theme.qml)

```qml
Theme.primary                // Primary accent color
Theme.surfaceContainerHigh   // Widget background
Theme.surfaceText            // Text color
Theme.outline                // Border color
Theme.cornerRadius           // Border radius (px)
Theme.spacingS               // Small spacing (8px)
Theme.spacingM               // Medium spacing (12px)
Theme.spacingL               // Large spacing (16px)
Theme.fontSizeMedium         // Medium font size
Theme.shortDuration          // Animation duration (150ms)
```

## Default Configuration

Default widgets when user hasn't customized (from `WidgetModel.qml`):

```javascript
[
    {"id": "volumeSlider", "enabled": true, "width": 50},
    {"id": "brightnessSlider", "enabled": true, "width": 50},
    {"id": "wifi", "enabled": true, "width": 50},
    {"id": "bluetooth", "enabled": true, "width": 50},
    {"id": "audioOutput", "enabled": true, "width": 50},
    {"id": "audioInput", "enabled": true, "width": 50},
    {"id": "nightMode", "enabled": true, "width": 50},
    {"id": "darkMode", "enabled": true, "width": 50}
]
```

## System Requirements

Each feature has system dependencies:

| Feature | Required Tool/Service | Detection Property |
|---------|----------------------|-------------------|
| WiFi | NetworkManager | `NetworkManagerService.wifiAvailable` |
| Bluetooth | BlueZ | `BluetoothService.available` |
| Audio | PulseAudio/PipeWire | Always available |
| Brightness | `brightnessctl` or `light` | `DisplayService.brightnessAvailable` |
| Night Mode | `gammastep` or `wlsunset` | `DisplayService.automationAvailable` |
| Battery | System battery | `BatteryService.batteryAvailable` |
| VPN | NetworkManager VPN plugins | `VpnService.available` |
| Disk Usage | `dgop` tool | `DgopService.dgopAvailable` |

## Key Architectural Concepts

### 1. Reactive Property Binding
Widgets automatically update when service properties change:
```qml
// Widget binds to service
enabled: BluetoothService.enabled

// Service updates property
BluetoothService.enabled = true

// Widget UI updates automatically (no manual refresh needed)
```

### 2. Component Instantiation
Widgets are instantiated dynamically based on configuration:
```qml
// DragDropGrid loads appropriate component
Loader {
    sourceComponent: {
        switch (widgetData.id) {
            case "wifi": return wifiComponent
            case "bluetooth": return bluetoothComponent
            // etc.
        }
    }
}
```

### 3. Smart Feature Detection
Widgets hide when features are unavailable:
```qml
visible: DisplayService.brightnessAvailable && enabled
```

### 4. Edit Mode
Grid supports drag-and-drop reordering:
```qml
editMode: true  // Enable drag handles and reordering
```

## Files You Can Safely Ignore

These files exist but are not essential for basic Control Center functionality:

- `PowerMenu.qml` - Separate power menu (shutdown/reboot)
- `Components/EditControls.qml` - Edit mode UI
- `Components/SizeControls.qml` - Widget size controls
- `Components/Typography.qml` - Text style components
- `BuiltinPlugins/VpnWidget.qml` - VPN plugin (optional)
- `Details/BluetoothCodecSelector.qml` - Advanced Bluetooth settings

## Waybar Alternative Components

| DMS Component | Waybar Equivalent | Configuration |
|---------------|-------------------|---------------|
| AudioSliderRow | `pulseaudio` module | Built-in |
| BrightnessSliderRow | `backlight` module | Built-in |
| BluetoothPill | `bluetooth` module | Built-in |
| NetworkDetail | `network` module | Built-in |
| BatteryPill | `battery` module | Built-in |
| Night Mode Toggle | `custom` module | Script-based |
| Dark Mode Toggle | `custom` module | Script-based |

See `docs/CONTROL_CENTER_WAYBAR_INTEGRATION.md` for complete Waybar setup guide.
