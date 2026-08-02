# What is Foveated Rendering?

Foveated rendering is a technique that improves GPU performance by rendering different areas of the image at different quality levels. In VR, this usually means keeping the center of the view sharp, using medium quality around the outer area, and lowering quality further at the edges where it is less noticeable.

In DesktopXR, these regions are fully configurable, including both their size and texture quality. DesktopXR’s foveated rendering currently supports NVIDIA graphics cards only.

# How does it work in DesktopXR?

<p align="center">
<img width="1000" height="563" alt="FocusCore-1000" src="https://github.com/user-attachments/assets/3201f8ec-466a-4e32-80c2-69e5ac99e8b1" />
</p>

# Performance

DesktopXR’s foveated rendering uses Variable Rate Shading (VRS), a technology that improves performance in games that are primarily shader-bound. Depending on the game, you can typically expect performance gains of around 5–15%.

# Which games are supported?

DesktopXR requires a game-specific profile in order to apply foveated rendering correctly.

This is because every game renders differently, and a generic profile cannot reliably support every title. Without a game-specific profile, foveated rendering may be applied incorrectly, for example, to menus, loading screens, HUD elements, or only one eye.

Some games also use shaders that are not compatible with Variable Rate Shading (VRS), which can cause affected elements to flicker, become semi-transparent, or disappear entirely. DesktopXR identifies these shaders and automatically excludes them from VRS.

When a supported game profile is available, DesktopXR applies it automatically. If no suitable profile is available, or DesktopXR determines that the game is unsuitable, foveated rendering will not be enabled.


**Games with native support**
| --- |
| Assetto Corsa Evo v0.8.1 DX12 |
| DCS DX11 (Varjo Quad Views only) |
| iRacing DX11 |
| Microsoft Flight Simulator 2024 DX12 |

**FocusCore Profiled Games**
| --- |
| Assetto Corsa Evo v0.8 DX12 |
| Automobilista 2 DX11 |
| DCS DX11 (FocusCore Quad Views only) |
| Le Mans Ultimate v1.4 DX11 |
| Microsoft Flight Simulator 2020 DX12 |
| Microsoft Flight Simulator 2024 DX12 |

# How can I request a new profile?

Request a game profile here https://forms.gle/7qGT6UJumPBb6Arb7

Creating a profile for a specific game can be time-consuming because every game presents its VR rendering pipeline differently. A profile needs to identify which render targets are safe to use for foveated rendering and distinguish the main in-game view from loading screens, menus, HUD elements, mirrors, overlays, and final compositor or presentation targets.

This can also change depending on graphics settings. For example, enabling or disabling MSAA may alter the render target layout, sample count, resolve path, or the way the left and right eye views are stored. Some games combine both eyes into a single shared texture, while others keep the left and right eye views in separate textures or texture arrays.

Shader behaviour also has to be considered. Some shader passes do not behave correctly when Variable Rate Shading is applied to them. In certain cases, applying VRS to the wrong shader can cause visible flickering, missing effects, broken reflections, unstable HUD elements, or shaders disappearing completely. For this reason, a profile may need to exclude specific shader passes even when the surrounding render target appears to be part of the main game view.

Because of these differences, it is not practical to create dedicated profiles for every game. I will prioritise support for the most popular sim racing and flight simulator titles. If a particular game is heavily requested by the community, I will consider creating a dedicated profile for it.

# Does eye tracking work in all headsets?

Eye tracking was developed and tested on a Meta Quest Pro using Virtual Desktop VDXR. The app also supports the PlayStation VR2 when used with PSVR2Toolkit through its dedicated IPC eye-tracking path. Compatibility with other headsets and runtimes may be possible where `XR_EXT_eye_gaze_interaction` is supported, but has not yet been verified.

| Headset | Verified |
| --- | --- |
| Bigscreen Beyond 2e | Yes |
| Meta Quest Pro | Yes |
| Pimax Crystal OG | - |
| Pimax Crystal Super QLED | Yes |
| Pimax Crystal Super OLED | Yes |
| Pimax Dream Air | Yes |
| Pimax Dream Air SE | - |
| PSVR2 | Yes |
| Steam Frame | - |
| Varjo Aero | - |