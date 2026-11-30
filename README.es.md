# GTA VI Performance Profiles — v0.5

[English](README.md) | **Español**

**Ultra Performance. Performance. Balanced. Fidelity. Elige tu modo gráfico.**

Perfiles personalizados para PS5 y PS5 Pro, recopilados, ampliados y mantenidos por **ViralDoom**, a partir de patches comunitarios.

![Cuatro familias de perfiles](docs/es/profile-families.svg)

Los FPS y resoluciones son objetivos, no garantías. Standard es una selección, no una certificación de estabilidad.

## Descargas

> **Nota de versión:** los ZIP adjuntos a v0.5 son la distribución recomendada. El tag original se creó antes de sincronizar los XML desbloqueados en `main`; su archivo de código fuente no contiene esa revisión.

- **[Descargar Standard ZIP](https://github.com/ViralDoom/gta-vi-ps5-patches/releases/download/v0.5/standard.zip)**
- **[Descargar Experimental ZIP](https://github.com/ViralDoom/gta-vi-ps5-patches/releases/download/v0.5/experimental.zip)**
- [Release v0.5](https://github.com/ViralDoom/gta-vi-ps5-patches/releases/tag/v0.5) · [Historial v0.4](https://github.com/ViralDoom/gta-vi-ps5-patches/releases/tag/v0.4)
- [XML Standard](editions/standard/PPSA38500.xml)
- [XML Experimental](editions/experimental/PPSA38500.xml)

El XML de la raíz corresponde a la versión histórica v0.3. Instala solo una edición.

## Contenido

- [Ediciones y categorías](#ediciones-y-categorías)
- [Perfiles y gráficos](#perfiles-y-gráficos)
- [Resoluciones](#resoluciones)
- [Instalación y pruebas](#instalación-y-pruebas)
- [Edición Standard](#edición-standard)
- [Edición Experimental](#edición-experimental)
- [Créditos](#créditos)

## Ediciones y categorías

Standard: 50 patches, 30 perfiles, 6 categorías y 674 escrituras XML. Experimental: 101 patches, 44 perfiles, 15 categorías y 1355 escrituras. Experimental incluye Standard y 51 patches adicionales.

| Categoría | Standard | Experimental |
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


## Perfiles y gráficos

| Familia | Resolución interna | 60 Hz | 120 Hz |
|---|---|---|---|
| Ultra Performance | 720p | 60 FPS | Unlocked |
| Performance | 1080p | 60 FPS | 60 FPS |
| Balanced | 1296p | — | 40 FPS |
| Fidelity | 1440p | — | 40 FPS |

PS5 Base utiliza TAA2U. PS5 Pro permite PSSR o TAA2U y variantes Base Graphics y Pro Graphics. Base Graphics redirige el preset hacia el de PS5 Base; Pro Graphics evita esos redirects. La conservación de todas las funciones Pro con TAA2U requiere validación. No significa que se desactive todo el ray tracing.

| Variante | Redirects | Cambio independiente de escalador |
|---|---:|---:|
| Base + PSSR | 22 | 0 |
| Base + TAA2U | 44 | 0 |
| Pro + PSSR | 0 | 0 |
| Pro + TAA2U | 0 | 1 |

Las variantes Base no constituyen una comparación pura entre escaladores. El número de escrituras no mide calidad gráfica.

## Resoluciones

![Tabla Standard](docs/es/resolution-standard-table.svg)

![Tabla Experimental](docs/es/resolution-experimental-table.svg)

La escala lineal compara la altura con 2160p; los porcentajes de píxeles comparan ambas dimensiones. 956p (1700×956) es una alternativa alineada a 960p. 1188p pertenece solo a presets antiguos HSgod v1.15. Los patches de salida 1440p/1080p no equivalen a resolución interna.

Los siete benchmarks de PS5 Pro usan Base Graphics + TAA2U y salida de 120 Hz; varían la resolución entre 1440p y 360p. 360p está fuera del rango documentado de HSgod (25–100%). Los FPS desbloqueados no garantizan 120 FPS. Reducir resolución no aísla por sí solo la CPU.

Los perfiles 1620p, 1728p y 1800p modifican estructuras de memoria y pueden causar fallos. El XML estático no incluye las comprobaciones dinámicas del payload original. Son exclusivos de Experimental.

## Instalación y pruebas

1. Verifica PPSA38500, versión 01.002.001 y cargador compatible.
2. Respalda el XML y las partidas. Conserva el nombre PPSA38500.xml.
3. Importa el archivo mediante las instrucciones de tu cargador.
4. Cierra el juego y activa un solo perfil completo.
5. Ajusta 60/120 Hz según el perfil y verifica la salida. Los modos de 40 FPS requieren 120 Hz. Mantén salida 4K.
6. Reinicia el juego al cambiar de perfil. Para revertir, desactiva los patches y reinicia.

No combines perfiles con patches de FPS, resolución, preset o escalador. Usa solo un patch de ultrawide, personaje, clima o LOD por vez. No combines payloads que escriban las mismas direcciones. Prueba en modo historia sin conexión y con partidas de respaldo.

| FPS objetivo | Tiempo por cuadro | Refrescos a 120 Hz |
|---:|---:|---:|
| 30 | 33.33 ms | 4 |
| 40 | 25.00 ms | 3 |
| 60 | 16.67 ms | 2 |
| 120 | 8.33 ms | 1 |

**Ultra Performance:** diez perfiles a 720p; cinco con objetivo de 60 FPS a 60 Hz y cinco desbloqueados a 120 Hz (hasta 120 FPS, sin garantía). Dos para PS5 Base, cuatro PS5 Pro Base Graphics y cuatro PS5 Pro Pro Graphics. En una prueba preliminar en PS5 Pro se observaron picos de aproximadamente **70 FPS**; no se han documentado promedios, mínimos, configuración exacta ni repetibilidad. Validación de las demás variantes pendiente.

Las gráficas muestran relaciones matemáticas, no mediciones reales. Se aceptan capturas y benchmarks indicando consola, perfil, versión, salida, VRR, escena, duración, FPS y tiempos CPU/GPU. Repite cada escena al menos tres veces. Consulta la [documentación técnica completa en inglés](README.md) para las limitaciones detalladas.

Los nombres y las notas originales del índice se mantienen en inglés para coincidir con el XML.

## Edición Standard

[XML actual](editions/standard/PPSA38500.xml) · 50 patches

<details>

<summary><strong>Grand Theft Auto VI - 01 | Main Profiles - PS5 Base — 6 patches</strong></summary>

| ID | Patch | Escrituras | Autor | Descripción / limitaciones (EN) |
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

| ID | Patch | Escrituras | Autor | Descripción / limitaciones (EN) |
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

| ID | Patch | Escrituras | Autor | Descripción / limitaciones (EN) |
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

| ID | Patch | Escrituras | Autor | Descripción / limitaciones (EN) |
|---:|---|---:|---|---|
| 38 | First person | 2 | ZiZc3 | Press R3 + D-pad Right to switch between first and third person. |
| 39 | No clothing | 5 | ZiZc3 | Hold D-pad Down + press R3: clothes off / back on. Works on Jason, Lucia, Mandy and Vicky. |
| 40 | Mandy replaces Lucia | 4 | ZiZc3 | Play as Mandy instead of Lucia, with her own face and default outfit. Works with new games and loaded saves. |
| 41 | Vicky replaces Lucia | 4 | ZiZc3 | Play as Vicky instead of Lucia, with her own face and default outfit. Just a model swap, expect bugs. Use Mandy or Vicky, not both. |

</details>

<details>

<summary><strong>05 | Cheats and Sandbox — 1 patches</strong></summary>

| ID | Patch | Escrituras | Autor | Descripción / limitaciones (EN) |
|---:|---|---:|---|---|
| 42 | No Weapon Spread | 4 | PhialsBasement | Story mode only. Use a spare save. |

</details>

<details>

<summary><strong>06 | Fixes and Utilities — 8 patches</strong></summary>

| ID | Patch | Escrituras | Autor | Descripción / limitaciones (EN) |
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

## Edición Experimental

[XML actual](editions/experimental/PPSA38500.xml) · 101 patches

<details>

<summary><strong>Grand Theft Auto VI - 01 | Main Profiles - PS5 Base — 6 patches</strong></summary>

| ID | Patch | Escrituras | Autor | Descripción / limitaciones (EN) |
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

| ID | Patch | Escrituras | Autor | Descripción / limitaciones (EN) |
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

| ID | Patch | Escrituras | Autor | Descripción / limitaciones (EN) |
|---:|---|---:|---|---|
| 32 | Performance \| 60 FPS \| 900p \| TAA2U \| 60 Hz | 6 | ViralDoom (Criminal, Raul, ZiZc3, HSgod) | Experimental test build. PS5 Base only. 900p nominal internal target at 4K output. TAA2U. Stock Base graphics. 60 FPS target, not guaranteed. Disable forced 120 Hz. No explicit sync divisor. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. |
| 33 | Performance \| 60 FPS \| 900p \| TAA2U \| 120 Hz | 8 | ViralDoom (Criminal, Raul, ZiZc3, HSgod) | Experimental test build. PS5 Base only. 900p nominal internal target at 4K output. TAA2U. Stock Base graphics. 60 FPS target, not guaranteed. Enable forced 120 Hz and verify active 120 Hz output. Sync divisor 2. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. |

</details>

<details>

<summary><strong>04 | Experimental Profiles - PS5 Pro — 4 patches</strong></summary>

| ID | Patch | Escrituras | Autor | Descripción / limitaciones (EN) |
|---:|---|---:|---|---|
| 34 | Ultra Fidelity \| Stock FPS \| 1620p \| PSSR \| 60/120 Hz | 15 | ViralDoom (Criminal, Raul, ZiZc3, HSgod) | Experimental test build. PS5 Pro only. 1620p nominal internal target at 4K output. PSSR. Stock Pro graphics. Stock FPS control; may exceed 30 FPS. 60 or 120 Hz output; stock timing. High-risk static heap relocation; may crash. No runtime checks. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. |
| 35 | Ultra Fidelity \| 30 FPS \| 1728p \| PSSR \| 120 Hz | 17 | ViralDoom (Criminal, Raul, ZiZc3, HSgod) | Experimental test build. PS5 Pro only. 1728p nominal internal target at 4K output. PSSR. Stock Pro graphics. 30 FPS target, not guaranteed. Enable forced 120 Hz and verify active 120 Hz output. High-risk static heap relocation; may crash. No runtime checks. Sync divisor 4. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. |
| 36 | Ultra Fidelity \| 30 FPS \| 1800p \| PSSR \| 120 Hz | 17 | ViralDoom (Criminal, Raul, ZiZc3, HSgod) | Experimental test build. PS5 Pro only. 1800p nominal internal target at 4K output. PSSR. Stock Pro graphics. 30 FPS target, not guaranteed. Enable forced 120 Hz and verify active 120 Hz output. High-risk static heap relocation; may crash. No runtime checks. Sync divisor 4. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. |
| 37 | Performance Base \| 60 FPS \| 900p \| TAA2U \| 120 Hz | 52 | ViralDoom (Criminal, Raul, ZiZc3, HSgod) | Experimental test build. PS5 Pro only. 900p nominal internal target at 4K output. TAA2U. PS5 Base on Pro graphics. 60 FPS target, not guaranteed. Enable forced 120 Hz and verify active 120 Hz output. Sync divisor 2. Use one complete profile only. Cold launch. Do not stack FPS, resolution, preset or upscaler patches. |

</details>

<details>

<summary><strong>04B | Developer &amp; Benchmark - PS5 Pro — 7 patches</strong></summary>

| ID | Patch | Escrituras | Autor | Descripción / limitaciones (EN) |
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

| ID | Patch | Escrituras | Autor | Descripción / limitaciones (EN) |
|---:|---|---:|---|---|
| 45 | Unlock FPS \| 120 Hz | 5 | ViralDoom | Unlocks the frame rate up to a 120 FPS target. Requires a 120 Hz TV or monitor to display more than 60 FPS. Based on ZiZc3, Criminal and HSgod. Use only one FPS patch. |
| 46 | 60 FPS Target \| 60 Hz | 5 | ZiZc3, Criminal, HSgod | Targets 60 FPS. Frame rate may fluctuate. A 120 Hz TV is not required. Use only one FPS patch. |
| 47 | 60 FPS Locked \| 120 Hz | 7 | ViralDoom | Experimental 60 FPS lock. Requires a 120 Hz TV or monitor and forced 120 Hz in PS Patch System. Based on ZiZc3, Criminal and HSgod. Use only one FPS patch. |
| 48 | 40 FPS Locked \| 120 Hz | 7 | ZiZc3, Criminal, HSgod | Locks the frame rate to 40 FPS. Requires a 120 Hz TV or monitor and forced 120 Hz in PS Patch System. Use only one FPS patch. |
| 49 | 30 FPS Locked \| 120 Hz | 2 | ZiZc3, Criminal, HSgod | Experimental. Stock FPS control; sync divisor 4 at active 120 Hz. Do not combine with complete profiles or other FPS patches. Cold launch. |

</details>

<details>

<summary><strong>06 | Resolution — 8 patches</strong></summary>

| ID | Patch | Escrituras | Autor | Descripción / limitaciones (EN) |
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

| ID | Patch | Escrituras | Autor | Descripción / limitaciones (EN) |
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

| ID | Patch | Escrituras | Autor | Descripción / limitaciones (EN) |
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

| ID | Patch | Escrituras | Autor | Descripción / limitaciones (EN) |
|---:|---|---:|---|---|
| 78 | Force TAA2U on PS5 Pro | 1 | HSgod (XML adaptation by ViralDoom) | Experimental. Switches upscaler without selecting a full graphics preset. |
| 79 | 1440p Output | 3 | HSgod (XML adaptation by ViralDoom) | Experimental. Changes output buffer, not internal resolution. Do not combine with profiles during tests. |
| 80 | 1080p Output | 3 | HSgod (XML adaptation by ViralDoom) | Experimental. Changes output buffer, not internal resolution. Do not combine with profiles during tests. |

</details>

<details>

<summary><strong>10 | Visual Enhancements — 7 patches</strong></summary>

| ID | Patch | Escrituras | Autor | Descripción / limitaciones (EN) |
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

| ID | Patch | Escrituras | Autor | Descripción / limitaciones (EN) |
|---:|---|---:|---|---|
| 88 | First person | 2 | ZiZc3 | Press R3 + D-pad Right to switch between first and third person. |
| 89 | No clothing | 5 | ZiZc3 | Hold D-pad Down + press R3: clothes off / back on. Works on Jason, Lucia, Mandy and Vicky. |
| 90 | Mandy replaces Lucia | 4 | ZiZc3 | Play as Mandy instead of Lucia, with her own face and default outfit. Works with new games and loaded saves. |
| 91 | Vicky replaces Lucia | 4 | ZiZc3 | Play as Vicky instead of Lucia, with her own face and default outfit. Just a model swap, expect bugs. Use Mandy or Vicky, not both. |

</details>

<details>

<summary><strong>12 | World and Traffic — 1 patches</strong></summary>

| ID | Patch | Escrituras | Autor | Descripción / limitaciones (EN) |
|---:|---|---:|---|---|
| 92 | Reduced Moving Traffic (75% Multiplier) | 1 | emporeoo | Experimental. Reduces moving traffic; parked cars unchanged. Pattern-based patch; compatibility and unique match must be verified on the target executable. |

</details>

<details>

<summary><strong>13 | Cheats and Sandbox — 1 patches</strong></summary>

| ID | Patch | Escrituras | Autor | Descripción / limitaciones (EN) |
|---:|---|---:|---|---|
| 93 | No Weapon Spread | 4 | PhialsBasement | Story mode only. Use a spare save. |

</details>

<details>

<summary><strong>14 | Fixes and Utilities — 8 patches</strong></summary>

| ID | Patch | Escrituras | Autor | Descripción / limitaciones (EN) |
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

## Créditos

ViralDoom: recopilación, integración, diseño de perfiles y documentación. Los autores originales aparecen en el índice y en el XML. Gracias a Criminal, Raul, ZiZc3, HSgod, OverkillLabs3, EizoVoid, PhialsBasement, emporeoo, exploitizm, deFIATer, Kemerd (VIctory), TaPiOn- e idarius.

Consulta [fuentes originales](docs/UPSTREAM.md), [historial](CHANGELOG.md) y [documentación v0.3](docs/versions/v0.3.md). Tres entradas Experimental usan AppVer="mask"; verifica coincidencias únicas. No se afirma compatibilidad con otras versiones ni permiso general de redistribución. Revisa las licencias originales. Proyecto no oficial, sin afiliación con Rockstar Games ni Sony. No incluye binarios del juego.
