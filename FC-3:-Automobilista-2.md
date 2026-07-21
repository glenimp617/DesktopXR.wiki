No specific in-game settings are required. Automobilista 2 works with FocusCore across all graphics modes, including MSAA 2x, 4x, 8x and no MSAA. FocusCore automatically identifies shaders that are incompatible with Variable Rate Shading (VRS) and excludes them from VRS processing.

<table>
  <tr>
    <td colspan="2" align="center">
      <strong>FocusCoreAI</strong>
    </td>
  </tr>
  <tr>
    <td align="center">
      <a href="https://raw.githubusercontent.com/glenimp617/DesktopXR/main/images/fc-ams1.jpg">
        <img src="https://raw.githubusercontent.com/glenimp617/DesktopXR/main/images/fc-ams1.jpg" width="400">
      </a>
      <br>
      <em>Regular VRS</em>
    </td>
    <td align="center">
      <a href="https://raw.githubusercontent.com/glenimp617/DesktopXR/main/images/fc-ams2.jpg">
        <img src="https://raw.githubusercontent.com/glenimp617/DesktopXR/main/images/fc-ams2.jpg" width="400">
      </a>
      <br>
      <em>FocusCoreAI VRS</em>
    </td>
  </tr>
</table>

## Performance and Benchmarking

Benchmark results vary depending on the track, car type, weather conditions, number of cars, graphics and post-processing settings, FOV cropping, render resolution, and MSAA mode.

<a href="https://raw.githubusercontent.com/glenimp617/DesktopXR/main/images/bench-ams2-msaa2.png">
  <img
    src="https://raw.githubusercontent.com/glenimp617/DesktopXR/main/images/bench-ams2-msaa2.png"
    alt="A/B benchmark comparison"
    width="58%"
    align="right">
</a>

| Setting | Value |
|---|---|
| **Headset** | Pimax Crystal Light |
| **Resolution** | 100% |
| **FOV Crop** | No |
| **Anti-Aliasing** | MSAA 2x |
| **Graphics** | High |
| **Post-Processing** | All |
| **Track** | Donington National |
| **Weather** | Light Cloud |
| **Cars** | 20 |

<br clear="all">




<style>
  .benchmark-layout {
    display: flex;
    align-items: flex-start;
    gap: 12px;
    width: 100%;
  }

  .benchmark-settings {
    flex: 0 0 40%;
    min-width: 0;
    border-collapse: collapse;
  }

  .benchmark-settings th,
  .benchmark-settings td {
    padding: 6px 8px;
    border: 1px solid #d0d7de;
    text-align: left;
  }

  .benchmark-image {
    flex: 1 1 60%;
    min-width: 0;
  }

  .benchmark-image img {
    display: block;
    width: 100%;
    height: auto;
  }

  @media (max-width: 600px) {
    .benchmark-layout {
      gap: 6px;
    }

    .benchmark-settings {
      flex-basis: 46%;
      font-size: 11px;
    }

    .benchmark-settings th,
    .benchmark-settings td {
      padding: 3px 4px;
    }

    .benchmark-image {
      flex-basis: 54%;
    }
  }
</style>

<div class="benchmark-layout">

  <table class="benchmark-settings">
    <thead>
      <tr>
        <th>Setting</th>
        <th>Value</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><strong>Headset</strong></td>
        <td>Pimax Crystal Light</td>
      </tr>
      <tr>
        <td><strong>Resolution</strong></td>
        <td>100%</td>
      </tr>
      <tr>
        <td><strong>FOV Crop</strong></td>
        <td>No</td>
      </tr>
      <tr>
        <td><strong>Anti-Aliasing</strong></td>
        <td>MSAA 2x</td>
      </tr>
      <tr>
        <td><strong>Graphics</strong></td>
        <td>High</td>
      </tr>
      <tr>
        <td><strong>Post-Processing</strong></td>
        <td>All</td>
      </tr>
      <tr>
        <td><strong>Track</strong></td>
        <td>Donington National</td>
      </tr>
      <tr>
        <td><strong>Weather</strong></td>
        <td>Light Cloud</td>
      </tr>
      <tr>
        <td><strong>Cars</strong></td>
        <td>20</td>
      </tr>
    </tbody>
  </table>

  <div class="benchmark-image">
    <a href="https://raw.githubusercontent.com/glenimp617/DesktopXR/main/images/bench-ams2-msaa2.png">
      <img
        src="https://raw.githubusercontent.com/glenimp617/DesktopXR/main/images/bench-ams2-msaa2.png"
        alt="A/B benchmark comparison">
    </a>
  </div>

</div>