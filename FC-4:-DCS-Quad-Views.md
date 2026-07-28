Quad Views must be enabled prior to using FocusCore. DCS works with FocusCore across all graphics modes, including MSAA 2x, 4x and no MSAA.

1. Open VR tab from DCS settings.
2. Enable `Use Quad View`.
3. Do <b>NOT</b> enable `Track the eyes position`.
4. Click `OK`.
5. Restart VR session.

DesktopXR will handle eye tracking.

<p align="center">
<a href="https://raw.githubusercontent.com/glenimp617/DesktopXR/main/images/fc-dcs1.png">
 <img src="https://raw.githubusercontent.com/glenimp617/DesktopXR/main/images/fc-dcs1.png" width="400">
</a>
</p>

## Quad Views Render Scaling

```ini
[FocusCore]
fc_enabled=1
fc_inner_radius=80
fc_outer=2x2
```

fc_outer
| Rate | Resolution |
|---|---|
| 1x1 | 100% |
| 1x2 | 70.7% |
| 2x1 | 70.7% |
| 2x2 | 50% |
| 2x4 | 35.4% |
| 4x2 | 35.4% |
| 4x4 | 25% |

## Performance and Benchmarking

A/B benchmarking mode is disabled when using Quad Views. Perform two separate benchmarks, one with Quad Views enabled and one without for comparison.

Benchmark results vary depending on the mission, weather conditions, number of aircraft in scene, graphics and post-processing settings, FOV cropping, render resolution and MSAA mode.

<table width="100%">
<tr>
<th width="18%">Setting</th>
<th width="24%">Value</th>
<td rowspan="10" width="58%" valign="top">
<a href="https://raw.githubusercontent.com/glenimp617/DesktopXR/main/images/bench-dcs-msaa2-1.png"><img src="https://raw.githubusercontent.com/glenimp617/DesktopXR/main/images/bench-dcs-msaa2-1.png" alt="A/B benchmark comparison" width="100%"></a>
<br>
<a href="https://raw.githubusercontent.com/glenimp617/DesktopXR/main/images/bench-dcs-msaa2-2.png"><img src="https://raw.githubusercontent.com/glenimp617/DesktopXR/main/images/bench-dcs-msaa2-2.png" alt="A/B benchmark comparison" width="100%"></a>
</td>
</tr>
<tr><td><strong>Headset</strong></td><td>Pimax Crystal Light</td></tr>
<tr><td><strong>Resolution</strong></td><td>100%</td></tr>
<tr><td><strong>FOV Crop</strong></td><td>No</td></tr>
<tr><td><strong>Anti-Aliasing</strong></td><td>MSAA 2x</td></tr>
<tr><td><strong>Graphics</strong></td><td>Default</td></tr>
<tr><td><strong>Post-Processing</strong></td><td>Default</td></tr>
<tr><td><strong>Mission</strong></td><td>Free Flight at Mineralnye Vody</td></tr>
</table>
