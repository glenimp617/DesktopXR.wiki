# What is Foveated Rendering?

Foveated rendering is a technique that improves GPU performance by rendering different areas of the image at different quality levels. In VR, this usually means keeping the center of the view sharp, using medium quality around the outer area, and lowering quality further at the edges where it is less noticeable.

In DesktopXR, these regions are fully configurable, including both their size and texture quality.
# Performance

DesktopXR’s foveated rendering uses Variable Rate Shading (VRS), a technology that improves performance in games that are primarily shader-bound. Depending on the game, you can typically expect performance gains of around 10–35%.

# Which games are supported?

Some games also use shaders that are not compatible with Variable Rate Shading (VRS), which can cause affected elements to flicker, become semi-transparent, or disappear entirely. DesktopXR identifies these shaders and automatically excludes them from VRS.

# Does eye tracking work in all headsets?

Eye tracking is supported on all headsets that support `XR_EXT_eye_gaze_interaction`.

Steam Frame owners - Open SteamVR Settings, then head to 'Steam Link' and toggle on 'Share eye tracking data to other apps on this PC'.