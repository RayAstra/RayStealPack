<p align="center">
  <img src="docs/assets/banner.png" alt="RayStealPack Banner" width="100%" />
</p>

<h1 align="center">
  <img src="docs/assets/icon.png" alt="RayStealPack Icon" width="32" align="absmiddle" />
  RayStealPack
</h1>

<p align="center">
  Companion resource pack for the <a href="https://rayastra.github.io/RaySteal/"><strong>RaySteal</strong></a> Lifesteal plugin.<br />
  <a href="https://rayastra.github.io/RayStealPack/"><strong>Documentation &amp; Live Recipes</strong></a> ·
  <a href="https://github.com/RayAstra/RayStealPack/releases">Releases</a> ·
  <a href="https://github.com/RayAstra/RayStealPack/issues">Issues</a> ·
  <a href="https://github.com/RayAstra/RayStealPack/discussions">Discussions</a>
</p>

> Documentation and issue tracker only — no raw resource pack source files or ZIP archives are hosted in this repository.

## Overview

**RayStealPack** gives RaySteal's custom Lifesteal items crisp, halo-free artwork across **Minecraft Java Edition 1.20.5 – 26.4.1** in a single download while leaving vanilla items, blocks, mobs, and menus untouched.

| Item | Base Item | Custom Model Data | Effect | Default in RaySteal |
| :--- | :--- | :--- | :--- | :--- |
| **Heart** | `RED_DYE` | `1001` | +1 permanent heart | Enabled |
| **Revival Totem** | `TOTEM_OF_UNDYING` | `1002` | Opens the revival menu | Enabled |
| **Greater Heart** | `NETHER_STAR` | `1003` | +2 permanent hearts | Optional tier (`enabled: false`) |
| **Mythic Heart** | `ECHO_SHARD` | `1004` | +5 permanent hearts | Optional tier (`enabled: false`) |

## Actual Crafting Recipes (RaySteal Defaults)

View the visual 3×3 crafting grids with interactive style preview on the **[GitHub Pages site](https://rayastra.github.io/RayStealPack/#recipes)**.

- **Heart** (`crafting.heart-recipe`, enabled by default):
  - Top: Diamond Block · Gold Block · Diamond Block
  - Mid: Gold Block · Nether Star · Gold Block
  - Bot: Diamond Block · Gold Block · Diamond Block
- **Revival Totem** (`crafting.revive-recipe`, enabled by default):
  - Top: *(empty)* · Emerald Block · *(empty)*
  - Mid: Diamond Block · Totem of Undying · Diamond Block
  - Bot: *(empty)* · Netherite Block · *(empty)*
- **Greater Heart** (`items.heart-tiers.greater.recipe`, optional tier):
  - Top: Red Dye · Gold Block · Red Dye
  - Mid: Gold Block · Nether Star · Gold Block
  - Bot: Red Dye · Gold Block · Red Dye
- **Mythic Heart** (`items.heart-tiers.mythic`, optional tier):
  - No default crafting recipe (`enable-recipe: false`). Obtain via `/rs giveheart <player> 1 mythic` or define a custom recipe in `config.yml`.

## Optional Add-ons

Place any add-on **above** the main `RayStealPack` in **Options → Resource Packs**:

- **Animated** — 8-frame heartbeat pulse and soft emerald/gold shimmer. No mods required.
- **Classic Pixel** — crisp 16×16 vanilla-style pixel art for all four items. Do not stack on top of Animated.
- **Emissive Glow** — subtle low-light glow for OptiFine, Continuity, or compatible emissive mods. Harmless without them.

## License

**All Rights Reserved** — Copyright &copy; 2026 Ray (RayAstra). See [LICENSE](LICENSE).
