# LootAdvisor

The user's own addon, for retail only (120100, 120105), GPL-3.0-or-later. It gives roll/pass advice from the user's Raidbots Droptimizer reports. README.md describes the features and commands.

- Large reports go through the file import: drop `*-raid.json` / `*-mplus.json` into `Imports/Raid` and `Imports/MPlus`, run `Tools/Import-Reports.ps1` (PowerShell; `-ExecutionPolicy Bypass` if scripts are blocked), then `/reload`. Imports/README.txt has the details.
- Changes go in through PRs on `origin` (icouldonlygetthisname/LootAdvisor).
- Deploy to `_retail_\Interface\AddOns\LootAdvisor`.
