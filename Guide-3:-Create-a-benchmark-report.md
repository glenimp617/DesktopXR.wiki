<h1 style="color: #FF0000;"><b>Note: A/B mode does not work with fc_vc_enabled=1/2</b></color></h1>

## 1. DesktopXR Configurator - Toggle start/stop benchmarking

1. Open the DesktopXR Configurator application.
2. Select `DesktopXR.ini`.
3. Assign a toggle key by Right-clicking the button within the Benchmarking section.
4. If you wish to compare FocusCore performance select the `FFR A/B Comparison`
5. Click `Save`.

<p align="center">
<a href="https://raw.githubusercontent.com/glenimp617/DesktopXR/main/images/guides-bench1.png">
 <img src="https://raw.githubusercontent.com/glenimp617/DesktopXR/main/images/guides-bench1.png" width="400">
</a>
</p>

## 2. Inside VR - Benchmarking

To begin capturing benchmarking data, press the key configured in Step 1. A visual indicator will appear inside VR at the top centre of the display.

If `FFR A/B Comparison` is enabled, DesktopXR will cycle FFR on and off every five seconds by default. This interval can be changed manually by editing the `benchmark_ffr_ab_seconds=` setting in the `DesktopXR.ini` settings file.

For a meaningful comparison, either remain stationary for around one minute, or capture a longer gameplay session so the results are averaged evenly across both FFR on and FFR off states.

<p align="center">
<a href="https://raw.githubusercontent.com/glenimp617/DesktopXR/main/images/guides-bench2.png">
 <img src="https://raw.githubusercontent.com/glenimp617/DesktopXR/main/images/guides-bench2.png" width="600">
</a>
</p>

## 3. Viewing the report

Benchmark reports are saved to `%appdata%\DesktopXR\reports`.

Open the `.htm` file to view the benchmark report.

<p align="center">
<a href="https://raw.githubusercontent.com/glenimp617/DesktopXR/main/images/guides-bench3.png">
 <img src="https://raw.githubusercontent.com/glenimp617/DesktopXR/main/images/guides-bench3.png" width="600">
</a>
</p>