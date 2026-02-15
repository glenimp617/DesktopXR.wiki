# DesktopXR Documentation

Welcome to the DesktopXR documentation.

DesktopXR is an OpenXR API layer that provides a desktop overlay in VR.
This guide explains how to configure the overlay toggle key.

---

## Changing the Toggle Key

By default, the overlay toggle key is:

F1

You can change this by editing the DesktopXR configuration file.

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

The file looks like this:

[DesktopXR]
toggle_key=F1

---

### Step 3 — Change the key

Replace `F1` with your desired key.

Example:

toggle_key=F8

Save the file.

---

### Step 4 — Restart your VR application

Close and reopen any running OpenXR applications
for the change to take effect.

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

If the toggle key does not work:

- Make sure the file is saved as `desktopxr.ini`
- Confirm the file is inside `%appdata%\DesktopXR`
- Restart your VR application
- Reboot if necessary

If problems continue, report an issue on GitHub.

---

## Reset to Default

Delete the configuration file:

%appdata%\DesktopXR\desktopxr.ini

DesktopXR will recreate it with default settings on next launch.
