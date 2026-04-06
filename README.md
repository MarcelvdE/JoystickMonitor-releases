# JoystickMonitor

A live input visualizer for the **Thrustmaster T.16000M FCS** dual joystick setup on Windows.  
Built specifically for Star Citizen pilots running two T.16000M sticks.

![Platform](https://img.shields.io/badge/platform-Windows-blue)
![Framework](https://img.shields.io/badge/.NET-8.0-purple)
![License](https://img.shields.io/badge/license-MIT-green)

---

## What it does

### Live input display
- Shows both joysticks side by side in real time (~50 Hz polling)
- **Stick X/Y** — dot moves inside a circle as you move the stick
- **Twist (Z)** — fill bar showing rotation percentage
- **Slider** — fill bar showing throttle position
- **HAT switch** — 8-way directional display, highlights the active direction
- **16 buttons** — light up red when pressed

### Accurate T.16000M layout
- Grip buttons (T1–T4) arranged around the stick display to match the physical layout
- Base buttons split into left/right groups (2×3 grid each) matching the actual base plate
- Right stick layout is mirrored to reflect its real-world orientation

### Star Citizen profile import
Load your Star Citizen keybinding file and every button shows its **assigned function name** instead of a generic label like B11.

Supports both file types:
- **Exported layouts** — `layout_*_exported.xml` from `Controls\Mappings\`
- **Active profile** — `actionmaps.xml` from `Profiles\default\`

Hover any button to see the full action name and button ID in a tooltip.

### Smart profile loading
- **From SC** button — auto-detects your Star Citizen install and opens the file picker directly in the right folder
- **Load Profile** button — browse for any Star Citizen XML file manually
- Last loaded profile is saved automatically and reloaded on next launch
- **Clear** removes the profile and resets all labels

---

## Supported Star Citizen install paths (auto-detected)

```
C:\Program Files\Roberts Space Industries\StarCitizen\LIVE\
D:\Games\StarCitizen\LIVE\
E:\Games\StarCitizen\LIVE\
```

If your install is elsewhere, the app will ask you to locate the folder once and remember it.

---

## Requirements

**To run the pre-built exe:** nothing — .NET 8 is bundled in.

**To build from source:**
- Windows 10/11
- .NET 8 SDK
- Visual Studio 2022 (or `dotnet build` from the command line)

---

## Build from source

```bash
git clone https://github.com/yourname/JoystickMonitor
cd JoystickMonitor
dotnet build
```

To publish a standalone single-file exe:

```bash
dotnet publish -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true -o bin/publish
```

---

## Settings

Saved automatically to `%APPDATA%\JoystickMonitor\settings.json`:

| Key | Description |
|-----|-------------|
| `LastProfilePath` | Path to the last loaded SC XML file |
| `ScMappingsFolder` | Path to your SC bindings folder |

Delete this file to reset all saved paths.

---

## Tech stack

- **WPF / .NET 8** — UI
- **SharpDX.DirectInput** — joystick input reading
- **System.Xml.Linq** — Star Citizen XML parsing

---

## License

MIT — free to use, share, and modify.
