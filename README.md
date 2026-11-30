# ViralDoom — GTA VI Expanded Patch Collection v0.3

**PS5 & PS5 Pro · PPSA38500 · Game version 01.002.001**

**107 patches · 46 complete profiles · 14 categories**

[Download v0.3 release](https://github.com/ViralDoom/gta-vi-ps5-patches/releases/tag/v0.3) · [Versioned XML](https://github.com/ViralDoom/gta-vi-ps5-patches/blob/v0.3/PPSA38500.xml) · [Profile comparison](docs/PROFILE_COMPARISON.md) · [Report a bug or benchmark](https://github.com/ViralDoom/gta-vi-ps5-patches/issues)

This is a community graphics, performance and gameplay patch collection. All FPS and internal resolutions are targets, not guaranteed results. Main profiles are starting points for testing, not certified stable configurations.

## Requirements

- PS5 or PS5 Pro with an already working, compatible homebrew/payload environment.
- GTA VI, Title ID PPSA38500, application version 01.002.001. Other versions are not supported by this XML.
- **Patch Manager payload:** [illusionyy/ps-patch-system](https://github.com/illusionyy/ps-patch-system) — [official payload downloads](https://github.com/illusionyy/ps-patch-system/releases). This is the XML patching system, not the optional general-purpose Payload Manager.
- Compatible ELF loader or existing payload launcher, FTP access for transferring the XML, and the console shortcut or a browser on the local network.
- 120 Hz display for profiles requiring 120 Hz. A 4K output signal is needed for the advertised internal scale targets.

## Installation and usage

1. Back up your saves and any existing PPSA38500.xml. Fully close the game.
2. Obtain the PS5 (Prospero) build of PS Patch System from its official releases. Use your working ELF loader (normally port 9021) or compatible payload launcher to start the PS5 payload, such as patch-bundle-loader-prospero.elf. The uncompressed Prospero bundle is an upstream alternative if decompression fails.
3. Download the versioned ViralDoom XML linked above. Using FTP, place it at `/data/user/patches/xml_prospero/PPSA38500.xml`. Create the directory if necessary; preserve the filename. Do not place native PS5 patches in xml_orbis.
4. Open Patch Manager using either method below:

   **Method A — Directly on PS5 (recommended)**
   - After loading the payload, return to the PS5 home screen and switch from Games to Media.
   - Open the Patch Manager shortcut created by PS Patch System.
   - To keep it accessible, highlight the shortcut, press Options on the controller, and select **Keep in Home**.
   - If the shortcut disappears, upstream recommends removing the existing shortcut and loading the payload again.

   **Method B — From a PC, phone or tablet (optional)**
   - Keep the patch payload running on the PS5 and connect both devices to the same local network.
   - Find the PS5 IP address under Settings > Network > Connection Status > View Connection Status.
   - On the other device, open `http://<PS5-IP>:23900` in a browser (for example, `http://192.168.1.100:23900`). Replace the example IP with your console's actual address.
   - The local console address is `http://127.0.0.1:23900`; do not use that loopback address on your PC.
   - Both methods access the same patch manager. A PC is not required to select patches from the console.
   - See the [official PS Patch System usage instructions](https://github.com/illusionyy/ps-patch-system#usage).
5. Locate GTA VI / PPSA38500 and select one profile for your console model. If the interface does not show the new XML, reload the patch system with the game closed.
6. Set Force 120 Hz as required by the selected profile and verify the actual display signal. Enable VRR if supported and report whether it is active. Save/apply the patch selection in the manager.
7. Launch the game and test. To change profiles, fully close the game first, disable the old profile, select the new one, and relaunch.

The payload's upstream documentation is the authority for loader and firmware compatibility; this collection does not certify support for every firmware or payload build.

## Choosing and combining patches

- Start with one complete Main Profile (categories 01–02). Categories 03–04 are experimental.
- Do not combine two complete profiles or stack overlapping FPS, resolution, upscaler or graphics preset patches. HSgod presets already bundle settings.
- Standalone patches (05–14) allow custom configurations. Start with one change at a time; only add independent modifications after testing.
- 40 FPS and locked 60 FPS profiles require their specified 120 Hz output; 60 FPS targets are not guarantees. 120 Hz is a display refresh rate, not a promise of 120 FPS.
- Internal rendering resolution and output resolution differ. Do not stack output overrides with profiles when comparing nominal resolutions.
- Ultra Fidelity changes memory allocation and may cause crashes. Use a spare save for gameplay, cheat and autosave experiments.
- To return to stock, disable all patches, close the game and relaunch. If problems persist, consult the [Patch System troubleshooting guide](https://github.com/illusionyy/ps-patch-system#troubleshooting).

## Complete patch catalog

The following tables list every entry in the repository XML, including its original description and author field. Descriptions reflect patch intent rather than independently verified performance. Vertical bars inside names are preserved.

### 01 | Main Profiles - PS5 Base (7)

| Patch | Description / usage | Credits (XML) |
|---|---|---|
| Performance \| 1080p \| 60 FPS \| 60 Hz \| TAA2U | Experimental test build. PS5 Base only. 1080p nominal internal target at 4K output. TAA2U. Stock Base graphics. 60 FPS target, not guaranteed. Disable forced 120 Hz.  No explicit sync divisor. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. | ViralDoom (Criminal, Raul, ZiZc3, HSgod) |
| Performance \| 1080p \| 60 FPS \| 120 Hz \| TAA2U | Experimental test build. PS5 Base only. 1080p nominal internal target at 4K output. TAA2U. Stock Base graphics. 60 FPS target, not guaranteed. Enable forced 120 Hz and verify active 120 Hz output.  Sync divisor 2. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. | ViralDoom (Criminal, Raul, ZiZc3, HSgod) |
| Performance \| 900p \| 60 FPS \| 60 Hz \| TAA2U | Experimental test build. PS5 Base only. 900p nominal internal target at 4K output. TAA2U. Stock Base graphics. 60 FPS target, not guaranteed. Disable forced 120 Hz.  No explicit sync divisor. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. | ViralDoom (Criminal, Raul, ZiZc3, HSgod) |
| Performance \| 900p \| 60 FPS \| 120 Hz \| TAA2U | Experimental test build. PS5 Base only. 900p nominal internal target at 4K output. TAA2U. Stock Base graphics. 60 FPS target, not guaranteed. Enable forced 120 Hz and verify active 120 Hz output.  Sync divisor 2. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. | ViralDoom (Criminal, Raul, ZiZc3, HSgod) |
| Ultra Performance \| 720p \| 60 FPS \| 60 Hz \| TAA2U | Experimental test build. PS5 Base only. 720p nominal internal target at 4K output. TAA2U. Stock Base graphics. 60 FPS target, not guaranteed. Disable forced 120 Hz.  No explicit sync divisor. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. | ViralDoom (Criminal, Raul, ZiZc3, HSgod) |
| Ultra Performance \| 720p \| 60 FPS \| 120 Hz \| TAA2U | Experimental test build. PS5 Base only. 720p nominal internal target at 4K output. TAA2U. Stock Base graphics. 60 FPS target, not guaranteed. Enable forced 120 Hz and verify active 120 Hz output.  Sync divisor 2. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. | ViralDoom (Criminal, Raul, ZiZc3, HSgod) |
| Balanced \| 1080p \| 40 FPS \| 120 Hz \| TAA2U | Experimental test build. PS5 Base only. 1080p nominal internal target at 4K output. TAA2U. Stock Base graphics. 40 FPS target, not guaranteed. Enable forced 120 Hz and verify active 120 Hz output.  Sync divisor 3. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. | ViralDoom (Criminal, Raul, ZiZc3, HSgod) |

### 02 | Main Profiles - PS5 Pro (15)

| Patch | Description / usage | Credits (XML) |
|---|---|---|
| Quality \| 1440p \| 40 FPS \| 120 Hz \| PSSR | Experimental test build. PS5 Pro only. 1440p nominal internal target at 4K output. PSSR. PS5 Base on Pro graphics. 40 FPS target, not guaranteed. Enable forced 120 Hz and verify active 120 Hz output.  Sync divisor 3. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. | ViralDoom (Criminal, Raul, ZiZc3, HSgod) |
| Quality \| 1440p \| 40 FPS \| 120 Hz \| TAA2U | Experimental test build. PS5 Pro only. 1440p nominal internal target at 4K output. TAA2U. PS5 Base on Pro graphics. 40 FPS target, not guaranteed. Enable forced 120 Hz and verify active 120 Hz output.  Sync divisor 3. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. | ViralDoom (Criminal, Raul, ZiZc3, HSgod) |
| Balanced \| 1296p \| 40 FPS \| 120 Hz \| PSSR | Experimental test build. PS5 Pro only. 1296p nominal internal target at 4K output. PSSR. PS5 Base on Pro graphics. 40 FPS target, not guaranteed. Enable forced 120 Hz and verify active 120 Hz output.  Sync divisor 3. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. | ViralDoom (Criminal, Raul, ZiZc3, HSgod) |
| Balanced \| 1080p \| 40 FPS \| 120 Hz \| PSSR | Experimental test build. PS5 Pro only. 1080p nominal internal target at 4K output. PSSR. PS5 Base on Pro graphics. 40 FPS target, not guaranteed. Enable forced 120 Hz and verify active 120 Hz output.  Sync divisor 3. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. | ViralDoom (Criminal, Raul, ZiZc3, HSgod) |
| Balanced Pro Graphics \| 1080p \| 40 FPS \| 120 Hz \| PSSR | Experimental test build. PS5 Pro only. 1080p nominal internal target at 4K output. PSSR. Stock Pro graphics. 40 FPS target, not guaranteed. Enable forced 120 Hz and verify active 120 Hz output.  Sync divisor 3. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. | ViralDoom (Criminal, Raul, ZiZc3, HSgod) |
| Performance \| 1440p \| 60 FPS \| 60 Hz \| TAA2U | Experimental test build. PS5 Pro only. 1440p nominal internal target at 4K output. TAA2U. PS5 Base on Pro graphics. 60 FPS target, not guaranteed. Disable forced 120 Hz.  No explicit sync divisor. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. | ViralDoom (Criminal, Raul, ZiZc3, HSgod) |
| Performance \| 1440p \| 60 FPS \| 120 Hz \| TAA2U | Experimental test build. PS5 Pro only. 1440p nominal internal target at 4K output. TAA2U. PS5 Base on Pro graphics. 60 FPS target, not guaranteed. Enable forced 120 Hz and verify active 120 Hz output.  Sync divisor 2. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. | ViralDoom (Criminal, Raul, ZiZc3, HSgod) |
| Performance \| 1296p \| 60 FPS \| 60 Hz \| TAA2U | Experimental test build. PS5 Pro only. 1296p nominal internal target at 4K output. TAA2U. PS5 Base on Pro graphics. 60 FPS target, not guaranteed. Disable forced 120 Hz.  No explicit sync divisor. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. | ViralDoom (Criminal, Raul, ZiZc3, HSgod) |
| Performance \| 1296p \| 60 FPS \| 120 Hz \| TAA2U | Experimental test build. PS5 Pro only. 1296p nominal internal target at 4K output. TAA2U. PS5 Base on Pro graphics. 60 FPS target, not guaranteed. Enable forced 120 Hz and verify active 120 Hz output.  Sync divisor 2. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. | ViralDoom (Criminal, Raul, ZiZc3, HSgod) |
| Performance \| 1188p \| 60 FPS \| 60 Hz \| TAA2U | Experimental test build. PS5 Pro only. 1188p nominal internal target at 4K output. TAA2U. PS5 Base on Pro graphics. 60 FPS target, not guaranteed. Disable forced 120 Hz.  No explicit sync divisor. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. | ViralDoom (Criminal, Raul, ZiZc3, HSgod) |
| Performance \| 1188p \| 60 FPS \| 120 Hz \| TAA2U | Experimental test build. PS5 Pro only. 1188p nominal internal target at 4K output. TAA2U. PS5 Base on Pro graphics. 60 FPS target, not guaranteed. Enable forced 120 Hz and verify active 120 Hz output.  Sync divisor 2. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. | ViralDoom (Criminal, Raul, ZiZc3, HSgod) |
| Performance \| 1080p \| 60 FPS \| 60 Hz \| TAA2U | Experimental test build. PS5 Pro only. 1080p nominal internal target at 4K output. TAA2U. PS5 Base on Pro graphics. 60 FPS target, not guaranteed. Disable forced 120 Hz.  No explicit sync divisor. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. | ViralDoom (Criminal, Raul, ZiZc3, HSgod) |
| Performance \| 1080p \| 60 FPS \| 120 Hz \| TAA2U | Experimental test build. PS5 Pro only. 1080p nominal internal target at 4K output. TAA2U. PS5 Base on Pro graphics. 60 FPS target, not guaranteed. Enable forced 120 Hz and verify active 120 Hz output.  Sync divisor 2. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. | ViralDoom (Criminal, Raul, ZiZc3, HSgod) |
| Performance \| 1080p \| 60 FPS \| 60 Hz \| PSSR | Experimental test build. PS5 Pro only. 1080p nominal internal target at 4K output. PSSR. PS5 Base on Pro graphics. 60 FPS target, not guaranteed. Disable forced 120 Hz.  No explicit sync divisor. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. | ViralDoom (Criminal, Raul, ZiZc3, HSgod) |
| Performance \| 1080p \| 60 FPS \| 120 Hz \| PSSR | Experimental test build. PS5 Pro only. 1080p nominal internal target at 4K output. PSSR. PS5 Base on Pro graphics. 60 FPS target, not guaranteed. Enable forced 120 Hz and verify active 120 Hz output.  Sync divisor 2. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. | ViralDoom (Criminal, Raul, ZiZc3, HSgod) |

### 03 | Experimental Profiles - PS5 Base (1)

| Patch | Description / usage | Credits (XML) |
|---|---|---|
| Quality \| 1440p \| 40 FPS \| 120 Hz \| TAA2U | Experimental test build. PS5 Base only. 1440p nominal internal target at 4K output. TAA2U. Stock Base graphics. 40 FPS target, not guaranteed. Enable forced 120 Hz and verify active 120 Hz output.  Sync divisor 3. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. | ViralDoom (Criminal, Raul, ZiZc3, HSgod) |

### 04 | Experimental Profiles - PS5 Pro (23)

| Patch | Description / usage | Credits (XML) |
|---|---|---|
| Fidelity Locked \| Stock Res. \| 30 FPS \| 120 Hz \| PSSR | Experimental test build. PS5 Pro only. Stock internal resolution at 4K output. PSSR. Stock Pro graphics. 30 FPS target, not guaranteed. Enable forced 120 Hz and verify active 120 Hz output. Stock resolution (1440p nominal, not forced); divisor 4. No heap expansion. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. | ViralDoom (Criminal, Raul, ZiZc3, HSgod) |
| Ultra Fidelity \| 1620p \| Stock FPS \| 60/120 Hz \| PSSR | Experimental test build. PS5 Pro only. 1620p nominal internal target at 4K output. PSSR. Stock Pro graphics. Stock FPS control; may exceed 30 FPS. 60 or 120 Hz output; stock timing. High-risk static heap relocation; may crash. No runtime checks. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. | ViralDoom (Criminal, Raul, ZiZc3, HSgod) |
| Ultra Fidelity Locked \| 1620p \| 30 FPS \| 120 Hz \| PSSR | Experimental test build. PS5 Pro only. 1620p nominal internal target at 4K output. PSSR. Stock Pro graphics. 30 FPS target, not guaranteed. Enable forced 120 Hz and verify active 120 Hz output. High-risk static heap relocation; may crash. No runtime checks. Sync divisor 4. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. | ViralDoom (Criminal, Raul, ZiZc3, HSgod) |
| Ultra Fidelity Locked \| 1728p \| 30 FPS \| 120 Hz \| PSSR | Experimental test build. PS5 Pro only. 1728p nominal internal target at 4K output. PSSR. Stock Pro graphics. 30 FPS target, not guaranteed. Enable forced 120 Hz and verify active 120 Hz output. High-risk static heap relocation; may crash. No runtime checks. Sync divisor 4. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. | ViralDoom (Criminal, Raul, ZiZc3, HSgod) |
| Ultra Fidelity Locked \| 1800p \| 30 FPS \| 120 Hz \| PSSR | Experimental test build. PS5 Pro only. 1800p nominal internal target at 4K output. PSSR. Stock Pro graphics. 30 FPS target, not guaranteed. Enable forced 120 Hz and verify active 120 Hz output. High-risk static heap relocation; may crash. No runtime checks. Sync divisor 4. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. | ViralDoom (Criminal, Raul, ZiZc3, HSgod) |
| Quality Optimized \| 1440p \| 40 FPS \| 120 Hz \| PSSR | Experimental test build. PS5 Pro only. 1440p nominal internal target at 4K output. PSSR. PS5 Base on Pro graphics. 40 FPS target, not guaranteed. Enable forced 120 Hz and verify active 120 Hz output. Reduced environment reflections, volumetrics and BVH. Sync divisor 3. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. | ViralDoom (Criminal, Raul, ZiZc3, HSgod) |
| Quality Extreme \| 1440p \| 40 FPS \| 120 Hz \| PSSR | Experimental test build. PS5 Pro only. 1440p nominal internal target at 4K output. PSSR. PS5 Base on Pro graphics. 40 FPS target, not guaranteed. Enable forced 120 Hz and verify active 120 Hz output. Reduced environment reflections, volumetrics, BVH and directional/soft/RT shadows. Sync divisor 3. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. | ViralDoom (Criminal, Raul, ZiZc3, HSgod) |
| Quality Optimized \| 1440p \| 40 FPS \| 120 Hz \| TAA2U | Experimental test build. PS5 Pro only. 1440p nominal internal target at 4K output. TAA2U. PS5 Base on Pro graphics. 40 FPS target, not guaranteed. Enable forced 120 Hz and verify active 120 Hz output. Reduced environment reflections, volumetrics and BVH. Sync divisor 3. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. | ViralDoom (Criminal, Raul, ZiZc3, HSgod) |
| Balanced Optimized \| 1296p \| 40 FPS \| 120 Hz \| PSSR | Experimental test build. PS5 Pro only. 1296p nominal internal target at 4K output. PSSR. PS5 Base on Pro graphics. 40 FPS target, not guaranteed. Enable forced 120 Hz and verify active 120 Hz output. Reduced environment reflections, volumetrics and BVH. Sync divisor 3. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. | ViralDoom (Criminal, Raul, ZiZc3, HSgod) |
| Balanced \| 1296p \| 40 FPS \| 120 Hz \| TAA2U | Experimental test build. PS5 Pro only. 1296p nominal internal target at 4K output. TAA2U. PS5 Base on Pro graphics. 40 FPS target, not guaranteed. Enable forced 120 Hz and verify active 120 Hz output.  Sync divisor 3. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. | ViralDoom (Criminal, Raul, ZiZc3, HSgod) |
| Balanced Optimized \| 1080p \| 40 FPS \| 120 Hz \| PSSR | Experimental test build. PS5 Pro only. 1080p nominal internal target at 4K output. PSSR. PS5 Base on Pro graphics. 40 FPS target, not guaranteed. Enable forced 120 Hz and verify active 120 Hz output. Reduced environment reflections, volumetrics and BVH. Sync divisor 3. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. | ViralDoom (Criminal, Raul, ZiZc3, HSgod) |
| Balanced \| 1080p \| 40 FPS \| 120 Hz \| TAA2U | Experimental test build. PS5 Pro only. 1080p nominal internal target at 4K output. TAA2U. PS5 Base on Pro graphics. 40 FPS target, not guaranteed. Enable forced 120 Hz and verify active 120 Hz output.  Sync divisor 3. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. | ViralDoom (Criminal, Raul, ZiZc3, HSgod) |
| Performance Optimized \| 1440p \| 60 FPS \| 120 Hz \| TAA2U | Experimental test build. PS5 Pro only. 1440p nominal internal target at 4K output. TAA2U. PS5 Base on Pro graphics. 60 FPS target, not guaranteed. Enable forced 120 Hz and verify active 120 Hz output. Reduced environment reflections, volumetrics and BVH. Sync divisor 2. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. | ViralDoom (Criminal, Raul, ZiZc3, HSgod) |
| Performance Extreme \| 1440p \| 60 FPS \| 120 Hz \| TAA2U | Experimental test build. PS5 Pro only. 1440p nominal internal target at 4K output. TAA2U. PS5 Base on Pro graphics. 60 FPS target, not guaranteed. Enable forced 120 Hz and verify active 120 Hz output. Reduced environment reflections, volumetrics, BVH and directional/soft/RT shadows. Sync divisor 2. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. | ViralDoom (Criminal, Raul, ZiZc3, HSgod) |
| Performance Optimized \| 1080p \| 60 FPS \| 120 Hz \| TAA2U | Experimental test build. PS5 Pro only. 1080p nominal internal target at 4K output. TAA2U. PS5 Base on Pro graphics. 60 FPS target, not guaranteed. Enable forced 120 Hz and verify active 120 Hz output. Reduced environment reflections, volumetrics and BVH. Sync divisor 2. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. | ViralDoom (Criminal, Raul, ZiZc3, HSgod) |
| Performance Extreme \| 1080p \| 60 FPS \| 120 Hz \| TAA2U | Experimental test build. PS5 Pro only. 1080p nominal internal target at 4K output. TAA2U. PS5 Base on Pro graphics. 60 FPS target, not guaranteed. Enable forced 120 Hz and verify active 120 Hz output. Reduced environment reflections, volumetrics, BVH and directional/soft/RT shadows. Sync divisor 2. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. | ViralDoom (Criminal, Raul, ZiZc3, HSgod) |
| Performance \| 900p \| 60 FPS \| 120 Hz \| TAA2U | Experimental test build. PS5 Pro only. 900p nominal internal target at 4K output. TAA2U. PS5 Base on Pro graphics. 60 FPS target, not guaranteed. Enable forced 120 Hz and verify active 120 Hz output.  Sync divisor 2. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. | ViralDoom (Criminal, Raul, ZiZc3, HSgod) |
| Ultra Performance \| 720p \| 60 FPS \| 120 Hz \| TAA2U | Experimental test build. PS5 Pro only. 720p nominal internal target at 4K output. TAA2U. PS5 Base on Pro graphics. 60 FPS target, not guaranteed. Enable forced 120 Hz and verify active 120 Hz output.  Sync divisor 2. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. | ViralDoom (Criminal, Raul, ZiZc3, HSgod) |
| Ultra Performance \| 720p \| 60 FPS \| 60 Hz \| TAA2U | Experimental test build. PS5 Pro only. 720p nominal internal target at 4K output. TAA2U. PS5 Base on Pro graphics. 60 FPS target, not guaranteed. Disable forced 120 Hz.  No explicit sync divisor. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. | ViralDoom (Criminal, Raul, ZiZc3, HSgod) |
| Benchmark GPU \| 1440p \| Unlocked (120 FPS target) \| 120 Hz \| TAA2U | Experimental test build. PS5 Pro only. 1440p nominal internal target at 4K output. TAA2U. PS5 Base on Pro graphics. Unlocked up to 120 FPS target, not guaranteed. Enable forced 120 Hz and verify active 120 Hz output.  Unlocked up to 120 FPS target, not unlimited. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. | ViralDoom (Criminal, Raul, ZiZc3, HSgod) |
| Benchmark Balanced \| 1080p \| Unlocked (120 FPS target) \| 120 Hz \| TAA2U | Experimental test build. PS5 Pro only. 1080p nominal internal target at 4K output. TAA2U. PS5 Base on Pro graphics. Unlocked up to 120 FPS target, not guaranteed. Enable forced 120 Hz and verify active 120 Hz output.  Unlocked up to 120 FPS target, not unlimited. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. | ViralDoom (Criminal, Raul, ZiZc3, HSgod) |
| Benchmark CPU \| 360p \| Unlocked (120 FPS target) \| 120 Hz \| TAA2U | Experimental test build. PS5 Pro only. 360p nominal internal target at 4K output. TAA2U. PS5 Base on Pro graphics. Unlocked up to 120 FPS target, not guaranteed. Enable forced 120 Hz and verify active 120 Hz output.  Unlocked up to 120 FPS target, not unlimited. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. | ViralDoom (Criminal, Raul, ZiZc3, HSgod) |
| Unlocked Performance \| 720p \| Unlocked (120 FPS target) \| 120 Hz \| TAA2U | Experimental test build. PS5 Pro only. 720p nominal internal target at 4K output. TAA2U. PS5 Base on Pro graphics. Unlocked up to 120 FPS target, not guaranteed. Enable forced 120 Hz and verify active 120 Hz output.  Unlocked up to 120 FPS target, not unlimited. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. | ViralDoom (Criminal, Raul, ZiZc3, HSgod) |

### 05 | Frame Rate (4)

| Patch | Description / usage | Credits (XML) |
|---|---|---|
| Unlock FPS | Unlocks the frame rate up to a 120 FPS target. Requires a 120 Hz TV or monitor to display more than 60 FPS. Based on ZiZc3, Criminal and HSgod. Use only one FPS patch. | ViralDoom |
| 60 FPS | Targets 60 FPS. Frame rate may fluctuate. A 120 Hz TV is not required. Use only one FPS patch. | ZiZc3, Criminal, HSgod |
| 60 FPS Locked | Experimental 60 FPS lock. Requires a 120 Hz TV or monitor and forced 120 Hz in PS Patch System. Based on ZiZc3, Criminal and HSgod. Use only one FPS patch. | ViralDoom |
| 40 FPS Locked | Locks the frame rate to 40 FPS. Requires a 120 Hz TV or monitor and forced 120 Hz in PS Patch System. Use only one FPS patch. | ZiZc3, Criminal, HSgod |

### 06 | Resolution (13)

| Patch | Description / usage | Credits (XML) |
|---|---|---|
| 1080p | Renders at 1080p instead of 1440p. Works on its own (30 FPS) or together with 60 FPS. | ZiZc3, HSgod |
| 1080p (TAA/PSSR) | Reduces internal resolution to 1080p on PS5 and PS5 Pro. Supports TAA and PSSR. Use only one resolution patch. | ZiZc3, HSgod (Combined by ViralDoom) |
| 1080p (PSSR only) | Experimental. Fixed internal scale relative to 4K. Choose one resolution patch. | ZiZc3, HSgod (XML adaptation by ViralDoom) |
| 960p (Universal TAA/PSSR) | Experimental. Fixed internal scale relative to 4K. Choose one resolution patch. | ZiZc3, HSgod (XML adaptation by ViralDoom) |
| 900p (Universal TAA/PSSR) | Experimental. Fixed internal scale relative to 4K. Choose one resolution patch. | ZiZc3, HSgod (XML adaptation by ViralDoom) |
| 720p | Renders at 720p instead of 1440p, for a steadier 60 FPS on a base PS5 (softer picture). Use it together with 60 FPS. Use this OR 1080p, not both. | ZiZc3, HSgod |
| 720p (Universal TAA/PSSR) | Experimental. Fixed internal scale relative to 4K. Choose one resolution patch. | ZiZc3, HSgod (XML adaptation by ViralDoom) |
| 540p | Lowers internal resolution to 540p for higher FPS. Reduced image quality. Based on ZiZc3 and HSgod. Use only one resolution patch. | ViralDoom |
| 540p (Universal TAA/PSSR) | Experimental. Fixed internal scale relative to 4K. Choose one resolution patch. | ZiZc3, HSgod (XML adaptation by ViralDoom) |
| 480p | Experimental 480p resolution for higher FPS. Very low image quality. Based on ZiZc3 and HSgod. Use only one resolution patch. | ViralDoom |
| 480p (Universal TAA/PSSR) | Experimental. Fixed internal scale relative to 4K. Choose one resolution patch. | ZiZc3, HSgod (XML adaptation by ViralDoom) |
| 360p | Experimental 360p resolution for FPS benchmarking. Extremely low image quality. Based on ZiZc3 and HSgod. Use only one resolution patch. | ViralDoom |
| 360p (Universal TAA/PSSR) | Experimental. Fixed internal scale relative to 4K. Choose one resolution patch. | ZiZc3, HSgod (XML adaptation by ViralDoom) |

### 07 | Graphics Presets (8)

| Patch | Description / usage | Credits (XML) |
|---|---|---|
| PS5 preset on PS5 Pro with PSSR | Improves FPS for PS5 PRO users, but less so than the TAA patch. Enable only ONE preset patch | Criminal and Raul (PSSR variant) |
| PS5 Preset on PS5 Pro with TAA | Improves FPS for PS5 PRO users. Enable only ONE preset patch | Criminal |
| HSgod v1.15 \| PS5 Pro \| 40 FPS \| 120 Hz display | Choose one HSgod preset. 40 FPS target; 60% internal scale; 120 Hz; stock output. Requires an active 120 Hz output signal. | HSgod (graphics); local XML conversion |
| HSgod v1.15 \| PS5 Pro \| 60 FPS \| Balanced | Choose one HSgod preset. 60 FPS target; 55% internal scale; 60 Hz; stock output. | HSgod (graphics); local XML conversion |
| HSgod v1.15 \| PS5 Pro \| 60 FPS \| Performance, half-res RT | Choose one HSgod preset. 60 FPS target; 50% internal scale; 60 Hz; stock output. Experimental half-resolution reflections for PS5 Pro. | HSgod (graphics); local XML conversion |
| HSgod v1.15 \| PS5 \| 60 FPS \| 1440p monitor | Choose one HSgod preset. 60 FPS target; stock internal scale; 60 Hz; 1440p output. | HSgod (graphics); local XML conversion |
| HSgod v1.15 \| PS5 \| 40 FPS \| 120 Hz display | Choose one HSgod preset. 40 FPS target; 55% internal scale; 120 Hz; stock output. Requires an active 120 Hz output signal. | HSgod (graphics); local XML conversion |
| HSgod v1.15 \| PS5 \| 60 FPS \| Balanced | Choose one HSgod preset. 60 FPS target; 50% internal scale; 60 Hz; stock output. | HSgod (graphics); local XML conversion |

### 08 | Advanced Graphics Settings (12)

| Patch | Description / usage | Credits (XML) |
|---|---|---|
| Low Directional Shadows | Experimental. Forces shadow map tier 1 (1280). | HSgod (XML adaptation by ViralDoom) |
| Low Soft Shadows | Experimental. Forces fast soft shadow filter. | HSgod (XML adaptation by ViralDoom) |
| Disable RT Shadows | Experimental. Disables RT dynamic and LOD light shadows. | HSgod (XML adaptation by ViralDoom) |
| Low Environment Reflections | Experimental. Reduces environment reflection map to 128. | HSgod (XML adaptation by ViralDoom) |
| Low Volumetrics | Experimental. Forces low raymarch and lighting tiers. | HSgod (XML adaptation by ViralDoom) |
| Low BVH Quality | Experimental. Forces BVH tier 0. | HSgod (XML adaptation by ViralDoom) |
| Half Resolution RT Reflections | Experimental. Forces all four GI tier readers to zero. PS5 Pro only. | HSgod (XML adaptation by ViralDoom) |
| LOD Scale 100% | Experimental. Fixed draw distance multiplier. Choose one LOD patch. | HSgod (XML adaptation by ViralDoom) |
| LOD Scale 75% | Experimental. Fixed draw distance multiplier. Choose one LOD patch. | HSgod (XML adaptation by ViralDoom) |
| LOD Scale 50% | Experimental. Fixed draw distance multiplier. Choose one LOD patch. | HSgod (XML adaptation by ViralDoom) |
| Low Screen-Space Shadow Samples | Experimental. Forces minimum screen-space shadow samples. | emporeoo |
| Low Local Shadows | Experimental. Forces lowest local-shadow tier. | emporeoo |

### 09 | Upscaling Technology (3)

| Patch | Description / usage | Credits (XML) |
|---|---|---|
| Force TAA2U on PS5 Pro | Experimental. Switches upscaler without selecting a full graphics preset. | HSgod (XML adaptation by ViralDoom) |
| 1440p Output | Experimental. Changes output buffer, not internal resolution. Do not combine with profiles during tests. | HSgod (XML adaptation by ViralDoom) |
| 1080p Output | Experimental. Changes output buffer, not internal resolution. Do not combine with profiles during tests. | HSgod (XML adaptation by ViralDoom) |

### 10 | Visual Enhancements (7)

| Patch | Description / usage | Credits (XML) |
|---|---|---|
| No Motion Blur | Fully disables motion blur. The in-game setting only lowers it, this removes it completely. | ZiZc3 |
| No Vignette | Removes the dark corners when driving fast or aiming. | ZiZc3 |
| No Dark Edges | Removes the dark shading at the top, bottom and sides of the screen, for a brighter, clearer picture. Not the vignette, so it works together with No Vignette. Research and patch by OverkillLabs3. | OverkillLabs3 |
| No depth of field | Turns off the depth of field blur, so the background stays sharp. | ZiZc3 |
| No lens flare | Removes lens flares from the sun and lights. | ZiZc3 |
| Ultrawide 21:9 | For 21:9 ultrawide monitors: the game renders 21:9 squeezed into the 16:9 signal, and your monitor stretches it back to the full width. Set the monitor aspect ratio to Full wide / stretch. Use only one Ultrawide patch. | ZiZc3, Kemerd (VIctory) |
| Ultrawide 32:9 | For 32:9 ultrawide monitors: the game renders 32:9 squeezed into the 16:9 signal, and your monitor stretches it back to the full width. Set the monitor aspect ratio to Full wide / stretch. Use only one Ultrawide patch. | ZiZc3, Kemerd (VIctory) |

### 11 | Gameplay and Characters (4)

| Patch | Description / usage | Credits (XML) |
|---|---|---|
| First person | Press R3 + D-pad Right to switch between first and third person. | ZiZc3 |
| No clothing | Hold D-pad Down + press R3: clothes off / back on. Works on Jason, Lucia, Mandy and Vicky. | ZiZc3 |
| Mandy replaces Lucia | Play as Mandy instead of Lucia, with her own face and default outfit. Works with new games and loaded saves. | ZiZc3 |
| Vicky replaces Lucia | Play as Vicky instead of Lucia, with her own face and default outfit. Just a model swap, expect bugs. Use Mandy or Vicky, not both. | ZiZc3 |

### 12 | World and Traffic (1)

| Patch | Description / usage | Credits (XML) |
|---|---|---|
| Reduced Moving Traffic (75% Multiplier) | Experimental. Reduces moving traffic; parked cars unchanged. | emporeoo |

### 13 | Cheats and Sandbox (1)

| Patch | Description / usage | Credits (XML) |
|---|---|---|
| No Weapon Spread | Story mode only. Use a spare save. | PhialsBasement |

### 14 | Fixes and Utilities (8)

| Patch | Description / usage | Credits (XML) |
|---|---|---|
| In-game FPS counter (CPU and GPU in ms) | Compact Native GTA VI HUD. FPS uses game frame intervals in per sec. CPU uses the game’s CPU-side frame-work timing in FPS-equivalent units in ms. GPU shows the original GPU timing estimate in ms. | EizoVoid |
| Weather fix | Fixes the weather getting stuck in winter (a game bug). The season now follows the story chapter, as Rockstar designed it, so rain, storms and fog come back. | ZiZc3, TaPiOn-, idarius |
| Weather fix Classic | The first Weather fix (VI-Patch 1.4): rain, storms, fog and all seasons come back, without following the story chapters. Use this or Weather fix, not both. | ZiZc3 |
| Close Game error fix | Enable Close Game error fix if GTA VI plays normally but hangs on the PS menu’s Close Game command after loading story progress. | EizoVoid |
| Skip intro logos | Skips the Rockstar logo movie at startup. | ZiZc3 |
| Keep cheatsactive off when entering cheat codes. lets u AutoSave mission | Tests mission saves by suppressing the cheatsactive context itself. The cheat effect and the separate stats calls still run. For a spare story slot. | EizoVoid |
| Uncensored | For Australia/New Zealand copies: uses the normal uncut version of the game, including the content the AU/NZ version removes. Story mode only. The restored items have no inventory icon. | ZiZc3 |
| Autosave Every 5 Minutes | Experimental. Triggers permitted autosaves every five minutes; retries after 30 seconds. Use a spare story save. | exploitizm (relocation by deFIATer) |

## Community testing

Report console model, exact profile, game version, output resolution, refresh rate, Force 120 Hz, VRR, FPS min/average/max, CPU/GPU frame times, location, duration, artifacts and crashes via [Issues](https://github.com/ViralDoom/gta-vi-ps5-patches/issues). Include screenshots or video if available. Avoid posting personal information.

## Credits and licensing

ViralDoom — compilation, custom profiles, organization and testing. Thanks to Criminal, Raul, ZiZc3, HSgod, EizoVoid, OverkillLabs3 and all original patch developers. Special thanks to illusionyy for PS Patch System.

See [upstream sources and licensing review](docs/UPSTREAM.md). Third-party contributions remain subject to their applicable terms; not all licenses have been independently confirmed. No blanket license is asserted for this compilation.
