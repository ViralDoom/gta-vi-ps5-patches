# Upstream review — 2026-11-30

- [HSgod v1.20](https://github.com/HSgod/ps5-fpsunlocker-gta6/releases/tag/v1.20): automatic 120 Hz negotiation and fallback are runtime payload features; do not copy blindly into static XML. Legacy v1.15 presets retained.
- [ZiZc3 v1.7.5](https://github.com/ZiZc3/VI-Patch/releases/tag/v1.7.5): 23 XML entries; matched visual, gameplay, weather, and preset patches have identical ordered writes in v0.4. FOV and hidden settings are payload features, not included as new XML entries.
- [deFIATer v3.2](https://github.com/deFIATer/ps-patch-miami-complete-edition/releases/tag/v3.2): 40 mask-based entries and author-reported support for 01.002.002; candidate cheats and lighting tweaks require collision, compatibility and licensing review. Do not assume mask alone guarantees compatibility.
- [EizoVoid](https://github.com/Eizovoid/gta-vi-ps5-patches): 18 entries for 01.002.002; separate port needed. Existing 01.002.001 FPS counter and mission autosave writes match our XML. Weather and clothing variants differ from the selected ZiZc3 implementation.
- [emporeoo](https://github.com/emporeoo/miami): 10 mask-based entries; alternate first-person, lighting and FPS methods need comparison.
- [True-GTA](https://github.com/PhialsBasement/True-GTA): Max Criminal Profile, Low-Good Ending, No Advanced Trackers are candidates; No Weapon Spread already matches. GPL-3.0 licensing obligations require review before redistribution.

No upstream code is incorporated by this review. All new Ultra Performance profiles reuse existing 01.002.001 profile instructions and resolution constants. Hardware validation pending.
