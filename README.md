# Too Many Prod Techs (Forked)

A Factorio 2.1 / Space Age mod that adds infinite productivity technologies for virtually every intermediate product and science pack, following the same pattern as vanilla productivity technologies (`+10%` per level, `1.5^L * 1000` cost formula).

*Not balanced :)*

> **Credits & Fork Notice**
>
> This mod is a maintained fork of **[Too Many Prod Techs](https://mods.factorio.com/mod/too-many-prods)** (`too-many-prods`) originally created by **[ArchEzekiel](https://github.com/ArchEzekiel)**.
>
> - **Original Repository:** [github.com/ArchEzekiel/too-many-prods](https://github.com/ArchEzekiel/too-many-prods)
> - **Original Mod Portal Page:** [mods.factorio.com/mod/too-many-prods](https://mods.factorio.com/mod/too-many-prods)
>
> Since the original mod was no longer updated for Factorio 2.1, this fork updates and maintains it for Factorio 2.1 while keeping full credit to the original author.

---

## What's Changed in This Fork (Factorio 2.1)

- **Factorio 2.1 & Space Age 2.1 support:** Updated `info.json` target version and dependencies (`base >= 2.1.0`, `space-age >= 2.1.0`).
- **Fixed molten metal recipes (2.1.7+):** Updated the *Molten iron and copper productivity* technology to target the renamed `iron-ore-melting` and `copper-ore-melting` recipes (with fallback to `molten-iron` / `molten-copper` for earlier 2.1 builds).
- **Updated coal synthesis prerequisite (2.1.7+):** Updated *Coal productivity* to require `bioflux-processing` instead of `rocket-turret`, matching the vanilla 2.1 tech tree.
- **Quality optional:** Removed the `quality_required` flag so the mod works in Factorio 2.1 Space Age saves even if the Quality mod is disabled.
- **Drop-in save compatibility:** All internal technology names and startup setting names are preserved so existing saves from `too-many-prods` keep their researched productivity levels when switching to `too-many-prods-forked`.

---

## Features

Adds infinite recipe productivity technologies (`+10%` per level) across the base game and Space Age:

- **Core Intermediates:** Iron plates & casting, iron sticks, iron gear wheels, copper plates & casting, copper cables, electronic circuits, advanced circuits, engine units, electric engine units, explosives, batteries, flying robot frames.
- **Oil, Chemicals & Nuclear:** Oil processing, oil cracking, solid fuel, coal liquefaction, sulfur, sulfuric acid, lubricant, uranium processing & Kovarex enrichment, uranium fuel cells, nuclear fuel, nuclear fuel reprocessing.
- **Science Packs:** Automation, Logistic, Chemical, Production, Utility, Space, Agricultural, Metallurgic, Electromagnetic, Cryogenic, and Promethium science packs.
- **Space & Planetary Intermediates:**
  - *Space:* Water (ice melting & steam condensation), thruster fuel & oxidizer.
  - *Vulcanus:* Molten iron & copper (lava & ore melting), tungsten carbide, tungsten plate, steam (acid neutralisation), carbon.
  - *Fulgora:* Holmium processing, electrolyte, superconductor, supercapacitor.
  - *Gleba:* Bacteria cultivation, bioflux, nutrients, jelly, yumako mash, carbon fiber, biter eggs, pentapod eggs, coal synthesis.
  - *Aquilo:* Fluoroketone (hot), lithium, quantum processors, fusion power cells.
- **Fish Mode (Startup Setting):** Disabled by default. Enable **Fish Mode** in Mod Settings (Startup) to unlock an infinite *Fish breeding productivity* technology.

---

## Requirements & Compatibility

- **Requires:** Factorio `>= 2.1.0` and the **Space Age** expansion (`space-age >= 2.1.0`).
- **Incompatible with:** Original `too-many-prods` (marked as conflicting in `info.json` to prevent duplicate technology prototypes).
- **Migrating from `too-many-prods`:** Disable `too-many-prods` and enable `too-many-prods-forked`. Your existing productivity research progress and Fish Mode setting carry over automatically.

---

## Installation

### Via the Factorio Mod Portal (Recommended)
Search for **Too Many Prod Techs (Forked)** in the in-game Mod Manager and click **Install**.

### Manual Installation
1. Download or clone this repository.
2. Package the mod files (`info.json`, `data.lua`, `settings.lua`, `changelog.txt`, `thumbnail.png`, `graphics/`, `locale/`, `LICENSE`, `README.md`) into a folder named `too-many-prods-forked_1.1.0` (or a zip file `too-many-prods-forked_1.1.0.zip` containing that root folder).
3. Place it in your Factorio `mods` directory:
   - **Windows:** `%APPDATA%\Factorio\mods\`
   - **Linux:** `~/.factorio/mods/`
   - **macOS:** `~/Library/Application Support/factorio/mods/`

---

## License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

Original work copyright (c) 2024 **ArchEzekiel**.
Fork modifications copyright (c) 2026 **FunCrafter1234**.
