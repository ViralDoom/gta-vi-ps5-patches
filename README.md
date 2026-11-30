# GTA VI Performance Profiles — v0.5

**English** | [Español](README.es.md)

**Ultra Performance. Performance. Balanced. Fidelity. Choose your graphics mode.**

Curated, expanded and maintained by **ViralDoom**, powered by community-developed patches.

[![Standard](https://img.shields.io/badge/Standard-50_patches-239b78)](#standard-edition) [![Experimental](https://img.shields.io/badge/Experimental-101_patches-527fc5)](#experimental-edition) ![PS5](https://img.shields.io/badge/PS5_%2F_PS5_Pro-PPSA38500-263447) ![Version](https://img.shields.io/badge/Game-01.002.001-263447)

A community-built XML collection for compatible homebrew-enabled PS5 and PS5 Pro consoles. Choose a complete profile instead of manually combining frame-rate, resolution and graphics patches. Standard keeps the menu focused; Experimental opens the full tuning and benchmark toolkit.

![Four profile families](docs/en/profile-families.svg)

> **Compatibility and testing:** FPS and resolution are targets, not verified guarantees. Standard is a curated edition, not a certification of stability. The new Pro Graphics profiles, universal resolution patches and high-resolution memory changes still require hardware validation. The collection is intended for offline story-mode testing; back up saves.

## What's new in v0.5: Ultra Performance

Ten 720p profiles: five target 60 FPS at 60 Hz and five unlock frame rates at 120 Hz (up to 120 FPS, not guaranteed). Two profiles for PS5 Base, four PS5 Pro Base Graphics and four PS5 Pro Pro Graphics. Preliminary PS5 Pro testing observed peaks of approximately **70 FPS**; averages, lows, exact configuration and repeatability are not documented. Hardware validation across all variants remains pending. Main profiles are ordered by family, Base before Pro, TAA2U before PSSR and 60 Hz before 120 Hz. Four former Experimental 720p profiles were relocated rather than duplicated.

[Historical v0.3 documentation](docs/versions/v0.3.md) · [Published v0.4 release](https://github.com/ViralDoom/gta-vi-ps5-patches/releases/tag/v0.4)

## Downloads

> **Version note:** the v0.5 release ZIP assets are the recommended distribution. The original tag was created before the unlocked XMLs were synchronized to `main`; its source archive does not contain that revision.

**[Download Standard ZIP](https://github.com/ViralDoom/gta-vi-ps5-patches/releases/download/v0.5/standard.zip)** · **[Download Experimental ZIP](https://github.com/ViralDoom/gta-vi-ps5-patches/releases/download/v0.5/experimental.zip)** · [Release notes](https://github.com/ViralDoom/gta-vi-ps5-patches/releases/tag/v0.5)

The root `PPSA38500.xml` is historical v0.3; use the versioned edition links below instead.

## Contents

- [Choose your edition](#choose-your-edition)
- [Patch categories](#patch-categories)
- [Choose a profile](#choose-a-profile)
- [Graphics presets and upscaling](#graphics-presets-and-upscaling)
- [Standard resolution comparison](#standard-resolution-comparison)
- [Experimental resolution comparison](#experimental-resolution-comparison)
- [Installation and usage](#installation-and-usage)
- [Screenshots and benchmarks](#screenshots-and-benchmarks)
- [Standard Edition — full index](#standard-edition)
- [Experimental Edition — full index](#experimental-edition)
- [Compatibility and credits](#compatibility-and-credits)

## Choose your edition

| | Standard | Experimental |
|---|---:|---:|
| Patches | 50 | 101 |
| Complete profiles | 30 | 44 |
| Categories | 6 | 15 |
| XML write entries | 674 | 1,355 |
| Benchmark profiles | — | 7 |
| Custom resolution / graphics controls | — | Included |
| 1620p–1800p heap modifications | — | Included |

Standard includes the core performance modes, visual enhancements, gameplay options and fixes. Experimental is a superset (51 additional patches), not an add-on. Install **one** edition only. Both use the filename `PPSA38500.xml`.

- [Standard XML](editions/standard/PPSA38500.xml)
- [Experimental XML](editions/experimental/PPSA38500.xml)

## Patch categories

| Category | Standard | Experimental |
|---|---:|---:|
| Main Profiles - PS5 Base | 6 | 6 |
| Main Profiles - PS5 Pro | 24 | 25 |
| Experimental Profiles - PS5 Base | — | 2 |
| Experimental Profiles - PS5 Pro | — | 4 |
| Developer & Benchmark - PS5 Pro | — | 7 |
| Frame Rate | — | 5 |
| Resolution | — | 8 |
| Graphics Presets | — | 8 |
| Advanced Graphics Settings | — | 12 |
| Upscaling Technology | — | 3 |
| Visual Enhancements | 7 | 7 |
| Gameplay and Characters | 4 | 4 |
| World and Traffic | — | 1 |
| Cheats and Sandbox | 1 | 1 |
| Fixes and Utilities | 8 | 8 |
| **TOTAL** | **50** | **101** |

[Standard full index](#standard-edition) · [Experimental full index](#experimental-edition)

## Choose a profile

| Console | Family | Internal target | FPS target | Upscaling | Display |
|---|---|---:|---:|---|---|
| PS5 | Ultra Performance | 720p | 60 / Unlocked | TAA2U | 60 or 120 Hz |
| PS5 | Performance | 1080p | 60 | TAA2U | 60 or 120 Hz |
| PS5 | Balanced | 1296p | 40 | TAA2U | 120 Hz |
| PS5 | Fidelity | 1440p | 40 | TAA2U | 120 Hz |
| PS5 Pro | Ultra Performance Base / Pro | 720p | 60 / Unlocked | TAA2U or PSSR | 60 or 120 Hz |
| PS5 Pro | Performance Base / Pro | 1080p | 60 | PSSR or TAA2U | 60 or 120 Hz |
| PS5 Pro | Balanced Base / Pro | 1296p | 40 | PSSR or TAA2U | 120 Hz |
| PS5 Pro | Fidelity Base / Pro | 1440p | 40 | PSSR or TAA2U | 120 Hz |
| PS5 Pro (Experimental only) | Fidelity Pro | 1620p | 30 | PSSR | 120 Hz |

For 60 Hz displays, start with a 60 Hz Performance profile or leave the game unpatched. A 40 FPS mode is designed for a 120 Hz output (three refreshes per frame); 60 FPS at 120 Hz uses two, and 30 FPS at 120 Hz uses four. These are ideal fixed-refresh cadences, not guarantees of actual frame pacing. VRR behavior depends on the display and console. Do not select a 120 Hz lock while output remains at 60 Hz.

| Target | Frame budget | Ideal cadence at 120 Hz |
|---|---:|---|
| 30 FPS | 33.33 ms | 4 refreshes |
| 40 FPS | 25.00 ms | 3 refreshes |
| 60 FPS | 16.67 ms | 2 refreshes |
| 120 FPS | 8.33 ms | 1 refresh |

## Graphics presets and upscaling

**Base Graphics** on PS5 Pro means using the base-console graphics preset while still running on Pro hardware. **Pro Graphics** means avoiding those preset redirects and retaining the original Pro preset as far as the patch implementation allows. PSSR is Sony's Pro upscaler; TAA2U is the game's temporal upscaling path. These are separate choices from render resolution and FPS. Neither preset implies all ray tracing is disabled.

| PS5 Pro variant | Preset redirects | Independent upscaler switch | Resolution path | Expected trade-off |
|---|---:|---:|---|---|
| Base + PSSR | 22 | 0 | PSSR | More headroom, retains PSSR |
| Base + TAA2U | 44 | 0 | TAA2U | More headroom, temporal upscale |
| Pro + PSSR | 0 | 0 | PSSR | Stock Pro preset, potentially higher cost |
| Pro + TAA2U | 0 | 1 | TAA2U | Experimental switch, Pro features need validation |

The Base preset implementations come from Criminal and Raul; the independent TAA2U switch comes from HSgod. The 44-write variant includes the 22-write variant's redirects and additional writes, so these two presets are not a pure upscaler-only comparison. The precise visual effect of every redirect is not yet mapped. Pro + TAA2U uses a three-byte NOP switch and is not proof that every Pro rendering feature is retained. The number of writes is not a measure of graphical quality or stability.

| Complete profile | Base PSSR | Base TAA2U | Pro PSSR | Pro TAA2U |
|---|---:|---:|---:|---:|
| Ultra Performance 720p / 60 Hz | 28 | 50 | 6 | 7 |
| Ultra Performance 720p / 120 Hz (Unlocked) | 28 | 50 | 6 | 7 |
| Performance 1080p / 60 Hz | 28 | 50 | 6 | 7 |
| Performance 1080p / 120 Hz | 30 | 52 | 8 | 9 |
| Balanced 1296p / 120 Hz | 30 | 52 | 8 | 9 |
| Fidelity 1440p / 120 Hz | 30 | 52 | 8 | 9 |

## Standard resolution comparison

![Standard internal resolution table with relative pixel bars](docs/en/resolution-standard-table.svg)

<details>
<summary>Accessible numeric table</summary>

| Internal target | Dimensions | Pixels (MP) | Linear scale vs 4K* | Pixels vs 4K | Pixels vs 1440p | Usage |
|---|---|---:|---:|---:|---:|---|
| 1440p | 2560×1440 | 3.686 | 66.67% | 44.44% | 100.00% | Fidelity |
| 1296p | 2304×1296 | 2.986 | 60.00% | 36.00% | 81.00% | Balanced |
| 1080p | 1920×1080 | 2.074 | 50.00% | 25.00% | 56.25% | Performance |
| 720p | 1280×720 | 0.922 | 33.33% | 11.11% | 25.00% | Ultra Performance |

</details>

1296p contains 44% more pixels than 1080p and 19% fewer than 1440p. 1080p contains 43.75% fewer pixels than 1440p. These are geometric comparisons, not predicted FPS gains.

## Experimental resolution comparison

![Experimental internal resolution table with relative pixel bars](docs/en/resolution-experimental-table.svg)

[Original bar chart](docs/resolution-experimental.svg)

<details>
<summary>Accessible numeric table</summary>

| Internal target | Dimensions | Pixels (MP) | Linear scale vs 4K* | Pixels vs 4K | Pixels vs 1440p | Usage |
|---|---|---:|---:|---:|---:|---|
| 1800p | 3200×1800 | 5.760 | 83.33% | 69.44% | 156.25% | Ultra Fidelity |
| 1728p | 3072×1728 | 5.308 | 80.00% | 64.00% | 144.00% | Ultra Fidelity |
| 1620p | 2880×1620 | 4.666 | 75.00% | 56.25% | 126.56% | Fidelity / Ultra Fidelity |
| 1440p | 2560×1440 | 3.686 | 66.67% | 44.44% | 100.00% | Main / benchmark |
| 1296p | 2304×1296 | 2.986 | 60.00% | 36.00% | 81.00% | Main / benchmark |
| 1188p | 2112×1188 | 2.509 | 55.00% | 30.25% | 68.06% | Legacy preset, nominal |
| 1080p | 1920×1080 | 2.074 | 50.00% | 25.00% | 56.25% | Main / benchmark |
| 956p | 1700×956 | 1.625 | 44.26% | 19.59% | 44.09% | Standalone |
| 900p | 1600×900 | 1.440 | 41.67% | 17.36% | 39.06% | Experimental / benchmark |
| 720p | 1280×720 | 0.922 | 33.33% | 11.11% | 25.00% | Ultra Performance / benchmark |
| 540p | 960×540 | 0.518 | 25.00% | 6.25% | 14.06% | Benchmark |
| 360p | 640×360 | 0.230 | 16.67% | 2.78% | 6.25% | Diagnostic benchmark |

</details>

*Linear scale uses height relative to 2160p; pixel percentage uses both dimensions. All dimensions are nominal internal targets for a 4K output, not measurements. 956p is the aligned alternative to 960p (1700 × 956), with slightly different aspect ratio due to integer rounding. 1188p is present only in legacy HSgod v1.15 55% presets; it is not a standalone resolution in this release and those legacy scales are not the new aligned implementation. 1440p Output and 1080p Output modify output buffers, not the same thing as internal render resolution. A legacy PS5 1440p-monitor preset retains stock internal scaling; its internal dimensions depend on the active output path.*

### Experimental benchmark sweep

1440p → 1296p → 1080p → 900p → 720p → 540p → 360p. All seven use the same Base Graphics + TAA2U configuration on PS5 Pro, target up to 120 FPS, and vary only the resolution write. 360p is outside HSgod's documented 25–100% scale range. Reduced resolution can help diagnose GPU pressure or a performance plateau, but cannot independently isolate the CPU. Do not treat unlocked as a guaranteed 120 FPS.

### High-resolution memory changes

1620p, 1728p and 1800p profiles modify heap allocation and relocate memory structures. The static XML cannot perform the dynamic context and allocation checks of the original HSgod runtime payload. Crashes, instability and save-related consequences are possible; use spare saves. These profiles are Experimental only, including Fidelity Pro 1620p under category 02. The 1620p Stock FPS variant retains original frame-rate control and is not a 120 FPS unlock.

## Installation and usage

1. Confirm your game is **PPSA38500 / 01.002.001** and your console has a compatible patch manager. Back up the original XML and story saves.
2. Choose Standard or Experimental; extract the archive if applicable. Keep the filename `PPSA38500.xml`.
3. Import or transfer the XML using your installed patch manager's documented method. Follow the loader's own instructions for its patch directory, access method and forced 120 Hz setting. No specific loader path or port is assumed here.
4. Close the game completely, select **one** complete profile, and match the refresh-rate requirement. For 120 Hz variants, enable forced 120 Hz in the compatible manager and verify the actual display signal. For 60 Hz variants, disable forced 120 Hz.
5. Keep 4K output for advertised internal targets. Launch the game and check performance and visual stability.
6. To change profiles, close the game, disable the old profile, enable the new one, and relaunch. To revert, disable patches and restart.

**Avoid conflicts:** do not stack complete profiles with other complete profiles, FPS, resolution, graphics preset or upscaler patches. Legacy HSgod presets already bundle several settings. Choose only one ultrawide, one character replacement, one weather fix, and one LOD setting at a time. Universal resolution patches write both scaler paths but do not select the active scaler. Do not combine these with output-resolution changes during testing. Avoid concurrent runtime payloads that modify the same game addresses. Save-related patches should be tested on spare slots. Three pattern-based patches require unique-match validation against the target executable.

## Screenshots and benchmarks

Real screenshots and measured results are welcome. No gameplay screenshots or measured comparative charts are included in this release; the resolution charts above are mathematical illustrations.

| Planned capture | Configuration | What to compare |
|---|---|---|
| Ultra Performance | 720p / Unlocked / 120 Hz | Average, lows, peak and VRR behavior |
| Performance | 1080p / 60 FPS / Base vs Pro | Motion, traffic, frame times |
| Balanced | 1296p / 40 FPS / PSSR vs TAA2U | Foliage, thin geometry, reflections |
| Fidelity | 1440p / 40 FPS / Base vs Pro | Shadows, indirect lighting, detail |
| Ultra Fidelity | 1620p–1800p / PSSR | Clarity and memory stability |
| Benchmark sweep | Seven resolutions / unlocked | CPU/GPU timing and performance plateau |

<!-- Add genuine game captures here once reviewed: docs/screenshots/*.png. Use identical scenes, framing, lighting and output settings. Do not publish account names, notifications or identifying metadata. -->

Record console model, game version, exact profile name, output resolution, refresh rate, VRR state, location, test duration, average/minimum/maximum FPS and CPU/GPU timing where available. Repeat the same scene at least three times; use the same traffic/weather conditions when possible. A 40 FPS cap may hide differences in performance headroom, so compare timing as well as displayed FPS. The native HUD's CPU metric is described in the XML as FPS-equivalent timing; do not assume it is a calibrated profiler measurement.

## Standard Edition

[Current XML](editions/standard/PPSA38500.xml) · 50 patches

<details>

<summary><strong>Grand Theft Auto VI - 01 | Main Profiles - PS5 Base — 6 patches</strong></summary>

| ID | Patch | Writes | Author | Description / limitations |
|---:|---|---:|---|---|
| 01 | Ultra Performance \| 60 FPS \| 720p \| TAA2U \| 60 Hz | 6 | ViralDoom (Criminal, Raul, ZiZc3, HSgod) | Experimental test build. PS5 Base only. 720p nominal internal target at 4K output. TAA2U. Stock Base graphics. 60 FPS target, not guaranteed. Disable forced 120 Hz. No explicit sync divisor. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. Ultra Performance test; hardware validation pending. |
| 02 | Ultra Performance \| Unlocked \| 720p \| TAA2U \| 120 Hz | 6 | ViralDoom (Criminal, Raul, ZiZc3, HSgod) | Experimental test build. PS5 Base only. 720p nominal internal target at 4K output. TAA2U. Stock Base graphics. Unlocked frame rate up to 120 FPS; actual performance varies. Enable forced 120 Hz and verify active 120 Hz output. No explicit sync divisor. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. Ultra Performance; hardware validation across variants pending. |
| 03 | Performance \| 60 FPS \| 1080p \| TAA2U \| 60 Hz | 6 | ViralDoom (Criminal, Raul, ZiZc3, HSgod) | Experimental test build. PS5 Base only. 1080p nominal internal target at 4K output. TAA2U. Stock Base graphics. 60 FPS target, not guaranteed. Disable forced 120 Hz. No explicit sync divisor. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. |
| 04 | Performance \| 60 FPS \| 1080p \| TAA2U \| 120 Hz | 8 | ViralDoom (Criminal, Raul, ZiZc3, HSgod) | Experimental test build. PS5 Base only. 1080p nominal internal target at 4K output. TAA2U. Stock Base graphics. 60 FPS target, not guaranteed. Enable forced 120 Hz and verify active 120 Hz output. Sync divisor 2. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. |
| 05 | Balanced \| 40 FPS \| 1296p \| TAA2U \| 120 Hz | 8 | ViralDoom (Criminal, Raul, ZiZc3, HSgod) | Experimental test build. PS5 Base only. 1296p nominal internal target at 4K output. TAA2U. Stock Base graphics. 40 FPS target, not guaranteed. Enable forced 120 Hz and verify active 120 Hz output. Sync divisor 3. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. New untested variant. |
| 06 | Fidelity \| 40 FPS \| 1440p \| TAA2U \| 120 Hz | 8 | ViralDoom (Criminal, Raul, ZiZc3, HSgod) | Experimental test build. PS5 Base only. 1440p nominal internal target at 4K output. TAA2U. Stock Base graphics. 40 FPS target, not guaranteed. Enable forced 120 Hz and verify active 120 Hz output. Sync divisor 3. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. |

</details>

<details>

<summary><strong>02 | Main Profiles - PS5 Pro — 24 patches</strong></summary>

| ID | Patch | Writes | Author | Description / limitations |
|---:|---|---:|---|---|
| 07 | Ultra Performance Base \| 60 FPS \| 720p \| TAA2U \| 60 Hz | 50 | ViralDoom (Criminal, Raul, ZiZc3, HSgod) | Experimental test build. PS5 Pro only. 720p nominal internal target at 4K output. TAA2U. PS5 Base on Pro graphics. 60 FPS target, not guaranteed. Disable forced 120 Hz. No explicit sync divisor. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. Ultra Performance test; hardware validation pending. |
| 08 | Ultra Performance Base \| Unlocked \| 720p \| TAA2U \| 120 Hz | 50 | ViralDoom (Criminal, Raul, ZiZc3, HSgod) | Experimental test build. PS5 Pro only. 720p nominal internal target at 4K output. TAA2U. PS5 Base on Pro graphics. Unlocked frame rate up to 120 FPS; actual performance varies. Enable forced 120 Hz and verify active 120 Hz output. No explicit sync divisor. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. Ultra Performance; hardware validation across variants pending. |
| 09 | Ultra Performance Base \| 60 FPS \| 720p \| PSSR \| 60 Hz | 28 | ViralDoom (Criminal, Raul, ZiZc3, HSgod) | Experimental test build. PS5 Pro only. 720p nominal internal target at 4K output. PSSR. PS5 Base on Pro graphics. 60 FPS target, not guaranteed. Disable forced 120 Hz. No explicit sync divisor. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. Ultra Performance test; hardware validation pending. |
| 10 | Ultra Performance Base \| Unlocked \| 720p \| PSSR \| 120 Hz | 28 | ViralDoom (Criminal, Raul, ZiZc3, HSgod) | Experimental test build. PS5 Pro only. 720p nominal internal target at 4K output. PSSR. PS5 Base on Pro graphics. Unlocked frame rate up to 120 FPS; actual performance varies. Enable forced 120 Hz and verify active 120 Hz output. No explicit sync divisor. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. Ultra Performance; hardware validation across variants pending. |
| 11 | Ultra Performance Pro \| 60 FPS \| 720p \| TAA2U \| 60 Hz | 7 | ViralDoom (Criminal, Raul, ZiZc3, HSgod) | Experimental test build. PS5 Pro only. 720p nominal internal target at 4K output. TAA2U. Stock Pro graphics preset (no Base preset redirects). 60 FPS target, not guaranteed. Disable forced 120 Hz. No explicit sync divisor. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. New untested variant. Independent HSgod upscaler switch; preservation of Pro rendering features requires console validation. Ultra Performance test; hardware validation pending. |
| 12 | Ultra Performance Pro \| Unlocked \| 720p \| TAA2U \| 120 Hz | 7 | ViralDoom (Criminal, Raul, ZiZc3, HSgod) | Experimental test build. PS5 Pro only. 720p nominal internal target at 4K output. TAA2U. Stock Pro graphics preset (no Base preset redirects). Unlocked frame rate up to 120 FPS; actual performance varies. Enable forced 120 Hz and verify active 120 Hz output. No explicit sync divisor. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. New untested variant. Independent HSgod upscaler switch; preservation of Pro rendering features requires console validation. Ultra Performance; hardware validation across variants pending. |
| 13 | Ultra Performance Pro \| 60 FPS \| 720p \| PSSR \| 60 Hz | 6 | ViralDoom (Criminal, Raul, ZiZc3, HSgod) | Experimental test build. PS5 Pro only. 720p nominal internal target at 4K output. PSSR. Stock Pro graphics preset (no Base preset redirects). 60 FPS target, not guaranteed. Disable forced 120 Hz. No explicit sync divisor. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. New untested variant. Ultra Performance test; hardware validation pending. |
| 14 | Ultra Performance Pro \| Unlocked \| 720p \| PSSR \| 120 Hz | 6 | ViralDoom (Criminal, Raul, ZiZc3, HSgod) | Experimental test build. PS5 Pro only. 720p nominal internal target at 4K output. PSSR. Stock Pro graphics preset (no Base preset redirects). Unlocked frame rate up to 120 FPS; actual performance varies. Enable forced 120 Hz and verify active 120 Hz output. No explicit sync divisor. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. New untested variant. Ultra Performance; hardware validation across variants pending. |
| 15 | Performance Base \| 60 FPS \| 1080p \| TAA2U \| 60 Hz | 50 | ViralDoom (Criminal, Raul, ZiZc3, HSgod) | Experimental test build. PS5 Pro only. 1080p nominal internal target at 4K output. TAA2U. PS5 Base on Pro graphics. 60 FPS target, not guaranteed. Disable forced 120 Hz. No explicit sync divisor. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. |
| 16 | Performance Base \| 60 FPS \| 1080p \| TAA2U \| 120 Hz | 52 | ViralDoom (Criminal, Raul, ZiZc3, HSgod) | Experimental test build. PS5 Pro only. 1080p nominal internal target at 4K output. TAA2U. PS5 Base on Pro graphics. 60 FPS target, not guaranteed. Enable forced 120 Hz and verify active 120 Hz output. Sync divisor 2. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. |
| 17 | Performance Base \| 60 FPS \| 1080p \| PSSR \| 60 Hz | 28 | ViralDoom (Criminal, Raul, ZiZc3, HSgod) | Experimental test build. PS5 Pro only. 1080p nominal internal target at 4K output. PSSR. PS5 Base on Pro graphics. 60 FPS target, not guaranteed. Disable forced 120 Hz. No explicit sync divisor. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. |
| 18 | Performance Base \| 60 FPS \| 1080p \| PSSR \| 120 Hz | 30 | ViralDoom (Criminal, Raul, ZiZc3, HSgod) | Experimental test build. PS5 Pro only. 1080p nominal internal target at 4K output. PSSR. PS5 Base on Pro graphics. 60 FPS target, not guaranteed. Enable forced 120 Hz and verify active 120 Hz output. Sync divisor 2. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. |
| 19 | Performance Pro \| 60 FPS \| 1080p \| TAA2U \| 60 Hz | 7 | ViralDoom (Criminal, Raul, ZiZc3, HSgod) | Experimental test build. PS5 Pro only. 1080p nominal internal target at 4K output. TAA2U. Stock Pro graphics preset (no Base preset redirects). 60 FPS target, not guaranteed. Disable forced 120 Hz. No explicit sync divisor. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. New untested variant. Independent HSgod upscaler switch; preservation of Pro rendering features requires console validation. |
| 20 | Performance Pro \| 60 FPS \| 1080p \| TAA2U \| 120 Hz | 9 | ViralDoom (Criminal, Raul, ZiZc3, HSgod) | Experimental test build. PS5 Pro only. 1080p nominal internal target at 4K output. TAA2U. Stock Pro graphics preset (no Base preset redirects). 60 FPS target, not guaranteed. Enable forced 120 Hz and verify active 120 Hz output. Sync divisor 2. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. New untested variant. Independent HSgod upscaler switch; preservation of Pro rendering features requires console validation. |
| 21 | Performance Pro \| 60 FPS \| 1080p \| PSSR \| 60 Hz | 6 | ViralDoom (Criminal, Raul, ZiZc3, HSgod) | Experimental test build. PS5 Pro only. 1080p nominal internal target at 4K output. PSSR. Stock Pro graphics preset (no Base preset redirects). 60 FPS target, not guaranteed. Disable forced 120 Hz. No explicit sync divisor. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. New untested variant. |
| 22 | Performance Pro \| 60 FPS \| 1080p \| PSSR \| 120 Hz | 8 | ViralDoom (Criminal, Raul, ZiZc3, HSgod) | Experimental test build. PS5 Pro only. 1080p nominal internal target at 4K output. PSSR. Stock Pro graphics preset (no Base preset redirects). 60 FPS target, not guaranteed. Enable forced 120 Hz and verify active 120 Hz output. Sync divisor 2. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. New untested variant. |
| 23 | Balanced Base \| 40 FPS \| 1296p \| TAA2U \| 120 Hz | 52 | ViralDoom (Criminal, Raul, ZiZc3, HSgod) | Experimental test build. PS5 Pro only. 1296p nominal internal target at 4K output. TAA2U. PS5 Base on Pro graphics. 40 FPS target, not guaranteed. Enable forced 120 Hz and verify active 120 Hz output. Sync divisor 3. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. |
| 24 | Balanced Base \| 40 FPS \| 1296p \| PSSR \| 120 Hz | 30 | ViralDoom (Criminal, Raul, ZiZc3, HSgod) | Experimental test build. PS5 Pro only. 1296p nominal internal target at 4K output. PSSR. PS5 Base on Pro graphics. 40 FPS target, not guaranteed. Enable forced 120 Hz and verify active 120 Hz output. Sync divisor 3. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. |
| 25 | Balanced Pro \| 40 FPS \| 1296p \| TAA2U \| 120 Hz | 9 | ViralDoom (Criminal, Raul, ZiZc3, HSgod) | Experimental test build. PS5 Pro only. 1296p nominal internal target at 4K output. TAA2U. Stock Pro graphics preset (no Base preset redirects). 40 FPS target, not guaranteed. Enable forced 120 Hz and verify active 120 Hz output. Sync divisor 3. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. New untested variant. Independent HSgod upscaler switch; preservation of Pro rendering features requires console validation. |
| 26 | Balanced Pro \| 40 FPS \| 1296p \| PSSR \| 120 Hz | 8 | ViralDoom (Criminal, Raul, ZiZc3, HSgod) | Experimental test build. PS5 Pro only. 1296p nominal internal target at 4K output. PSSR. Stock Pro graphics preset (no Base preset redirects). 40 FPS target, not guaranteed. Enable forced 120 Hz and verify active 120 Hz output. Sync divisor 3. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. New untested variant. |
| 27 | Fidelity Base \| 40 FPS \| 1440p \| TAA2U \| 120 Hz | 52 | ViralDoom (Criminal, Raul, ZiZc3, HSgod) | Experimental test build. PS5 Pro only. 1440p nominal internal target at 4K output. TAA2U. PS5 Base on Pro graphics. 40 FPS target, not guaranteed. Enable forced 120 Hz and verify active 120 Hz output. Sync divisor 3. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. |
| 28 | Fidelity Base \| 40 FPS \| 1440p \| PSSR \| 120 Hz | 30 | ViralDoom (Criminal, Raul, ZiZc3, HSgod) | Experimental test build. PS5 Pro only. 1440p nominal internal target at 4K output. PSSR. PS5 Base on Pro graphics. 40 FPS target, not guaranteed. Enable forced 120 Hz and verify active 120 Hz output. Sync divisor 3. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. |
| 29 | Fidelity Pro \| 40 FPS \| 1440p \| TAA2U \| 120 Hz | 9 | ViralDoom (Criminal, Raul, ZiZc3, HSgod) | Experimental test build. PS5 Pro only. 1440p nominal internal target at 4K output. TAA2U. Stock Pro graphics preset (no Base preset redirects). 40 FPS target, not guaranteed. Enable forced 120 Hz and verify active 120 Hz output. Sync divisor 3. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. New untested variant. Independent HSgod upscaler switch; preservation of Pro rendering features requires console validation. |
| 30 | Fidelity Pro \| 40 FPS \| 1440p \| PSSR \| 120 Hz | 8 | ViralDoom (Criminal, Raul, ZiZc3, HSgod) | Experimental test build. PS5 Pro only. 1440p nominal internal target at 4K output. PSSR. Stock Pro graphics preset (no Base preset redirects). 40 FPS target, not guaranteed. Enable forced 120 Hz and verify active 120 Hz output. Sync divisor 3. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. New untested variant. |

</details>

<details>

<summary><strong>03 | Visual Enhancements — 7 patches</strong></summary>

| ID | Patch | Writes | Author | Description / limitations |
|---:|---|---:|---|---|
| 31 | No Motion Blur | 2 | ZiZc3 | Fully disables motion blur. The in-game setting only lowers it, this removes it completely. |
| 32 | No Vignette | 2 | ZiZc3 | Removes the dark corners when driving fast or aiming. |
| 33 | No Dark Edges | 5 | OverkillLabs3 | Removes the dark shading at the top, bottom and sides of the screen, for a brighter, clearer picture. Not the vignette, so it works together with No Vignette. Research and patch by OverkillLabs3. |
| 34 | No depth of field | 1 | ZiZc3 | Turns off the depth of field blur, so the background stays sharp. |
| 35 | No lens flare | 3 | ZiZc3 | Removes lens flares from the sun and lights. |
| 36 | Ultrawide 21:9 | 3 | ZiZc3, Kemerd (VIctory) | For 21:9 ultrawide monitors: the game renders 21:9 squeezed into the 16:9 signal, and your monitor stretches it back to the full width. Set the monitor aspect ratio to Full wide / stretch. Use only one Ultrawide patch. |
| 37 | Ultrawide 32:9 | 3 | ZiZc3, Kemerd (VIctory) | For 32:9 ultrawide monitors: the game renders 32:9 squeezed into the 16:9 signal, and your monitor stretches it back to the full width. Set the monitor aspect ratio to Full wide / stretch. Use only one Ultrawide patch. |

</details>

<details>

<summary><strong>04 | Gameplay and Characters — 4 patches</strong></summary>

| ID | Patch | Writes | Author | Description / limitations |
|---:|---|---:|---|---|
| 38 | First person | 2 | ZiZc3 | Press R3 + D-pad Right to switch between first and third person. |
| 39 | No clothing | 5 | ZiZc3 | Hold D-pad Down + press R3: clothes off / back on. Works on Jason, Lucia, Mandy and Vicky. |
| 40 | Mandy replaces Lucia | 4 | ZiZc3 | Play as Mandy instead of Lucia, with her own face and default outfit. Works with new games and loaded saves. |
| 41 | Vicky replaces Lucia | 4 | ZiZc3 | Play as Vicky instead of Lucia, with her own face and default outfit. Just a model swap, expect bugs. Use Mandy or Vicky, not both. |

</details>

<details>

<summary><strong>05 | Cheats and Sandbox — 1 patches</strong></summary>

| ID | Patch | Writes | Author | Description / limitations |
|---:|---|---:|---|---|
| 42 | No Weapon Spread | 4 | PhialsBasement | Story mode only. Use a spare save. |

</details>

<details>

<summary><strong>06 | Fixes and Utilities — 8 patches</strong></summary>

| ID | Patch | Writes | Author | Description / limitations |
|---:|---|---:|---|---|
| 43 | In-game FPS counter (CPU and GPU in ms) | 7 | EizoVoid | Compact Native GTA VI HUD. FPS uses game frame intervals in per sec. CPU uses the game’s CPU-side frame-work timing in FPS-equivalent units in ms. GPU shows the original GPU timing estimate in ms. |
| 44 | Weather fix | 2 | ZiZc3, TaPiOn-, idarius | Fixes the weather getting stuck in winter (a game bug). The season now follows the story chapter, as Rockstar designed it, so rain, storms and fog come back. |
| 45 | Weather fix Classic | 7 | ZiZc3 | The first Weather fix (VI-Patch 1.4): rain, storms, fog and all seasons come back, without following the story chapters. Use this or Weather fix, not both. |
| 46 | Close Game error fix | 1 | EizoVoid | Enable Close Game error fix if GTA VI plays normally but hangs on the PS menu’s Close Game command after loading story progress. |
| 47 | Skip intro logos | 2 | ZiZc3 | Skips the Rockstar logo movie at startup. |
| 48 | Keep cheatsactive off when entering cheat codes. lets u AutoSave mission | 2 | EizoVoid | Tests mission saves by suppressing the cheatsactive context itself. The cheat effect and the separate stats calls still run. For a spare story slot. |
| 49 | Uncensored | 1 | ZiZc3 | For Australia/New Zealand copies: uses the normal uncut version of the game, including the content the AU/NZ version removes. Story mode only. The restored items have no inventory icon. |
| 50 | Autosave Every 5 Minutes | 2 | exploitizm (relocation by deFIATer) | Experimental. Triggers permitted autosaves every five minutes; retries after 30 seconds. Use a spare story save. |

</details>

## Experimental Edition

[Current XML](editions/experimental/PPSA38500.xml) · 101 patches

<details>

<summary><strong>Grand Theft Auto VI - 01 | Main Profiles - PS5 Base — 6 patches</strong></summary>

| ID | Patch | Writes | Author | Description / limitations |
|---:|---|---:|---|---|
| 01 | Ultra Performance \| 60 FPS \| 720p \| TAA2U \| 60 Hz | 6 | ViralDoom (Criminal, Raul, ZiZc3, HSgod) | Experimental test build. PS5 Base only. 720p nominal internal target at 4K output. TAA2U. Stock Base graphics. 60 FPS target, not guaranteed. Disable forced 120 Hz. No explicit sync divisor. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. Ultra Performance test; hardware validation pending. |
| 02 | Ultra Performance \| Unlocked \| 720p \| TAA2U \| 120 Hz | 6 | ViralDoom (Criminal, Raul, ZiZc3, HSgod) | Experimental test build. PS5 Base only. 720p nominal internal target at 4K output. TAA2U. Stock Base graphics. Unlocked frame rate up to 120 FPS; actual performance varies. Enable forced 120 Hz and verify active 120 Hz output. No explicit sync divisor. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. Ultra Performance; hardware validation across variants pending. |
| 03 | Performance \| 60 FPS \| 1080p \| TAA2U \| 60 Hz | 6 | ViralDoom (Criminal, Raul, ZiZc3, HSgod) | Experimental test build. PS5 Base only. 1080p nominal internal target at 4K output. TAA2U. Stock Base graphics. 60 FPS target, not guaranteed. Disable forced 120 Hz. No explicit sync divisor. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. |
| 04 | Performance \| 60 FPS \| 1080p \| TAA2U \| 120 Hz | 8 | ViralDoom (Criminal, Raul, ZiZc3, HSgod) | Experimental test build. PS5 Base only. 1080p nominal internal target at 4K output. TAA2U. Stock Base graphics. 60 FPS target, not guaranteed. Enable forced 120 Hz and verify active 120 Hz output. Sync divisor 2. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. |
| 05 | Balanced \| 40 FPS \| 1296p \| TAA2U \| 120 Hz | 8 | ViralDoom (Criminal, Raul, ZiZc3, HSgod) | Experimental test build. PS5 Base only. 1296p nominal internal target at 4K output. TAA2U. Stock Base graphics. 40 FPS target, not guaranteed. Enable forced 120 Hz and verify active 120 Hz output. Sync divisor 3. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. New untested variant. |
| 06 | Fidelity \| 40 FPS \| 1440p \| TAA2U \| 120 Hz | 8 | ViralDoom (Criminal, Raul, ZiZc3, HSgod) | Experimental test build. PS5 Base only. 1440p nominal internal target at 4K output. TAA2U. Stock Base graphics. 40 FPS target, not guaranteed. Enable forced 120 Hz and verify active 120 Hz output. Sync divisor 3. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. |

</details>

<details>

<summary><strong>02 | Main Profiles - PS5 Pro — 25 patches</strong></summary>

| ID | Patch | Writes | Author | Description / limitations |
|---:|---|---:|---|---|
| 07 | Ultra Performance Base \| 60 FPS \| 720p \| TAA2U \| 60 Hz | 50 | ViralDoom (Criminal, Raul, ZiZc3, HSgod) | Experimental test build. PS5 Pro only. 720p nominal internal target at 4K output. TAA2U. PS5 Base on Pro graphics. 60 FPS target, not guaranteed. Disable forced 120 Hz. No explicit sync divisor. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. Ultra Performance test; hardware validation pending. |
| 08 | Ultra Performance Base \| Unlocked \| 720p \| TAA2U \| 120 Hz | 50 | ViralDoom (Criminal, Raul, ZiZc3, HSgod) | Experimental test build. PS5 Pro only. 720p nominal internal target at 4K output. TAA2U. PS5 Base on Pro graphics. Unlocked frame rate up to 120 FPS; actual performance varies. Enable forced 120 Hz and verify active 120 Hz output. No explicit sync divisor. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. Ultra Performance; hardware validation across variants pending. |
| 09 | Ultra Performance Base \| 60 FPS \| 720p \| PSSR \| 60 Hz | 28 | ViralDoom (Criminal, Raul, ZiZc3, HSgod) | Experimental test build. PS5 Pro only. 720p nominal internal target at 4K output. PSSR. PS5 Base on Pro graphics. 60 FPS target, not guaranteed. Disable forced 120 Hz. No explicit sync divisor. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. Ultra Performance test; hardware validation pending. |
| 10 | Ultra Performance Base \| Unlocked \| 720p \| PSSR \| 120 Hz | 28 | ViralDoom (Criminal, Raul, ZiZc3, HSgod) | Experimental test build. PS5 Pro only. 720p nominal internal target at 4K output. PSSR. PS5 Base on Pro graphics. Unlocked frame rate up to 120 FPS; actual performance varies. Enable forced 120 Hz and verify active 120 Hz output. No explicit sync divisor. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. Ultra Performance; hardware validation across variants pending. |
| 11 | Ultra Performance Pro \| 60 FPS \| 720p \| TAA2U \| 60 Hz | 7 | ViralDoom (Criminal, Raul, ZiZc3, HSgod) | Experimental test build. PS5 Pro only. 720p nominal internal target at 4K output. TAA2U. Stock Pro graphics preset (no Base preset redirects). 60 FPS target, not guaranteed. Disable forced 120 Hz. No explicit sync divisor. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. New untested variant. Independent HSgod upscaler switch; preservation of Pro rendering features requires console validation. Ultra Performance test; hardware validation pending. |
| 12 | Ultra Performance Pro \| Unlocked \| 720p \| TAA2U \| 120 Hz | 7 | ViralDoom (Criminal, Raul, ZiZc3, HSgod) | Experimental test build. PS5 Pro only. 720p nominal internal target at 4K output. TAA2U. Stock Pro graphics preset (no Base preset redirects). Unlocked frame rate up to 120 FPS; actual performance varies. Enable forced 120 Hz and verify active 120 Hz output. No explicit sync divisor. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. New untested variant. Independent HSgod upscaler switch; preservation of Pro rendering features requires console validation. Ultra Performance; hardware validation across variants pending. |
| 13 | Ultra Performance Pro \| 60 FPS \| 720p \| PSSR \| 60 Hz | 6 | ViralDoom (Criminal, Raul, ZiZc3, HSgod) | Experimental test build. PS5 Pro only. 720p nominal internal target at 4K output. PSSR. Stock Pro graphics preset (no Base preset redirects). 60 FPS target, not guaranteed. Disable forced 120 Hz. No explicit sync divisor. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. New untested variant. Ultra Performance test; hardware validation pending. |
| 14 | Ultra Performance Pro \| Unlocked \| 720p \| PSSR \| 120 Hz | 6 | ViralDoom (Criminal, Raul, ZiZc3, HSgod) | Experimental test build. PS5 Pro only. 720p nominal internal target at 4K output. PSSR. Stock Pro graphics preset (no Base preset redirects). Unlocked frame rate up to 120 FPS; actual performance varies. Enable forced 120 Hz and verify active 120 Hz output. No explicit sync divisor. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. New untested variant. Ultra Performance; hardware validation across variants pending. |
| 15 | Performance Base \| 60 FPS \| 1080p \| TAA2U \| 60 Hz | 50 | ViralDoom (Criminal, Raul, ZiZc3, HSgod) | Experimental test build. PS5 Pro only. 1080p nominal internal target at 4K output. TAA2U. PS5 Base on Pro graphics. 60 FPS target, not guaranteed. Disable forced 120 Hz. No explicit sync divisor. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. |
| 16 | Performance Base \| 60 FPS \| 1080p \| TAA2U \| 120 Hz | 52 | ViralDoom (Criminal, Raul, ZiZc3, HSgod) | Experimental test build. PS5 Pro only. 1080p nominal internal target at 4K output. TAA2U. PS5 Base on Pro graphics. 60 FPS target, not guaranteed. Enable forced 120 Hz and verify active 120 Hz output. Sync divisor 2. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. |
| 17 | Performance Base \| 60 FPS \| 1080p \| PSSR \| 60 Hz | 28 | ViralDoom (Criminal, Raul, ZiZc3, HSgod) | Experimental test build. PS5 Pro only. 1080p nominal internal target at 4K output. PSSR. PS5 Base on Pro graphics. 60 FPS target, not guaranteed. Disable forced 120 Hz. No explicit sync divisor. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. |
| 18 | Performance Base \| 60 FPS \| 1080p \| PSSR \| 120 Hz | 30 | ViralDoom (Criminal, Raul, ZiZc3, HSgod) | Experimental test build. PS5 Pro only. 1080p nominal internal target at 4K output. PSSR. PS5 Base on Pro graphics. 60 FPS target, not guaranteed. Enable forced 120 Hz and verify active 120 Hz output. Sync divisor 2. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. |
| 19 | Performance Pro \| 60 FPS \| 1080p \| TAA2U \| 60 Hz | 7 | ViralDoom (Criminal, Raul, ZiZc3, HSgod) | Experimental test build. PS5 Pro only. 1080p nominal internal target at 4K output. TAA2U. Stock Pro graphics preset (no Base preset redirects). 60 FPS target, not guaranteed. Disable forced 120 Hz. No explicit sync divisor. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. New untested variant. Independent HSgod upscaler switch; preservation of Pro rendering features requires console validation. |
| 20 | Performance Pro \| 60 FPS \| 1080p \| TAA2U \| 120 Hz | 9 | ViralDoom (Criminal, Raul, ZiZc3, HSgod) | Experimental test build. PS5 Pro only. 1080p nominal internal target at 4K output. TAA2U. Stock Pro graphics preset (no Base preset redirects). 60 FPS target, not guaranteed. Enable forced 120 Hz and verify active 120 Hz output. Sync divisor 2. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. New untested variant. Independent HSgod upscaler switch; preservation of Pro rendering features requires console validation. |
| 21 | Performance Pro \| 60 FPS \| 1080p \| PSSR \| 60 Hz | 6 | ViralDoom (Criminal, Raul, ZiZc3, HSgod) | Experimental test build. PS5 Pro only. 1080p nominal internal target at 4K output. PSSR. Stock Pro graphics preset (no Base preset redirects). 60 FPS target, not guaranteed. Disable forced 120 Hz. No explicit sync divisor. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. New untested variant. |
| 22 | Performance Pro \| 60 FPS \| 1080p \| PSSR \| 120 Hz | 8 | ViralDoom (Criminal, Raul, ZiZc3, HSgod) | Experimental test build. PS5 Pro only. 1080p nominal internal target at 4K output. PSSR. Stock Pro graphics preset (no Base preset redirects). 60 FPS target, not guaranteed. Enable forced 120 Hz and verify active 120 Hz output. Sync divisor 2. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. New untested variant. |
| 23 | Balanced Base \| 40 FPS \| 1296p \| TAA2U \| 120 Hz | 52 | ViralDoom (Criminal, Raul, ZiZc3, HSgod) | Experimental test build. PS5 Pro only. 1296p nominal internal target at 4K output. TAA2U. PS5 Base on Pro graphics. 40 FPS target, not guaranteed. Enable forced 120 Hz and verify active 120 Hz output. Sync divisor 3. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. |
| 24 | Balanced Base \| 40 FPS \| 1296p \| PSSR \| 120 Hz | 30 | ViralDoom (Criminal, Raul, ZiZc3, HSgod) | Experimental test build. PS5 Pro only. 1296p nominal internal target at 4K output. PSSR. PS5 Base on Pro graphics. 40 FPS target, not guaranteed. Enable forced 120 Hz and verify active 120 Hz output. Sync divisor 3. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. |
| 25 | Balanced Pro \| 40 FPS \| 1296p \| TAA2U \| 120 Hz | 9 | ViralDoom (Criminal, Raul, ZiZc3, HSgod) | Experimental test build. PS5 Pro only. 1296p nominal internal target at 4K output. TAA2U. Stock Pro graphics preset (no Base preset redirects). 40 FPS target, not guaranteed. Enable forced 120 Hz and verify active 120 Hz output. Sync divisor 3. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. New untested variant. Independent HSgod upscaler switch; preservation of Pro rendering features requires console validation. |
| 26 | Balanced Pro \| 40 FPS \| 1296p \| PSSR \| 120 Hz | 8 | ViralDoom (Criminal, Raul, ZiZc3, HSgod) | Experimental test build. PS5 Pro only. 1296p nominal internal target at 4K output. PSSR. Stock Pro graphics preset (no Base preset redirects). 40 FPS target, not guaranteed. Enable forced 120 Hz and verify active 120 Hz output. Sync divisor 3. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. New untested variant. |
| 27 | Fidelity Base \| 40 FPS \| 1440p \| TAA2U \| 120 Hz | 52 | ViralDoom (Criminal, Raul, ZiZc3, HSgod) | Experimental test build. PS5 Pro only. 1440p nominal internal target at 4K output. TAA2U. PS5 Base on Pro graphics. 40 FPS target, not guaranteed. Enable forced 120 Hz and verify active 120 Hz output. Sync divisor 3. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. |
| 28 | Fidelity Base \| 40 FPS \| 1440p \| PSSR \| 120 Hz | 30 | ViralDoom (Criminal, Raul, ZiZc3, HSgod) | Experimental test build. PS5 Pro only. 1440p nominal internal target at 4K output. PSSR. PS5 Base on Pro graphics. 40 FPS target, not guaranteed. Enable forced 120 Hz and verify active 120 Hz output. Sync divisor 3. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. |
| 29 | Fidelity Pro \| 40 FPS \| 1440p \| TAA2U \| 120 Hz | 9 | ViralDoom (Criminal, Raul, ZiZc3, HSgod) | Experimental test build. PS5 Pro only. 1440p nominal internal target at 4K output. TAA2U. Stock Pro graphics preset (no Base preset redirects). 40 FPS target, not guaranteed. Enable forced 120 Hz and verify active 120 Hz output. Sync divisor 3. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. New untested variant. Independent HSgod upscaler switch; preservation of Pro rendering features requires console validation. |
| 30 | Fidelity Pro \| 40 FPS \| 1440p \| PSSR \| 120 Hz | 8 | ViralDoom (Criminal, Raul, ZiZc3, HSgod) | Experimental test build. PS5 Pro only. 1440p nominal internal target at 4K output. PSSR. Stock Pro graphics preset (no Base preset redirects). 40 FPS target, not guaranteed. Enable forced 120 Hz and verify active 120 Hz output. Sync divisor 3. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. New untested variant. |
| 31 | Fidelity Pro \| 30 FPS \| 1620p \| PSSR \| 120 Hz | 17 | ViralDoom (Criminal, Raul, ZiZc3, HSgod) | Experimental test build. PS5 Pro only. 1620p nominal internal target at 4K output. PSSR. Stock Pro graphics. 30 FPS target, not guaranteed. Enable forced 120 Hz and verify active 120 Hz output. High-risk static heap relocation; may crash. No runtime checks. Sync divisor 4. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. Elevated memory risk; back up saves before testing. |

</details>

<details>

<summary><strong>03 | Experimental Profiles - PS5 Base — 2 patches</strong></summary>

| ID | Patch | Writes | Author | Description / limitations |
|---:|---|---:|---|---|
| 32 | Performance \| 60 FPS \| 900p \| TAA2U \| 60 Hz | 6 | ViralDoom (Criminal, Raul, ZiZc3, HSgod) | Experimental test build. PS5 Base only. 900p nominal internal target at 4K output. TAA2U. Stock Base graphics. 60 FPS target, not guaranteed. Disable forced 120 Hz. No explicit sync divisor. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. |
| 33 | Performance \| 60 FPS \| 900p \| TAA2U \| 120 Hz | 8 | ViralDoom (Criminal, Raul, ZiZc3, HSgod) | Experimental test build. PS5 Base only. 900p nominal internal target at 4K output. TAA2U. Stock Base graphics. 60 FPS target, not guaranteed. Enable forced 120 Hz and verify active 120 Hz output. Sync divisor 2. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. |

</details>

<details>

<summary><strong>04 | Experimental Profiles - PS5 Pro — 4 patches</strong></summary>

| ID | Patch | Writes | Author | Description / limitations |
|---:|---|---:|---|---|
| 34 | Ultra Fidelity \| Stock FPS \| 1620p \| PSSR \| 60/120 Hz | 15 | ViralDoom (Criminal, Raul, ZiZc3, HSgod) | Experimental test build. PS5 Pro only. 1620p nominal internal target at 4K output. PSSR. Stock Pro graphics. Stock FPS control; may exceed 30 FPS. 60 or 120 Hz output; stock timing. High-risk static heap relocation; may crash. No runtime checks. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. |
| 35 | Ultra Fidelity \| 30 FPS \| 1728p \| PSSR \| 120 Hz | 17 | ViralDoom (Criminal, Raul, ZiZc3, HSgod) | Experimental test build. PS5 Pro only. 1728p nominal internal target at 4K output. PSSR. Stock Pro graphics. 30 FPS target, not guaranteed. Enable forced 120 Hz and verify active 120 Hz output. High-risk static heap relocation; may crash. No runtime checks. Sync divisor 4. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. |
| 36 | Ultra Fidelity \| 30 FPS \| 1800p \| PSSR \| 120 Hz | 17 | ViralDoom (Criminal, Raul, ZiZc3, HSgod) | Experimental test build. PS5 Pro only. 1800p nominal internal target at 4K output. PSSR. Stock Pro graphics. 30 FPS target, not guaranteed. Enable forced 120 Hz and verify active 120 Hz output. High-risk static heap relocation; may crash. No runtime checks. Sync divisor 4. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. |
| 37 | Performance Base \| 60 FPS \| 900p \| TAA2U \| 120 Hz | 52 | ViralDoom (Criminal, Raul, ZiZc3, HSgod) | Experimental test build. PS5 Pro only. 900p nominal internal target at 4K output. TAA2U. PS5 Base on Pro graphics. 60 FPS target, not guaranteed. Enable forced 120 Hz and verify active 120 Hz output. Sync divisor 2. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. |

</details>

<details>

<summary><strong>04B | Developer &amp; Benchmark - PS5 Pro — 7 patches</strong></summary>

| ID | Patch | Writes | Author | Description / limitations |
|---:|---|---:|---|---|
| 38 | Benchmark \| Unlocked \| 1440p \| TAA2U \| 120 Hz | 50 | ViralDoom (Criminal, Raul, ZiZc3, HSgod) | Experimental benchmark. PS5 Pro only. 1440p nominal internal target at 4K output. Base graphics on Pro, TAA2U. Up to 120 FPS target, not guaranteed. Force 120 Hz and verify active output. No explicit sync divisor. Use one complete profile only; cold launch. Do not stack FPS, resolution, preset or upscaler patches. |
| 39 | Benchmark \| Unlocked \| 1296p \| TAA2U \| 120 Hz | 50 | ViralDoom (Criminal, Raul, ZiZc3, HSgod) | Experimental benchmark. PS5 Pro only. 1296p nominal internal target at 4K output. Base graphics on Pro, TAA2U. Up to 120 FPS target, not guaranteed. Force 120 Hz and verify active output. No explicit sync divisor. Use one complete profile only; cold launch. Do not stack FPS, resolution, preset or upscaler patches. |
| 40 | Benchmark \| Unlocked \| 1080p \| TAA2U \| 120 Hz | 50 | ViralDoom (Criminal, Raul, ZiZc3, HSgod) | Experimental benchmark. PS5 Pro only. 1080p nominal internal target at 4K output. Base graphics on Pro, TAA2U. Up to 120 FPS target, not guaranteed. Force 120 Hz and verify active output. No explicit sync divisor. Use one complete profile only; cold launch. Do not stack FPS, resolution, preset or upscaler patches. |
| 41 | Benchmark \| Unlocked \| 900p \| TAA2U \| 120 Hz | 50 | ViralDoom (Criminal, Raul, ZiZc3, HSgod) | Experimental benchmark. PS5 Pro only. 900p nominal internal target at 4K output. Base graphics on Pro, TAA2U. Up to 120 FPS target, not guaranteed. Force 120 Hz and verify active output. No explicit sync divisor. Use one complete profile only; cold launch. Do not stack FPS, resolution, preset or upscaler patches. |
| 42 | Benchmark \| Unlocked \| 720p \| TAA2U \| 120 Hz | 50 | ViralDoom (Criminal, Raul, ZiZc3, HSgod) | Experimental benchmark. PS5 Pro only. 720p nominal internal target at 4K output. Base graphics on Pro, TAA2U. Up to 120 FPS target, not guaranteed. Force 120 Hz and verify active output. No explicit sync divisor. Use one complete profile only; cold launch. Do not stack FPS, resolution, preset or upscaler patches. |
| 43 | Benchmark \| Unlocked \| 540p \| TAA2U \| 120 Hz | 50 | ViralDoom (Criminal, Raul, ZiZc3, HSgod) | Experimental benchmark. PS5 Pro only. 540p nominal internal target at 4K output. Base graphics on Pro, TAA2U. Up to 120 FPS target, not guaranteed. Force 120 Hz and verify active output. No explicit sync divisor. Use one complete profile only; cold launch. Do not stack FPS, resolution, preset or upscaler patches. |
| 44 | Benchmark \| Unlocked \| 360p \| TAA2U \| 120 Hz | 50 | ViralDoom (Criminal, Raul, ZiZc3, HSgod) | Experimental benchmark. PS5 Pro only. 360p nominal internal target at 4K output. Base graphics on Pro, TAA2U. Up to 120 FPS target, not guaranteed. Force 120 Hz and verify active output. No explicit sync divisor. Use one complete profile only; cold launch. Do not stack FPS, resolution, preset or upscaler patches. Below the HSgod documented 25% scale range; diagnostic only. |

</details>

<details>

<summary><strong>05 | Frame Rate — 5 patches</strong></summary>

| ID | Patch | Writes | Author | Description / limitations |
|---:|---|---:|---|---|
| 45 | Unlock FPS \| 120 Hz | 5 | ViralDoom | Unlocks the frame rate up to a 120 FPS target. Requires a 120 Hz TV or monitor to display more than 60 FPS. Based on ZiZc3, Criminal and HSgod. Use only one FPS patch. |
| 46 | 60 FPS Target \| 60 Hz | 5 | ZiZc3, Criminal, HSgod | Targets 60 FPS. Frame rate may fluctuate. A 120 Hz TV is not required. Use only one FPS patch. |
| 47 | 60 FPS Locked \| 120 Hz | 7 | ViralDoom | Experimental 60 FPS lock. Requires a 120 Hz TV or monitor and forced 120 Hz in PS Patch System. Based on ZiZc3, Criminal and HSgod. Use only one FPS patch. |
| 48 | 40 FPS Locked \| 120 Hz | 7 | ZiZc3, Criminal, HSgod | Locks the frame rate to 40 FPS. Requires a 120 Hz TV or monitor and forced 120 Hz in PS Patch System. Use only one FPS patch. |
| 49 | 30 FPS Locked \| 120 Hz | 2 | ZiZc3, Criminal, HSgod | Experimental. Stock FPS control; sync divisor 4 at active 120 Hz. Do not combine with complete profiles or other FPS patches. Cold launch. |

</details>

<details>

<summary><strong>06 | Resolution — 8 patches</strong></summary>

| ID | Patch | Writes | Author | Description / limitations |
|---:|---|---:|---|---|
| 50 | 1440p (Universal TAA2U/PSSR) | 2 | ViralDoom (HSgod, Criminal, ZiZc3) | Experimental. Nominal 1440p internal target at 4K output. Patches both scaler paths; does not select the active upscaler. Use only one resolution patch; do not stack with complete profiles or output resolution patches. |
| 51 | 1296p (Universal TAA2U/PSSR) | 2 | ViralDoom (HSgod, Criminal, ZiZc3) | Experimental. Nominal 1296p internal target at 4K output. Patches both scaler paths; does not select the active upscaler. Use only one resolution patch; do not stack with complete profiles or output resolution patches. |
| 52 | 1080p (Universal TAA2U/PSSR) | 2 | ViralDoom (HSgod, Criminal, ZiZc3) | Experimental. Nominal 1080p internal target at 4K output. Patches both scaler paths; does not select the active upscaler. Use only one resolution patch; do not stack with complete profiles or output resolution patches. |
| 53 | 956p (Universal TAA2U/PSSR) | 2 | ViralDoom (HSgod, Criminal, ZiZc3) | Experimental. Nominal 956p internal target at 4K output. Patches both scaler paths; does not select the active upscaler. Use only one resolution patch; do not stack with complete profiles or output resolution patches. |
| 54 | 900p (Universal TAA2U/PSSR) | 2 | ViralDoom (HSgod, Criminal, ZiZc3) | Experimental. Nominal 900p internal target at 4K output. Patches both scaler paths; does not select the active upscaler. Use only one resolution patch; do not stack with complete profiles or output resolution patches. |
| 55 | 720p (Universal TAA2U/PSSR) | 2 | ViralDoom (HSgod, Criminal, ZiZc3) | Experimental. Nominal 720p internal target at 4K output. Patches both scaler paths; does not select the active upscaler. Use only one resolution patch; do not stack with complete profiles or output resolution patches. |
| 56 | 540p (Universal TAA2U/PSSR) | 2 | ViralDoom (HSgod, Criminal, ZiZc3) | Experimental. Nominal 540p internal target at 4K output. Patches both scaler paths; does not select the active upscaler. Use only one resolution patch; do not stack with complete profiles or output resolution patches. |
| 57 | 360p (Universal TAA2U/PSSR) | 2 | ViralDoom (HSgod, Criminal, ZiZc3) | Experimental. Nominal 360p internal target at 4K output. Patches both scaler paths; does not select the active upscaler. Use only one resolution patch; do not stack with complete profiles or output resolution patches. Below documented HSgod scale range; diagnostic only. |

</details>

<details>

<summary><strong>07 | Graphics Presets — 8 patches</strong></summary>

| ID | Patch | Writes | Author | Description / limitations |
|---:|---|---:|---|---|
| 58 | PS5 preset on PS5 Pro with PSSR | 22 | Criminal and Raul (PSSR variant) | Improves FPS for PS5 PRO users, but less so than the TAA patch. Enable only ONE preset patch |
| 59 | PS5 Preset on PS5 Pro with TAA | 44 | Criminal | Improves FPS for PS5 PRO users. Enable only ONE preset patch |
| 60 | HSgod v1.15 \| PS5 Pro \| 40 FPS \| 120 Hz display | 14 | HSgod (graphics); local XML conversion | Choose one HSgod preset. 40 FPS target; 60% internal scale; 120 Hz; stock output. Requires an active 120 Hz output signal. Legacy v1.15 XML preset includes FPS and/or resolution settings. Do not stack with complete profiles, FPS, resolution or output patches. Not updated to v1.20. |
| 61 | HSgod v1.15 \| PS5 Pro \| 60 FPS \| Balanced | 8 | HSgod (graphics); local XML conversion | Choose one HSgod preset. 60 FPS target; 55% internal scale; 60 Hz; stock output. Legacy v1.15 XML preset includes FPS and/or resolution settings. Do not stack with complete profiles, FPS, resolution or output patches. Not updated to v1.20. |
| 62 | HSgod v1.15 \| PS5 Pro \| 60 FPS \| Performance, half-res RT | 9 | HSgod (graphics); local XML conversion | Choose one HSgod preset. 60 FPS target; 50% internal scale; 60 Hz; stock output. Experimental half-resolution reflections for PS5 Pro. Legacy v1.15 XML preset includes FPS and/or resolution settings. Do not stack with complete profiles, FPS, resolution or output patches. Not updated to v1.20. |
| 63 | HSgod v1.15 \| PS5 \| 60 FPS \| 1440p monitor | 9 | HSgod (graphics); local XML conversion | Choose one HSgod preset. 60 FPS target; stock internal scale; 60 Hz; 1440p output. Legacy v1.15 XML preset includes FPS and/or resolution settings. Do not stack with complete profiles, FPS, resolution or output patches. Not updated to v1.20. |
| 64 | HSgod v1.15 \| PS5 \| 40 FPS \| 120 Hz display | 14 | HSgod (graphics); local XML conversion | Choose one HSgod preset. 40 FPS target; 55% internal scale; 120 Hz; stock output. Requires an active 120 Hz output signal. Legacy v1.15 XML preset includes FPS and/or resolution settings. Do not stack with complete profiles, FPS, resolution or output patches. Not updated to v1.20. |
| 65 | HSgod v1.15 \| PS5 \| 60 FPS \| Balanced | 8 | HSgod (graphics); local XML conversion | Choose one HSgod preset. 60 FPS target; 50% internal scale; 60 Hz; stock output. Legacy v1.15 XML preset includes FPS and/or resolution settings. Do not stack with complete profiles, FPS, resolution or output patches. Not updated to v1.20. |

</details>

<details>

<summary><strong>08 | Advanced Graphics Settings — 12 patches</strong></summary>

| ID | Patch | Writes | Author | Description / limitations |
|---:|---|---:|---|---|
| 66 | Low Directional Shadows | 1 | HSgod (XML adaptation by ViralDoom) | Experimental. Forces shadow map tier 1 (1280). |
| 67 | Low Soft Shadows | 1 | HSgod (XML adaptation by ViralDoom) | Experimental. Forces fast soft shadow filter. |
| 68 | Disable RT Shadows | 2 | HSgod (XML adaptation by ViralDoom) | Experimental. Disables RT dynamic and LOD light shadows. |
| 69 | Low Environment Reflections | 1 | HSgod (XML adaptation by ViralDoom) | Experimental. Reduces environment reflection map to 128. |
| 70 | Low Volumetrics | 2 | HSgod (XML adaptation by ViralDoom) | Experimental. Forces low raymarch and lighting tiers. |
| 71 | Low BVH Quality | 1 | HSgod (XML adaptation by ViralDoom) | Experimental. Forces BVH tier 0. |
| 72 | Half Resolution RT Reflections | 4 | HSgod (XML adaptation by ViralDoom) | Experimental. Forces all four GI tier readers to zero. PS5 Pro only. |
| 73 | LOD Scale 100% | 1 | HSgod (XML adaptation by ViralDoom) | Experimental. Fixed draw distance multiplier. Choose one LOD patch. |
| 74 | LOD Scale 75% | 1 | HSgod (XML adaptation by ViralDoom) | Experimental. Fixed draw distance multiplier. Choose one LOD patch. |
| 75 | LOD Scale 50% | 1 | HSgod (XML adaptation by ViralDoom) | Experimental. Fixed draw distance multiplier. Choose one LOD patch. |
| 76 | Low Screen-Space Shadow Samples | 4 | emporeoo | Experimental. Forces minimum screen-space shadow samples. Pattern-based patch; compatibility and unique match must be verified on the target executable. |
| 77 | Low Local Shadows | 2 | emporeoo | Experimental. Forces lowest local-shadow quality tier (no effect if already active). FPS impact untested. Pattern-based patch; verify compatibility and a unique match on the target executable. |

</details>

<details>

<summary><strong>09 | Upscaling Technology — 3 patches</strong></summary>

| ID | Patch | Writes | Author | Description / limitations |
|---:|---|---:|---|---|
| 78 | Force TAA2U on PS5 Pro | 1 | HSgod (XML adaptation by ViralDoom) | Experimental. Switches upscaler without selecting a full graphics preset. |
| 79 | 1440p Output | 3 | HSgod (XML adaptation by ViralDoom) | Experimental. Changes output buffer, not internal resolution. Do not combine with profiles during tests. |
| 80 | 1080p Output | 3 | HSgod (XML adaptation by ViralDoom) | Experimental. Changes output buffer, not internal resolution. Do not combine with profiles during tests. |

</details>

<details>

<summary><strong>10 | Visual Enhancements — 7 patches</strong></summary>

| ID | Patch | Writes | Author | Description / limitations |
|---:|---|---:|---|---|
| 81 | No Motion Blur | 2 | ZiZc3 | Fully disables motion blur. The in-game setting only lowers it, this removes it completely. |
| 82 | No Vignette | 2 | ZiZc3 | Removes the dark corners when driving fast or aiming. |
| 83 | No Dark Edges | 5 | OverkillLabs3 | Removes the dark shading at the top, bottom and sides of the screen, for a brighter, clearer picture. Not the vignette, so it works together with No Vignette. Research and patch by OverkillLabs3. |
| 84 | No depth of field | 1 | ZiZc3 | Turns off the depth of field blur, so the background stays sharp. |
| 85 | No lens flare | 3 | ZiZc3 | Removes lens flares from the sun and lights. |
| 86 | Ultrawide 21:9 | 3 | ZiZc3, Kemerd (VIctory) | For 21:9 ultrawide monitors: the game renders 21:9 squeezed into the 16:9 signal, and your monitor stretches it back to the full width. Set the monitor aspect ratio to Full wide / stretch. Use only one Ultrawide patch. |
| 87 | Ultrawide 32:9 | 3 | ZiZc3, Kemerd (VIctory) | For 32:9 ultrawide monitors: the game renders 32:9 squeezed into the 16:9 signal, and your monitor stretches it back to the full width. Set the monitor aspect ratio to Full wide / stretch. Use only one Ultrawide patch. |

</details>

<details>

<summary><strong>11 | Gameplay and Characters — 4 patches</strong></summary>

| ID | Patch | Writes | Author | Description / limitations |
|---:|---|---:|---|---|
| 88 | First person | 2 | ZiZc3 | Press R3 + D-pad Right to switch between first and third person. |
| 89 | No clothing | 5 | ZiZc3 | Hold D-pad Down + press R3: clothes off / back on. Works on Jason, Lucia, Mandy and Vicky. |
| 90 | Mandy replaces Lucia | 4 | ZiZc3 | Play as Mandy instead of Lucia, with her own face and default outfit. Works with new games and loaded saves. |
| 91 | Vicky replaces Lucia | 4 | ZiZc3 | Play as Vicky instead of Lucia, with her own face and default outfit. Just a model swap, expect bugs. Use Mandy or Vicky, not both. |

</details>

<details>

<summary><strong>12 | World and Traffic — 1 patches</strong></summary>

| ID | Patch | Writes | Author | Description / limitations |
|---:|---|---:|---|---|
| 92 | Reduced Moving Traffic (75% Multiplier) | 1 | emporeoo | Experimental. Reduces moving traffic; parked cars unchanged. Pattern-based patch; compatibility and unique match must be verified on the target executable. |

</details>

<details>

<summary><strong>13 | Cheats and Sandbox — 1 patches</strong></summary>

| ID | Patch | Writes | Author | Description / limitations |
|---:|---|---:|---|---|
| 93 | No Weapon Spread | 4 | PhialsBasement | Story mode only. Use a spare save. |

</details>

<details>

<summary><strong>14 | Fixes and Utilities — 8 patches</strong></summary>

| ID | Patch | Writes | Author | Description / limitations |
|---:|---|---:|---|---|
| 94 | In-game FPS counter (CPU and GPU in ms) | 7 | EizoVoid | Compact Native GTA VI HUD. FPS uses game frame intervals in per sec. CPU uses the game’s CPU-side frame-work timing in FPS-equivalent units in ms. GPU shows the original GPU timing estimate in ms. |
| 95 | Weather fix | 2 | ZiZc3, TaPiOn-, idarius | Fixes the weather getting stuck in winter (a game bug). The season now follows the story chapter, as Rockstar designed it, so rain, storms and fog come back. |
| 96 | Weather fix Classic | 7 | ZiZc3 | The first Weather fix (VI-Patch 1.4): rain, storms, fog and all seasons come back, without following the story chapters. Use this or Weather fix, not both. |
| 97 | Close Game error fix | 1 | EizoVoid | Enable Close Game error fix if GTA VI plays normally but hangs on the PS menu’s Close Game command after loading story progress. |
| 98 | Skip intro logos | 2 | ZiZc3 | Skips the Rockstar logo movie at startup. |
| 99 | Keep cheatsactive off when entering cheat codes. lets u AutoSave mission | 2 | EizoVoid | Tests mission saves by suppressing the cheatsactive context itself. The cheat effect and the separate stats calls still run. For a spare story slot. |
| 100 | Uncensored | 1 | ZiZc3 | For Australia/New Zealand copies: uses the normal uncut version of the game, including the content the AU/NZ version removes. Story mode only. The restored items have no inventory icon. |
| 101 | Autosave Every 5 Minutes | 2 | exploitizm (relocation by deFIATer) | Experimental. Triggers permitted autosaves every five minutes; retries after 30 seconds. Use a spare story save. |

</details>

## Compatibility and credits

Target: PPSA38500, game version 01.002.001, `eboot.bin`. Three Experimental entries use `AppVer="mask"` (Low Screen-Space Shadow Samples, Low Local Shadows and Reduced Moving Traffic); pattern matching is not evidence of support for other game versions. Verify unique matches before use. Legacy HSgod v1.15 presets remain legacy and are not updated to v1.20 in this XML.

ViralDoom is the compiler and custom-profile organizer. Original authors are credited individually above and in the XML metadata. Thanks to Criminal, Raul, ZiZc3, HSgod, OverkillLabs3, EizoVoid, PhialsBasement, emporeoo, exploitizm, deFIATer, Kemerd (VIctory), TaPiOn- and idarius.

Upstream references: [HSgod FPS Unlocker](https://github.com/HSgod/ps5-fpsunlocker-gta6), [HSgod configuration guide](https://github.com/HSgod/ps5-fpsunlocker-gta6/blob/main/SETUP.md), [ZiZc3 VI-Patch](https://github.com/ZiZc3/VI-Patch), [True-GTA](https://github.com/PhialsBasement/True-GTA), [deFIATer patch collection](https://github.com/deFIATer/ps-patch-miami-complete-edition).

Third-party patches may be subject to separate licenses. No blanket license or redistribution permission is asserted. Review upstream terms before distributing. This collection is unofficial and is not affiliated with Rockstar Games or Sony. No game binaries are included.
