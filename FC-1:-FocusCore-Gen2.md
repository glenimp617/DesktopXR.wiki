# What is FocusCore Gen2?

FocusCore Gen2 is DesktopXR's next-generation foveated rendering technology, encompassing two rendering technologies designed to improve VR performance:

- **Variable Rate Shading (VRS)**
- **QuadBoost**

Foveated rendering is a technique that improves GPU performance by rendering different areas of the image at different quality levels. In VR, this typically means maintaining a sharp central view while reducing rendering quality towards the outer edges, where it is less noticeable.

In DesktopXR, these regions are fully configurable, including both their size and rendering quality.

# Variable Rate Shading (VRS)

FocusCore Gen2 now applies VRS to all games by default, removing the requirement for individual game profiles.

Per-game profiles remain supported, allowing DesktopXR to address game-specific rendering and shader compatibility issues where necessary.

VRS supports:

- **DirectX 11:** NVIDIA graphics cards with VRS support.
- **DirectX 12:** All graphics card manufacturers with compatible VRS hardware.

# QuadBoost

QuadBoost encompasses both native QuadViews support and DesktopXR's own engine-specific profiles, enabling QuadViews in compatible games that do not natively support the technology.

QuadViews uses four separate rendering views, two for each eye, allowing the central region to be rendered at a higher resolution than the surrounding peripheral region.

QuadBoost supports two implementations:

- **Native QuadViews:** For games with built-in QuadViews support.
- **DesktopXR Engine Profiles:** Enables QuadViews in compatible games without native QuadViews support through dedicated engine-specific profiles.

Both implementations are managed through QuadBoost as part of FocusCore Gen2.

# Compatibility

| Rendering Technology | Game Requirements | GPU Requirements |
| :--- | :--- | :--- |
| VRS (DirectX 11) | No native game support required | Compatible NVIDIA GPU |
| VRS (DirectX 12) | No native game support required | Any VRS-compatible GPU |
| QuadBoost (Native QuadViews) | Native QuadViews support | Game-dependent |
| QuadBoost (DesktopXR Engine Profiles) | Compatible DesktopXR engine profile | Engine-dependent |

# Performance

Variable Rate Shading (VRS) improves performance in games that are primarily shader-bound. Depending on the game, you can typically expect performance gains of around 10–35%.

Performance improvements vary depending on the rendering technology, hardware, game engine and selected foveated rendering settings.

# Does eye tracking work in all headsets?

Eye tracking is supported on all headsets that support `XR_EXT_eye_gaze_interaction`.

**Steam Frame owners:** Open SteamVR Settings, navigate to 'Steam Link' and enable 'Share eye tracking data to other apps on this PC'.