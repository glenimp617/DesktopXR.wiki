In-game foveated rendering must be disabled prior to using FocusCore. MSFS 2024 works with FocusCore across all graphics modes.

1. Open VR tab from graphics settings.
2. Turn <b>OFF</b> `Foveated Rendering`.
3. Click `Apply`.
4. Restart VR session.

DesktopXR will handle both foveated rendering and eye tracking.

## Compatible VRS Shading Rates

This game supports the following shading rates:

```ini
1x1 - Original / Native (1 shading operation per 1 pixel). Maximum visual quality, no performance gain.
2x1 - 1 shading operation shared across 2 horizontal pixels (reduces horizontal detail, keeps vertical sharp).
2x4 - 1 shading operation shared across 8 pixels (2 pixels wide by 4 pixels high).
4x4 - 1 shading operation shared across a 4x4 block of 16 pixels. Maximum performance gain, lowest visual quality (typically only used in extreme periphery or heavy motion blur).
```

The following shading rates are not fully supported across all graphics modes and may cause black lines to appear on the horizon:

```ini
1x2 - 1 shading operation shared across 2 vertical pixels (reduces vertical detail, keeps horizontal sharp).
2x2 - 1 shading operation shared across a 2x2 block of 4 pixels (halves resolution in both directions, significant performance boost).
4x2 - 1 shading operation shared across 8 pixels (4 pixels wide by 2 pixels high).
```

## Performance and Benchmarking

Benchmark results vary depending on location, weather conditions, graphics and post-processing settings, FOV cropping and render resolution.

<table width="100%">
<tr>
<th width="18%">Setting</th>
<th width="24%">Value</th>
<td rowspan="10" width="58%" valign="top">
<a href="https://raw.githubusercontent.com/glenimp617/DesktopXR/main/images/bench-msfs24-1.png"><img src="https://raw.githubusercontent.com/glenimp617/DesktopXR/main/images/bench-msfs24-1.png" alt="A/B benchmark comparison" width="100%"></a>
</td>
</tr>
<tr><td><strong>Headset</strong></td><td>Pimax Crystal Light</td></tr>
<tr><td><strong>Resolution</strong></td><td>100%</td></tr>
<tr><td><strong>FOV Crop</strong></td><td>No</td></tr>
<tr><td><strong>Anti-Aliasing</strong></td><td>TAA</td></tr>
<tr><td><strong>Global Render Quality</strong></td><td>High-end</td></tr>
<tr><td><strong>Location</strong></td><td>Orlando Int Runway</td></tr>
</table>