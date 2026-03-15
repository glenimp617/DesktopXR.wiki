# DesktopXR Documentation

Welcome to the DesktopXR documentation.

DesktopXR is an OpenXR API layer that provides a desktop overlay in VR.
DesktopXR is fully configured through a simple `.ini` file.

This guide explains how to configure DesktopXR.

---

## Quick Start

### Step 1 — Open the config folder

Press:

Win + R

Then paste:

%appdata%\DesktopXR

Press Enter.

This opens the DesktopXR configuration directory.

---

### Step 2 — Edit the configuration file

Open:

desktopxr.ini

with Notepad or any text editor.

After saving changes, restart your OpenXR application for them to take effect.

If the file does not exist yet, DesktopXR will create it automatically on first launch.

---

## Example configuration

The file looks like this:

```
[DesktopXR]
toggle_key=F1
toggle_binding=F2
binding_default=world
toggle_monitor=F10
start_visible=0
quality=low
resolution=
size=80
distance=3
monitor=0
transparency=0
frametime_log=0
hud_enabled=1 < v1.5.0+
toggle_hud=F7 < v1.5.0+
```

---

## Settings Reference

### toggle_key

Key used to show or hide the desktop overlay.

Default: F1

Example:

```
toggle_key=F8
```

---

### toggle_binding

Key used to switch the desktop binding mode while running.

This swaps between world and head mode on the fly.

Default: F2

Example:

```
toggle_binding=F3
```

---

### binding_default

Sets the binding mode DesktopXR uses at startup.

Valid values:

world — desktop stays fixed in VR space  
head — desktop follows the headset

Default: world

Example:

```
binding_default=head
```

---

### toggle_monitor

Key used to switch to a different monitor while running.

Default: F10

Example:

```
toggle_monitor=F11
```

---

### start_visible

Controls whether the overlay is visible when the OpenXR session begins.

Values:

0 = start hidden  
1 = start visible

Default: 0

Example:

```
start_visible=1
```

---

### quality

Sets a preset render resolution for the DesktopXR overlay.

Your Windows desktop is automatically scaled to match.

Presets:

low → 1920×1080 (recommended)  
medium → 2560×1440  
high → 3840×2160

Default: low

Example:

```
quality=high
```

If `resolution` is set, it overrides this setting.

---

### resolution

Manually overrides the render resolution.

If this value is present, DesktopXR renders at the exact resolution specified and ignores the `quality` preset.

This is useful for ultrawide or custom aspect ratio displays.

Format:

```
WIDTHxHEIGHT
```

Examples:

```
resolution=3440x1440
resolution=5120x1440
resolution=2560x1080
```

Leave blank to use the `quality` preset.

---

### size

Controls overlay size as a percentage.

Default: 80

Example:

```
size=100
```

---

### distance

Distance of the overlay from the user.

Units: meters

Default: 3

Example:

```
distance=2.5
```

---

### monitor

Selects which Windows monitor is captured.

Values use zero-based indexing:

0 = primary monitor  
1 = second monitor  
etc.

Default: 0

Example:

```
monitor=1
```
---

### transparency

Sets the transparency of the desktop overlay as a percentage.

Default: 0

Example:

```
transparency=50
```

---

### frametime_log

Logs GPU Frametime.

Values use zero-based indexing:

0 = logging disabled  
1 = logging enabled

Default: 0

Example:

```
frametime_log=1
```

---

### hud_enabled

Enables or disables the heads up display.

Default: 1

Example:

```
hud_enabled=0
```

---

### toggle_hud

Key used to show or hide the heads up display.

Default: F7

Example:

```
toggle_hud=F8
```

---

## Supported Keys

DesktopXR supports standard keyboard keys:

F1–F12  
A–Z  
0–9  
Escape  
Insert / Delete  
Home / End  
PageUp / PageDown

Avoid keys already used by your VR software.

---

## Troubleshooting

If a setting does not work:

- Make sure the file is saved as `desktopxr.ini`
- Confirm the file is inside `%appdata%\DesktopXR`
- Restart your VR application
- Reboot if necessary

- Logging can be found inside `%temp%\DesktopXR`

If problems continue, report an issue on GitHub.

---

## Reset to Default

Delete the configuration file:

%appdata%\DesktopXR\desktopxr.ini

DesktopXR will recreate it with default settings on next launch.