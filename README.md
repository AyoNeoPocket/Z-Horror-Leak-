# Игнатик у тебя просто полноценный нейрослоп у которого даже защиты нету.

**This build was leaked using the `ExecuteLua` command and program.**

## Z-Horror

Multiplayer horror gamemode and addon pack for Garry's Mod, running on the Z-City gamemode (`zcity`, title **Z-Scream**) and the Homigrad framework. Adds slasher rounds, FNaF/analog-horror killers, a detailed body simulation, a large weapon/medical item set and its own admin tooling.

## Repository / archive layout

| Path | Contents |
|---|---|
| `zhorror-main/` | gamemode `zcity` (modes, round system, menus) and `lua/` (972 files, ~11 MB): weapons, entities, organism, killer classes, UI |
| `pills/` | killer addon: models, materials and sounds for Death Angel, Rat, Locust, Captain Clark, Bonnie variants, Nosey, Bacteria |
| `ulx/` | ULX with a Z-Horror theme and direct XGUI/ban/map modules |
| `www/` | wrestling animation addon (`wwe_matchup`) |
| `furry/` | one spray |
| full unpacked | ~908 MB, 1602 files |

## Game modes

| Mode | ID | What happens |
|---|---|---|
| Homicide | `hmcd` | Traitor among innocents. Traitor sub-roles: `traitor_default` (Defoko knife/poisons/IED loadout) and `traitor_default_soe` (silenced P22 + SOG knife). |
| Horror Slasher 2 | `HorrorSlasher2` | 15-minute round. Survivors collect folders (`FoldersToCollect`, map-defined spawns) and reach an exit; the killer hunts them. |
| Horror Slasher 3 | `HorrorSlasher3` | Survivors fuel and start generators (jerrycans), then evacuate. Roles: Survivor, Gunman, Slasher. |
| Horror Slasher 4: REPO | `HorrorSlasher4` | Haul REPO loot to the tent, fill the quota, evacuate. |
| Event handler | `eventhandler` | Admin/eventer-driven custom rounds: custom name, role, objective, end logic, loot table. |

Map configs (folders/generators/exits/killer spawns) exist for `gm_construct`, `gm_deschool_night`, `sc_asylum`, `gm_everpine_mall`, `gm_construct_tunnels_v2`, `gm_assault_night`, `slender_forest`.

Mode flow: random pick, admin queue, or forced mode. Chances are stored in `data/zbattle/modeschances.json`. RTV changes the next map.

## Killers

Selected in the main menu. Each has its own model, voice lines, abilities and unlock condition.

| Menu name | Class | Note |
|---|---|---|
| guest | `killer_guest` | "the unwelcome"; neck-break ability |
| tagilla | `killer_tagilla` | "the brute"; rage ability |
| male 07 | `killer_male07` | "the citizen" |
| corey | `killer_corey` | "the masked" |
| verity | `killer_verity` | "the deceiver" |
| gman | `killer_gman` | "the observer" |
| wendigo | `killer_wendigo` | admin-only in the selector |
| pbear | `killer_pbear` | grab/throw/trample, cannot be knocked down |
| death angel | `killer_pill_deathangel` | *A Quiet Place* hunter, reacts to sound; PointShop unlock |
| bonnie ds / withered / ignited | `killer_pill_bon_ds`, `killer_pill_bon_ds_withered`, `killer_pill_gentoi_ignitedbonnie` | FNaF-style animatronics |
| rat | `killer_pill_gentoi_fnac_rat` | theater suit |
| locust | `killer_pill_locust_ah` | tied to screens |
| nosey | `killer_pill_gentoi_nosey` | requires `pack_division` |
| captain clark | `killer_pill_blast_captainclark` | Backrooms echo |
| bacteria | `killer_pill_blast_bacteria` | spreads infection |

## Gameplay systems

- **Organism** (`lua/homigrad/organism`): organ hitboxes, pulse, bleeding, pain, stamina, lungs (breath-hold), liver, metabolism, virus, berserk, noradrenaline, dislocation.
- **Inventory / appearance**: clothes and accessories, equipment rendering, NVG, slings, holsters, armor, new appearance editor.
- **Weapons**: ~300 files; pistols, SMGs, rifles, shotguns, melee, attachments, ammo types, manual chambering; medical items (bandage, tourniquet, bloodbag, adrenaline, morphine, naloxone, mannitol, thiamine, fentanyl); traitor gear (IED, poisons, suit); handcuffs, walkie-talkie, zippo, flares.
- **Vehicles**: Glide engine — GTA V cars, helicopters, boats, planes, tanks; repair tools and turrets.
- **Anomalies** (`lua/homigrad/abnormalty_detection`): chat-driven "spells" — bleeding musket, broadcast, equalizer, heal, invisibility, resurrection, thaumaturgical arm — plus swarm NPCs (mother, sentinel, sentry, thumper).
- **Dynamic music**: layered tracks that react to pulse/state (`dynamic_music_v2`, `dynmusic`).
- **Progression**: experience/levels/skills, pointshop, achievements, ZC points, killer tokens (chance to be picked as killer), donor packs with slot reservation.
- **Storage**: MySQL/SQLite (`lua/homigrad/libraries/core/sv_mysql.lua`), JSON logs in `garrysmod/data` (`zhorror_changelog.json`, `zhorror_logs.json`).

## Source notes

- Mode modules live in `gamemodes/zcity/gamemode/modes/<name>/` (`sh_`, `sv_`, `cl_`).
- Killer classes: `lua/homigrad/playerclass/classes/killers/sh_killer_*.lua`.
- Add a new killer: add a `KillerList` entry in `lua/initpost/menu-n-derma/derma/cl_killer_select.lua` and a matching `killer_<name>` class.
- Logic is server-authoritative; the client only mirrors state and draws HUD.
