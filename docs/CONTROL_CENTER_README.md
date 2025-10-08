# Control Center Documentation Index

This directory contains comprehensive documentation about DankMaterialShell's Control Center (Action Center) widget system.

## 📚 Documentation Files

### 1. **CONTROL_CENTER_WAYBAR_INTEGRATION.md** (Main Guide)
**Start here!** Complete guide covering:
- What the Control Center is
- Full architecture overview
- Complete file list (~60 files)
- How it works internally
- **Step-by-step Waybar integration guide**
  - Native Waybar modules approach (recommended)
  - DMS IPC integration
  - Custom control panel scripts
  - Alternative solutions (eww, ags, nwg-panel)

**Key Takeaway**: Direct porting from QML to Waybar isn't possible, but the guide provides multiple practical workarounds.

### 2. **CONTROL_CENTER_ARCHITECTURE.txt** (Visual Diagram)
ASCII diagram showing:
- Complete component hierarchy
- Data flow between layers
- Widget width system
- Key architectural patterns
- Service property bindings

**Use this**: To understand how components interact and data flows through the system.

### 3. **CONTROL_CENTER_QUICK_REFERENCE.md** (Lookup Tables)
Quick reference tables for:
- Feature-to-file mapping (WiFi → which files)
- Widget type mapping (IDs to components)
- Service property reference (API documentation)
- System requirements per feature
- Waybar alternative components

**Use this**: When you need to find which file handles a specific feature.

## 🚀 Quick Start

### Understanding the Control Center

```
User clicks → ControlCenterButton → ControlCenterPopout opens
              (DankBar widget)       (Main popout window)
                                            ↓
                                     DragDropGrid renders widgets
                                            ↓
                                     Widgets bind to Services
                                            ↓
                                     Services control system
```

### Key Files by Purpose

| Purpose | Files |
|---------|-------|
| **Entry Point** | `Modules/DankBar/Widgets/ControlCenterButton.qml` |
| **Main Window** | `Modules/ControlCenter/ControlCenterPopout.qml` |
| **Widget System** | `Modules/ControlCenter/Components/DragDropGrid.qml` |
| **Configuration** | `Modules/ControlCenter/Models/WidgetModel.qml` |
| **All Widgets** | `Modules/ControlCenter/Widgets/*.qml` (16 files) |
| **All Services** | `Services/*.qml` (AudioService, NetworkManagerService, etc.) |
| **Theme/Styling** | `Common/Theme.qml` |

### Files Needed for Waybar Integration

**Answer**: None directly! Waybar uses GTK, not QML. See the integration guide for alternatives.

Instead, use:
1. Waybar's built-in modules (pulseaudio, network, bluetooth, backlight, battery)
2. Custom scripts for night/dark mode
3. Rofi/wofi menu for unified control panel
4. DMS IPC commands if running both systems

## 📋 Control Center Features

The Control Center provides these controls:

| Feature | Default Included | Requires Hardware/Tool |
|---------|-----------------|------------------------|
| Volume Slider | ✅ Yes | PulseAudio/PipeWire |
| Brightness Slider | ✅ Yes | `brightnessctl` or `light` |
| WiFi/Network | ✅ Yes | NetworkManager |
| Bluetooth | ✅ Yes | BlueZ |
| Audio Output | ✅ Yes | PulseAudio/PipeWire |
| Audio Input | ✅ Yes | PulseAudio/PipeWire |
| Night Mode | ✅ Yes | `gammastep` or `wlsunset` |
| Dark Mode | ✅ Yes | Built-in |
| Battery | ❌ No | Laptop battery |
| Microphone Volume | ❌ No | Microphone hardware |
| Do Not Disturb | ❌ No | Built-in |
| Keep Awake | ❌ No | Built-in |
| Disk Usage | ❌ No | `dgop` tool |
| Color Picker | ❌ No | Built-in |
| VPN | ❌ No | NetworkManager VPN |

## 🛠️ For Developers

### Want to Understand the Code?

1. Read `CONTROL_CENTER_ARCHITECTURE.txt` - Visual overview
2. Read `CONTROL_CENTER_WAYBAR_INTEGRATION.md` - Detailed architecture section
3. Look at `CONTROL_CENTER_QUICK_REFERENCE.md` - Service API reference
4. Browse the actual source files in `Modules/ControlCenter/`

### Want to Add a New Widget?

See the main repository's `CLAUDE.md` file, section "Adding New Modules" for patterns.

Key steps:
1. Add widget definition to `Models/WidgetModel.qml`
2. Create widget component in `Widgets/`
3. Add case to `DragDropGrid.qml` component loader
4. Create service if needed in `Services/`
5. Optionally create detail view in `Details/`

### Want to Port to Another Framework?

**GTK/Waybar**: Use native modules + scripts (see integration guide)
**eww**: Port QML widgets to Yuck/Scheme (more feasible than Waybar)
**ags**: Port to TypeScript/GTK (most similar to Quickshell)
**QML/Quickshell**: Direct code reuse possible (same framework!)

## 🔍 Finding Specific Information

| What You Want to Know | Which Document |
|----------------------|----------------|
| "Which file controls WiFi?" | CONTROL_CENTER_QUICK_REFERENCE.md → Feature-to-File Mapping |
| "How do I add this to Waybar?" | CONTROL_CENTER_WAYBAR_INTEGRATION.md → Waybar Integration Guide |
| "How does the widget system work?" | CONTROL_CENTER_ARCHITECTURE.txt → Architecture Diagram |
| "What properties does AudioService expose?" | CONTROL_CENTER_QUICK_REFERENCE.md → Service Property Reference |
| "What files do I need?" | CONTROL_CENTER_WAYBAR_INTEGRATION.md → Complete File List |
| "How do widgets talk to services?" | CONTROL_CENTER_ARCHITECTURE.txt → Data Flow section |
| "Can I use this with Waybar?" | CONTROL_CENTER_WAYBAR_INTEGRATION.md → Important Limitation section |

## ⚠️ Important Notes

1. **QML vs GTK Incompatibility**: DankMaterialShell uses Quickshell (QML framework). Waybar uses GTK. They are fundamentally incompatible. You cannot directly use these QML files in Waybar.

2. **~60 Files Total**: The Control Center is not a single file but a complete subsystem spanning:
   - 11 service files
   - 40+ module/component files
   - 9 common/shared files

3. **Deep Integration**: The Control Center is tightly integrated with:
   - Quickshell framework
   - Material Design 3 theming
   - Qt property binding system
   - QML component model

4. **Best Approach for Waybar**: Use Waybar's native modules (see integration guide for complete config examples).

## 📖 Additional Resources

- **Main README.md**: Repository overview and setup
- **CLAUDE.md**: Development patterns and conventions
- **docs/IPC.md**: IPC command reference (useful for scripting)
- **PLUGINS/README.md**: Plugin system documentation

## 🎯 Common Questions

**Q: Can I copy these files to Waybar?**
A: No, Waybar uses GTK/CSS, not QML. See the integration guide for alternatives.

**Q: Which single file is the "control center"?**
A: It's not one file—it's a system of ~60 files working together.

**Q: What's the easiest way to get this in Waybar?**
A: Use Waybar's built-in modules (pulseaudio, network, bluetooth, etc.) and add custom scripts for night/dark mode. See integration guide section "Option 1".

**Q: Can I run this alongside Waybar?**
A: Yes! If you run DankMaterialShell, you can use `dms ipc` commands from Waybar custom modules.

**Q: I want the exact same look in Waybar**
A: You'll need to recreate the Material Design 3 theme in CSS. The integration guide includes Waybar config examples as a starting point.

**Q: Is there a simpler control center for Waybar?**
A: Consider `eww` (scriptable widgets) or `ags` (GTK-based, similar to Quickshell) for easier porting.

## 📝 Summary

**For understanding DankMaterialShell's Control Center**: Read all three docs
**For Waybar integration**: Focus on CONTROL_CENTER_WAYBAR_INTEGRATION.md
**For quick lookups**: Use CONTROL_CENTER_QUICK_REFERENCE.md
**For architecture overview**: See CONTROL_CENTER_ARCHITECTURE.txt

---

**Last Updated**: 2025
**Maintainer**: DankMaterialShell project
**License**: See repository LICENSE file
