# What is FocusCore Gen2?

FocusCore Gen2 is DesktopXR's next-generation foveated rendering technology, encompassing three rendering methods designed to improve VR performance:

- **Variable Rate Shading (VRS)**
- **QuadViews**
- **QuadBoost**

Foveated rendering is a technique that improves GPU performance by rendering different areas of the image at different quality levels. In VR, this typically means maintaining a sharp central view while progressively reducing rendering quality towards the outer edges, where it is less noticeable.

In DesktopXR, these regions are fully configurable, including both their size and rendering quality.

# Variable Rate Shading (VRS)

FocusCore Gen2 now applies VRS to all games by default, removing the requirement for individual game profiles.

Per-game profiles remain supported, allowing DesktopXR to address game-specific rendering and shader compatibility issues where necessary.

VRS supports:

- **DirectX 11:** NVIDIA graphics cards with VRS support.
- **DirectX 12:** All graphics card manufacturers with compatible VRS hardware.

# QuadViews

QuadViews uses four separate rendering views, two for each eye, allowing the central region to be rendered at a higher resolution than the surrounding peripheral region.

QuadViews requires native support within the game.

# QuadBoost

QuadBoost is DesktopXR's new foveated rendering technology, extending the capabilities of FocusCore Gen2 through dedicated per-game rendering engines.

Unlike QuadViews, which requires native game support, QuadBoost requires a compatible DesktopXR per-game engine.

# Compatibility

| Rendering Technology | Game Requirements | GPU Requirements |
| :--- | :--- | :--- |
| VRS (DirectX 11) | No native game support required | Compatible NVIDIA GPU |
| VRS (DirectX 12) | No native game support required | Any VRS-compatible GPU |
| QuadViews | Native game support | Game-dependent |
| QuadBoost | DesktopXR per-game engine | Engine-dependent |

# Performance

Variable Rate Shading (VRS) improves performance in games that are primarily shader-bound. Depending on the game, you can typically expect performance gains of around 10–35%.

Performance improvements vary depending on the rendering technology, hardware, game engine and selected foveated rendering settings.

# Does eye tracking work in all headsets?

Eye tracking is supported on all headsets that support `XR_EXT_eye_gaze_interaction`.

**Steam Frame owners:** Open SteamVR Settings, navigate to 'Steam Link' and enable 'Share eye tracking data to other apps on this PC'.