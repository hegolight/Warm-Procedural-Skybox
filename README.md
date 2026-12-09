# Warm Procedural Skybox

![Unity](https://img.shields.io/badge/Unity-6000.0%2B-black?logo=unity)
![Render Pipeline](https://img.shields.io/badge/Render%20Pipeline-URP-blue)
![License](https://img.shields.io/badge/License-MIT-green)

**Warm Procedural Skybox** is a lightweight, stylized procedural gradient skybox shader and 24-hour day-night cycle system built natively for **Unity 6 (Universal Render Pipeline)**.

It requires **zero external textures or cubemaps**—the sky gradient, sun disc, atmospheric halo, twinkling night stars, and 5-octave procedural FBM clouds are generated mathematically in real time, while automatically synchronizing scene lighting, ambient colors, and fog across the entire day.

---

## Table of Contents

- [Features](#features)
- [Package Structure](#package-structure)
- [Quick Start](#quick-start)
- [How It Works Under the Hood](#how-it-works-under-the-hood)
- [Inspector Settings & Customization](#inspector-settings--customization)
- [Code Architecture Breakdown](#code-architecture-breakdown)
- [Scripting API & Examples](#scripting-api--examples)
- [Performance & Tips](#performance--tips)
- [License](#license)

---

## Features

- **6-Phase Atmospheric Color Palette:** Smoothly interpolates sky, horizon, ground, ambient light, and fog colors through:
  - **06:00** — Golden Yellow Dawn
  - **12:00** — Warm Bright Day
  - **17:30** — Soft Pink Dusk
  - **19:30** — Rich Orange Sunset
  - **21:30** — Deep Blue Evening
  - **00:00** — Starry Midnight
- **24-Hour Time Progression:** Starts at **06:00** by default with a **5-minute** real-time duration per full 24-hour cycle (fully customizable in the Inspector).
- **Procedural 5-Octave FBM Clouds:** Self-contained Fractional Brownian Motion noise projected onto a virtual sky dome with sun backlit *silver lining* scattering.
- **Full Editor Preview (`[ExecuteAlways]`):** Scrub the time slider in Edit Mode to preview any time of day immediately without entering Play Mode.
- **Synchronized Scene Lighting:** Automatically rotates the main `Directional Light` (Sun) and updates `RenderSettings` (Trilight Ambient + Exponential Squared Fog).

---

## Package Structure

```text
DynamicWarmSkybox/
├── Materials/
│   └── M_DynamicWarmSkybox.mat         # Pre-configured URP Skybox material
├── Scripts/
│   └── DayNightCycleController.cs      # 24h time controller & lighting/shader sync
├── Shaders/
│   └── URP_DynamicGradientSkybox.shader # Custom URP procedural skybox shader
└── README.md
```

---

## Quick Start

1. **Import the Package:** Copy the `DynamicWarmSkybox` folder into your Unity 6 URP project's `Assets/` directory.
2. **Assign the Skybox Material:**
   - Open **Window → Rendering → Lighting**.
   - Go to the **Environment** tab.
   - Drag `M_DynamicWarmSkybox` (from `Materials/`) into the **Skybox Material** slot.
3. **Create the Controller Object:**
   - In the **Hierarchy**, right-click and choose **Create Empty**, then rename it to `DayNightController`.
   - Click **Add Component** and attach `DayNightCycleController`.
4. **Link Scene References:**
   - Drag your scene's main **Directional Light** into the **Sun Light** field.
   - Drag `M_DynamicWarmSkybox` into the **Skybox Material** field.
5. **Test in Editor or Play Mode:**
   - Drag the **Time Of Day** slider (`0` to `24`) in the Inspector to preview lighting transitions live.
   - Press **Play** to watch the cycle start at `06:00` and progress over 5 real-time minutes.

---

## How It Works Under the Hood

The system consists of two synchronized layers:

1. **C# Controller (`DayNightCycleController.cs`):**
   - Tracks `timeOfDay` on a continuous `0.0 – 24.0` floating-point scale.
   - Evaluates a sorted list of `TimePhase` keyframes using smooth cosine interpolation (`Mathf.SmoothStep`) to prevent harsh color pops between phases.
   - Rotates the sun `Directional Light` around the X-axis based on the current hour (sunrise at `06:00`, zenith at `12:00`, sunset at `18:00`, nadir at `00:00`) and modulates its intensity so the light smoothly turns off at night.
   - Pushes interpolated colors and parameters directly into the skybox material via `Material.SetColor` and `Material.SetFloat`, while updating `RenderSettings.ambientSkyColor`, `ambientEquatorColor`, `ambientGroundColor`, and `fogColor`.

2. **URP Skybox Shader (`URP_DynamicGradientSkybox.shader`):**
   - Renders on the `Background` queue with `Cull Off` and `ZWrite Off`.
   - Computes a vertical sky gradient from the normalized view direction (`viewDir.y`), blending **Zenith**, **Horizon**, and **Ground** colors with adjustable curve exponents.
   - Projects view rays onto a flat horizontal cloud plane (`viewDir.xz / (viewDir.y + curvature)`) and evaluates a 5-octave **FBM (Fractional Brownian Motion)** noise function animated by `_Time.y * _CloudSpeed`.
   - Uses Unity's main light direction (`_MainLightPosition.xyz`) to draw the crisp sun disc, soft atmospheric halo, and directional rim-lighting (*silver lining*) on cloud edges.
   - Generates a procedural hash-based starfield in the upper hemisphere that fades in automatically when the sun drops below the horizon.

---

## Inspector Settings & Customization

### 1. `DayNightCycleController` Component

| Parameter | Default | Description |
| :--- | :--- | :--- |
| **Time Of Day** | `6.0` | Current hour in 24h format (`0` = 00:00, `6` = 06:00, `18.5` = 18:30). |
| **Day Duration In Minutes** | `5.0` | Real-world minutes required for a complete 24-hour cycle. Set to `0.2` for a quick 12-second test. |
| **Pause Time** | `false` | Freezes automatic time progression while still allowing manual scrubbing. |
| **Sun Light** | *Scene Light* | Reference to the primary `Directional Light` acting as the sun. |
| **Skybox Material** | `M_DynamicWarmSkybox` | Reference to the material using `URP_DynamicGradientSkybox`. |
| **Sun Azimuth** | `35.0` | Horizontal Y-axis rotation angle of the sun path across the sky. |
| **Max Sun Intensity** | `1.35` | Peak light intensity at midday. |
| **Control Fog** | `true` | Automatically enables and tints scene fog to match the horizon color. |
| **Phases** | *6 Presets* | Array of customizable time keyframes (`startHour`, sky/horizon/ground colors, sun color, ambient tint, fog color & density, star intensity). |

### 2. Customizing the Color Palette

You can reshape the entire mood of your game directly in the Inspector without touching code:
- Expand the **Phases** list on `DayNightCycleController`.
- Adjust any phase's **Sky Top Color**, **Horizon Color**, or **Sun Color**—changes appear immediately in the Scene view.
- Add new intermediate keyframes (e.g., at `08:30` or `16:00`) or adjust `Start Hour` values; the script automatically sorts keyframes chronologically.

### 3. `M_DynamicWarmSkybox` Shader Properties

| Property Group | Properties | Effect |
| :--- | :--- | :--- |
| **Sky Gradient** | `_HorizonSharpness`, `_GroundFade` | Controls how high the warm horizon glow reaches and how sharply the ground hemisphere blends in. |
| **Sun & Halo** | `_SunSize`, `_SunGlow`, `_SunHaloIntensity` | Adjusts the angular radius of the sun disc and the softness/brightness of its atmospheric bloom. |
| **Procedural Clouds** | `_CloudCoverage`, `_CloudSoftness`, `_CloudSpeed`, `_CloudScale`, `_CloudLightAbsorption` | Tunes cloud density (from clear skies to overcast), edge feathering, drift speed, pattern size, and shadow depth. |
| **Night Stars** | `_StarDensity`, `_StarTwinkleSpeed` | Controls the number of visible stars and their twinkling frequency at night. |

---

## Code Architecture Breakdown

### `DayNightCycleController.cs`

- **`OnEnable()` / `Update()`**: Marked with `[ExecuteAlways]`, ensuring `UpdateCycle()` runs both in Edit Mode (when tweaking values) and every frame in Play Mode. Advances `timeOfDay` using `Time.deltaTime` scaled by `24f / (dayDurationInMinutes * 60f)`.
- **`SortPhases()`**: Orders the `phases` list by `startHour` so interpolation always finds the correct surrounding keyframes (`currentPhase` and `nextPhase`), seamlessly wrapping from `23:59` back to `00:00`.
- **`EvaluatePhaseBlend()`**: Calculates the normalized blend factor `t` between the active phase and the upcoming phase, applying `Mathf.SmoothStep(0f, 1f, t)` for organic transitions.
- **`UpdateSunTransformAndLighting()`**: Converts `timeOfDay` into an elevation angle (`(timeOfDay - 6f) / 24f * 360f`), rotates `sunLight.transform`, and scales light intensity based on sun altitude (`sin(elevation)`).
- **`ApplyToSkyboxAndEnvironment()`**: Sends all interpolated color values to `skyboxMaterial` and updates `RenderSettings` ambient lighting and fog.

### `URP_DynamicGradientSkybox.shader`

- **`hash21()` & `valueNoise()`**: Fast, textureless pseudo-random 2D value noise generator used as the building block for clouds and stars.
- **`fbm(float2 uv)`**: Sums 5 octaves of rotated `valueNoise` (halving amplitude and doubling frequency per octave) to create detailed, fluffy cloud formations without grid artifacts.
- **`ComputeSkyGradient()`**: Blends `_GroundColor`, `_HorizonColor`, and `_SkyTopColor` along the vertical view axis.
- **`ComputeSun()`**: Uses `dot(viewDir, sunDir)` with `smoothstep` and power falloff to render the sun disc and surrounding atmospheric scattering.
- **`ComputeClouds()`**: Projects `viewDir` onto a curved sky dome plane, samples `fbm()`, applies horizon distance fade (preventing aliasing near `y = 0`), and calculates directional sun backlighting (`pow(saturate(dot(viewDir, sunDir)), 4.0)`).
- **`ComputeStars()`**: Quantizes sky dome coordinates into cells, spawns procedural star points, animates brightness with `sin(_Time.y * _StarTwinkleSpeed)`, and masks them behind clouds and daytime sky brightness.

---

## Scripting API & Examples

You can control the time of day from any gameplay script (such as sleeping in a bed, fast-traveling, or triggering weather events):

```csharp
using UnityEngine;

public class TimeEventsExample : MonoBehaviour
{
    [SerializeField] private DayNightCycleController dayNightController;

    // Jump immediately to Sunset (19:30)
    public void SetSunset()
    {
        dayNightController.timeOfDay = 19.5f;
    }

    // Speed up time during rest/sleep (1 full day in 15 seconds)
    public void StartFastForward()
    {
        dayNightController.dayDurationInMinutes = 0.25f;
    }

    // Pause or resume the day-night cycle
    public void TogglePause(bool isPaused)
    {
        dayNightController.pauseTime = isPaused;
    }
}
```

---

## Performance & Tips

- **Reflection Probes & Global Illumination:** To keep metallic and glossy objects reflecting the changing sky colors accurately, set your Reflection Probe refresh mode to **Via Scripting** or **Every Frame** (with time-slicing), or bake lighting for your primary time of day.
- **URP Post-Processing:** Pair this skybox with a URP **Volume** using subtle **Bloom** (Threshold `1.1`, Intensity `0.35`) to make the sun disc and sunset horizon glow naturally.
- **Mobile Optimization:** If targeting low-end mobile devices, you can reduce the loop count inside `fbm()` in `URP_DynamicGradientSkybox.shader` from `5` octaves to `3` octaves for even lower fragment shader cost.

---

## License

This project is released under the **MIT License**—free to use, modify, and distribute in both personal and commercial Unity projects.
