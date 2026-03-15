# DesktopXR DataBridge Documentation

Requires DesktopXR v1.5.0 and above.

Welcome to the DataBridge documentation.

DesktopXR DataBridge is an application used to send data into the DesktopXR heads up display.
DataBridge is fully configured through a simple `.ini` file.

This guide explains how to configure the DesktopXR DataBridge.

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

DesktopXR-DataBridge.ini

with Notepad or any text editor.

After saving changes, restart your OpenXR application for them to take effect.

If the file does not exist yet, DesktopXR will create it automatically on first launch.

---

## Example configuration

The file looks like this:

```
[DataBridge]
enabled=1
refresh_rate_hz=4
middle_tiles=GPU,CPU,RAM,OBS,YT,MIC

[OBS]
enabled=1
host=127.0.0.1
port=4455
password=xxxxxxxxxxxxxxxx

[YT]
enabled=1
apikey=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
videourl=https://youtube.com/live/xxxxxxxxxx
polling=10
livechat=1
```

---

## Settings Reference


## Settings Reference

### toggle_key

Key used to show or hide the desktop overlay.

Default: F1

Example:

```
toggle_key=F8
```