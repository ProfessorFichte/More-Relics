# Changelog

All notable changes to More Relics are documented in this file.
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [1.4.1+1.21.1]

### Fixed

- Zhonya's Hourglass and Guardian Angel now also block damage without an attacker while active, such as fall, fire and lava damage
- Fixed Svablod's Totem silencing you, the silence now belongs to the Mardroeme Mushroom as its effect description says
- Sound effects are now mono and 48 kHz, so they come from the right direction and get quieter with distance like vanilla sounds

## [1.4.0+1.21.1]

### Changed

- Adopt Spell Engine 1.10.9 & More RPG Library 2.8.0
- **BREAKING for modpack/datapack developers:** More RPG Library's namespace was renamed `more_rpg_classes` -> `mrpg_lib` (and its advancement root moved to `mrpg_lib:root`). If you have any data files, loot tables, tags or advancements that reference the old `more_rpg_classes:`/`more_rpg_content:` ids from this mod or MRPGL, update them to `mrpg_lib:`
- Updated internal advancement parents, mod dependency declarations (fabric.mod.json, neoforge.mods.toml)

## [1.3.1+1.21.1]

### Changed

- Drop Forgified Fabric API (FFAPI) as a required dependency

## [1.3.0+1.21.1]

### Changed

- Adopt Spell Engine 1.10 - Thanks Daedelus for the PR!
- You cant get Buffs or Heals while the Zhonyas Hourglass and the Guardian Angle Effect are active
- The Sunfire Cape Effect was changed to a ticking Stash Effect (Dealing Damage every second) 

## [1.2.1+1.21.1]

### Fixed

- Fixed a crash due to a missing reference caused by a new MRPG-Lib Update

## [1.2.0+1.21.1]

### Changed

- Spell Engine 1.9 API Update
- Guardian Angel and Zhonyas Hourglass now have their own Action Impairing Hud Message
- When Zhonyas Hourglass is used, the player model is now rendered Gold

### Fixed

- Fixed some wrong Buff Particle Id's
- Fixed the wrong Id for the Guardian Angel Sound

## [1.1.1+1.21.1]

### Added

- Add Nature Orb for the new Nature Spell Power

### Changed

- Change Jewelry Figurines to fit the new Gems from Additional Jewelry Mod
- change lesser proc relics to match the style of the original Relic Mod's Relics
- this was done to reduce unnecessary content and reduce the amount relic items a bit

### Fixed

- fix relics not working on neoforge

## [1.1.0+1.21.1]

### Changed

- NeoForge Beta!

### Fixed

- Fix crash with Spell Engine 1.8.3

## [1.0.2+1.21.1]

### Changed

- Spell Engine 1.7

## [1.0.1+1.21.1]

### Changed

- Update License

### Fixed

- fix Liandry's Torment inflicting the effect to the caster when healing or buffing effects
- fix Tier 1 Relics Attribute Modifiers not working

## [1.0.0+1.21.1]

### Changed

- Initial Release!
