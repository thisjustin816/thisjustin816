# Justin Beeson

Platform engineer and independent developer in San Diego, California.

At work, I build internal developer platforms, CI/CD tooling, and data pipelines in AWS and Azure.

I make Game Boy games and utilities in my spare time under the name CptBacon. BSON Works is the name I use for my independent work.

[Resume](RESUME.md) · [One-page resume](SINGLEPAGE.md) · [LinkedIn](https://www.linkedin.com/in/justinbeeson) · [Email](mailto:justinbeeson@gmail.com)

## Open source projects

### [PlatformToolsTemplate](https://github.com/thisjustin816/PlatformToolsTemplate)

A GitHub template for a team's platform tooling. Developers, CI, and coding agents use the same PowerShell commands to set up repositories, build and test services, and run a mix of local and cloud resources.

This command prints the plan for running one service locally with cloud dependencies. It does not start any services.

```powershell
Start-PltfProduct -Product example -ProfileName hybrid -WhatIf -AsJson
```

[Use the template](https://github.com/thisjustin816/PlatformToolsTemplate) · [Design and extension points](https://github.com/thisjustin816/PlatformToolsTemplate/blob/main/docs/design.md)

### PowerShell modules

Published on the [PowerShell Gallery](https://www.powershellgallery.com/profiles/thisJUSTin816).

| Module | What it does |
| --- | --- |
| [**AzDOCmd**](https://github.com/thisjustin816/AzDO) | Wraps the Azure DevOps REST API for automation, reporting, and working with projects and build metadata. |
| [**JBUtils**](https://github.com/thisjustin816/JBUtils) | Utilities for common, low-level tasks, including process management and data handling. Supports Windows PowerShell 5.1 and PowerShell Core. |
| [**PSModuleUtils**](https://github.com/thisjustin816/PSModuleUtils) | Builds, tests, and publishes PowerShell modules with ModuleBuilder, Pester, and CI/CD workflows. |

```powershell
Install-Module AzDOCmd
Install-Module JBUtils
Install-Module PSModuleUtils
```

### [terraform-null-label](https://github.com/thisjustin816/terraform-null-label)

My fork of Cloud Posse's module generates resource names, labels, and tags for AWS and Azure. Version 2 separates logical labels from physical names and applies service-specific naming rules.

[Source and usage](https://github.com/thisjustin816/terraform-null-label) · [v2 migration guide](https://github.com/thisjustin816/terraform-null-label/blob/main/docs/migration-v2.md)

## Game Boy development

[CptBacon on itch.io](https://cptbacon.itch.io/) · [thisjustin816 on Romhacking.net](https://www.romhacking.net/community/10100/)

| Project | What it is |
| --- | --- |
| [**Press Any**](https://apps.apple.com/us/app/press-any-retro-game-emulator/id6819330326) | An iPhone Game Boy and Game Boy Color emulator with a game library, multiple builds and saves, and patch support. |
| [**PictoCode**](https://cptbacon.itch.io/pictocode) | A musical nonogram demo with a puzzle editor and sharing through hex codes, infrared, or print. |
| [**Match Land Demake**](https://cptbacon.itch.io/match-land-demake) | A demo of my fan-made Game Boy Color demake of Match Land with timed tile-matching combos, hero progression, and boss battles. |
| [**Bacon Bit Bench**](https://github.com/thisjustin816/bacon-bits) | A diagnostic cartridge for Game Boy and Game Boy Color. Tests include buttons, display, audio, SRAM, link cable, infrared, burn-in, and flicker, with separate rumble and RTC builds. |
| [**Game Boy homebrew patches**](https://github.com/thisjustin816/gameboy-homebrew-patches) | Battery saves and bug fixes for games including Hermano, Roguecraft GB, Bubble Bobble, and Legion of Evil. Patches include source and verification tools. |
| [**Game Boy Releases**](https://github.com/thisjustin816/new-itch-gb-releases) | Tracks new Game Boy releases on itch.io and shares them through RSS and Bluesky. |
| [**Pokémon Pinball rumble patch**](https://github.com/thisjustin816/pokepinball-rumble-patch) | A PowerShell patcher that adjusts rumble timing for flashcart motors, paired with a diagnostic ROM for measuring motor response. |
| [**Labyrinth of the Dragon**](https://github.com/thisjustin816/LabyrinthOfTheDragon) | My fork of NesHacker's Game Boy Color RPG adds saving, music, sound effects, and gameplay fixes. |

The READMEs for Bacon Bit Bench, the homebrew patches, the Pokémon Pinball rumble patch, and my Labyrinth of the Dragon fork describe how AI assisted development.

## Game QA & Playtesting

I test games for other developers as CptBacon.

I helped test Fall From Space throughout its QA cycle, including [playthroughs of successive release candidates](https://joelj.itch.io/fall-from-space/devlog/1625974/fall-from-space-x-mitsuhiro-arita-final-rom).

NBPixel and I [helped investigate and resolve a bug](https://maxoakland.itch.io/wink-gameboy/devlog/1147489/wink-and-the-broken-robot-fixed-roms-uploaded-and-shipping-resumed) in Wink and the Broken Robot that had paused shipping.

### ModRetro

[Aeon Metal Fighters](https://modretro.com/products/aeon-metal-fighters) · [Astral Flux: Origins](https://modretro.com/products/astral-flux-origins) · [Fall From Space](https://modretro.com/products/fall-from-space/) · [Pineapple Kid DX](https://modretro.com/products/pineapple-kid-dx) · [Driving Strikers 64: Ultimate Edition](https://modretro.com/products/driving-strikers-64)

### Incube8 Games

[D\*Fuzed](https://incube8games.com/products/d-fuzed-gbc) · [Discrete Orange](https://incube8games.com/products/discrete-orange-gba) · [Dracula: Dark Reign](https://incube8games.com/products/dracula-dark-reign-gbc) · [Infinity](https://incube8games.com/products/infinity-gbc) · [PachiPals](https://incube8games.com/products/pachipals-gbc)

### 2nd Law Games

[Tavern Farkle GB](https://2ndlawgames.itch.io/tavern-farkle-gb) · [Self Simulated (Steam demo)](https://store.steampowered.com/app/4983980/Self_Simulated_Demo/)

### Playtiles

[Egg EX (Playtiles edition)](https://lavallure.itch.io/egg)

### Independent developers

[ORB|OTORY](https://joelj.itch.io/orbotory) · [Wink and the Broken Robot](https://maxoakland.itch.io/wink-gameboy)

## Background and contact

I started in embedded software testing before moving into DevOps and platform engineering. See the [full resume](RESUME.md) for details or the [one-page version](SINGLEPAGE.md) for a summary.

Reach me at [justinbeeson@gmail.com](mailto:justinbeeson@gmail.com) or on [LinkedIn](https://www.linkedin.com/in/justinbeeson).
