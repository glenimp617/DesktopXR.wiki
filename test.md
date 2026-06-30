# DesktopXR

DesktopXR is an OpenXR API layer that provides a configurable desktop overlay, heads up display, image adjustment, FOV culling, FocusCore / Fixed Foveated Rendering, web overlays, and external HUD data support for VR.

---

## Configuration Methods

DesktopXR settings can be changed in two ways:

| Method | Recommended for |
|---|---|
| **DesktopXR Configurator** | Normal setup and day-to-day changes |
| **Manual `.ini` editing** | Advanced settings, troubleshooting, or settings not exposed in the GUI |

The Configurator is the recommended method for most users.

Manual `.ini` editing is still supported for advanced users.

---

## Configuration Files

DesktopXR uses two configuration files.

Both are stored in:

```text
%appdata%\DesktopXR
```

| File | Purpose |
|---|---|
| `DesktopXR.ini` | Main DesktopXR/OpenXR settings, desktop overlay, keybinds, FOV, FocusCore / FFR, VisionCore, HUD, web overlay positions, benchmarking, and misc settings |
| `DesktopXR-DataBridge.ini` | DataBridge settings for external HUD data, OBS, YouTube Live, Discord, web overlay URLs/FPS, and Audio Switch |

---

## Recommended Setup

For most users:

1. Open **DesktopXR Configurator**.
2. Adjust the required settings.
3. Click **Save**.
4. Restart the relevant component if required.

Some advanced settings are not exposed in the GUI. These can be changed by editing the `.ini` files directly.

---

## Wiki Pages

| Page | Use this page for |
|---|---|
| **DesktopXR Configurator** | How to use the GUI app |
| **DesktopXR.ini Reference** | Advanced reference for the main DesktopXR settings file |
| **DesktopXR-DataBridge.ini Reference** | Advanced reference for DataBridge, OBS, YouTube, Discord, WebOverlays, and Audio Switch |

---

## Apply / Restart Guide

Different settings apply at different times.

| Change type | Usually requires |
|---|---|
| Desktop overlay transparency, position, size, and VisionCore value changes | Save in Configurator or `.ini`; may apply during an active VR session |
| FOV culling changes | Save, then re-enter VR |
| FocusCore / FFR enable or disable | Save, then re-enter VR |
| FocusCore / FFR value changes | May apply during VR if FocusCore / FFR was already enabled before entering VR |
| DesktopXR keybind changes | Restart the DesktopXR/OpenXR session |
| DataBridge settings | Restart DataBridge |
| Web overlay URL/FPS changes | Restart DataBridge |
| Audio Switch hotkey changes | Restart DataBridge |

---

## Resetting Configuration

To reset the main DesktopXR settings, delete:

```text
%appdata%\DesktopXR\DesktopXR.ini
```

To reset DataBridge settings, delete:

```text
%appdata%\DesktopXR\DesktopXR-DataBridge.ini
```

The files will be recreated with default settings the next time the relevant application launches.