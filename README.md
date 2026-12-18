# Z-Horror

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
| Homicide | `hmcd` | Traitor among innocents. Traitor sub-roles: `traitor_default` (Defoko knife/poisons/IED loadout) and `traitor_default_soe` (silenced P22 + SOG knife). ConVars: `hmcd_subrole_traitor`, `hmcd_subrole_traitor_soe`. |
| Horror Slasher 2 | `HorrorSlasher2` | 15-minute round. Survivors collect folders (`FoldersToCollect`, map-defined spawns) and reach an exit; the killer hunts them. |
| Horror Slasher 3 | `HorrorSlasher3` | Survivors fuel and start generators (jerrycans), then evacuate. Roles: Survivor, Gunman, Slasher. |
| Horror Slasher 4: REPO | `HorrorSlasher4` | Haul REPO loot to the tent, fill the quota, evacuate. |
| Event handler | `eventhandler` | Admin/eventer-driven custom rounds: custom name, role, objective, end logic, loot table. |

Map configs (folders/generators/exits/killer spawns) exist for `gm_construct`, `gm_deschool_night`, `sc_asylum`, `gm_everpine_mall`, `gm_construct_tunnels_v2`, `gm_assault_night`, `slender_forest`.

Mode flow: random pick, admin queue, or forced mode (`zb.forcemode`). Chances are stored in `data/zbattle/modeschances.json`. RTV changes the next map.

## Killers

Selected in the main menu (`zc_killers`). Each has its own model, voice lines, abilities and unlock condition.

| Menu name | Class | Note |
|---|---|---|
| guest | `killer_guest` | "the unwelcome"; neck-break ability (`+crusher_neckbreak`) |
| tagilla | `killer_tagilla` | "the brute"; rage ability (`tagilla_rage`) |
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

## Console commands

### Rounds and modes (admin)

| Command | Action |
|---|---|
| `zb_getmodeschances` | print mode chances JSON |
| `zb_setmodechance <mode> <chance>` | set mode chance |
| `zb_savemodeschances` | save chances file |
| `zb_checkchances` / `zb_rerollchances` | inspect / reroll the pending mode list |
| `zb_pointsupdate` | reload map points |
| `zb_event_name <text>` / `zb_event_role <text>` / `zb_event_objective <text>` | set event round strings |
| `zb_event_endlogic <1-3>` | pick end logic type |
| `zb_event_loot <0\|1>` | toggle event loot spawning |
| `zb_event_loot_menu`, `zb_event_lootpoll`, `zb_event_loot_save`, `zb_event_loot_reset` | event loot table editor/reset |
| `zb_event_eventer_add <steamid\|userid>` / `zb_event_eventer_remove <...>` | grant/remove eventer role |
| `zb_event_end` | end event round |

### Experience and ESP

| Command | Action |
|---|---|
| `zb_exp <set\|add\|take\|reset> <amount> <player>` | edit player EXP |
| `zb_skill <set\|add\|take\|reset> <amount> <player>` | edit player skill points |
| `zb_migrate_sqlite`, `zb_exp_export`, `zb_exp_import <file>`, `zb_fix`, `zb_top_debug` | storage maintenance |
| `zb_adminmode`, `zb_admesp` | admin mode / admin ESP toggle |
| `zb_allesp <0\|1>` | superadmin: ESP for everyone |

### ZC points, items, bans

| Command | Action |
|---|---|
| `zc_give <player\|steamid> <amount>` / `zc_remove <player> <amount>` | add/remove ZC points (owner) |
| `zc_check <player\|steamid>`, `zc_find <steamid\|name>` | lookup balance / search players |
| `zc_wipe_items <steamid>`, `zc_wipe_all <steamid>`, `zc_restore_backup` | item data maintenance |
| `zc_admin_give <player\|steamid> <amount>`, `zc_admin_take ...` | admin points grant |
| `zc_admin_giveitem <player\|steamid> <item>`, `zc_admin_takeitem ...`, `zc_admin_wipeitems <player\|steamid>` | grant/remove shop items |
| `zc_admin_info <player\|steamid>`, `zc_give_log` | player info / last 15 give-log entries |
| `zc_export_data`, `zc_import_data <file> [OVERWRITE]`, `zc_reissue_all [YES]` | backup/restore data, rebuild from give-log |
| `zc_tokens`, `zc_tokens_reset <name>`, `zc_tokens_reset_all`, `zc_tokens_give <name> [amount]` | killer chance tokens |
| `zc_slots`, `zc_force_nvg`, `zc_mysql_push`, `zc_mysql_pull` | slots, NVG check, MySQL sync |
| `zc_ban <player\|steamid> <minutes> [reason]`, `zc_unban <steamid>`, `zc_bans` | moderation (also `!ban`, `!unban` in chat) |
| `zc_admin_set <killer_class> <model\|"">` | override killer model |
| `give_crusher <player>` / `remove_crusher <player>` | grant/remove Crusher abilities |

### Client / menus

`zc_killers`, `zc_donate`, `zc_changelog`, `zc_admin`, `zc_admin_panel`, `zc_playermodel_selector`, `hg_options`, `hg_settings`, `hg_pointshop`, `hg_achievements`, `hg_weaponsettings`, `hg_ammomenu`, `abnormalties_help`, `zchat_reload`, `zb_snake`.

### Player actions and keys

`drop` / `dropweapon`, `suicide`, `hg_phrase`, `hg_phrase_context`, `hg_hand_gesture`, `hg_place_bipod`, `hg_inspect`, `hg_kick`, `+hmcd_holdbreath`, `hmcd_togglelaser`, `hg_unload_ammo`, `hg_change_ammotype`, `hg_change_posture`, `hg_insertbullet`, `hg_rolldrum`, `hg_takearrow`, `hg_tape_knife_spear`, `hg_reloadfloorweapon`, `hg_enable_nvg`, `hg_drop_clothes`, `hg_dropflashlight`, `hg_dropsling`, `hg_dropkastet`, `hg_show_organs`, `hg_show_weapons`, `+hg_lookback`, `+hg_zoom`, `+altlook`, `fake`, `fake_try`, `force_fake <playerid>`, `crusher_crush`, `tagilla_rage`, `glide_switch_seat`, `glide_reload_weapon_script`, `vfire_default_settings`, `vfire_remove_all`.

### Organism / dev

`hg_organism_setvalue`, `hg_organism_setvalue2`, `hg_organism_clear`, `hg_fixdislocation`, `hg_show_organs`, `hg_sp_stat`, `hg_sp_clear`, `hg_sp_tick`, `hs3_test`, `hs3_spawn_jerry`, `hs3_topup_jerry`, `hs3_test_zone`, `wos_dynabase_help`, `wos_dynabase_openconfig`.

## Chat commands

`COMMANDS` table in `sv_commands.lua` and gamemode libraries, typed in chat with `!` (use `!help` to list):

- `!rtv`, `!forcertv` — rock the vote
- `!setmode <mode>`, `!setforcemode <mode|random>`, `!endround`, `!bigmap` — round control (admin)
- `!playerclass [player] <class>`, `!killer [player] <name>` — set class/killer (admin)
- `!give [player] <weapon>`, `!respawn <player>`, `!sendtospawn <player>` — admin tools
- `!setmodel`, `!setscale`, `!models`, `!punish`, `!pluv`, `!notify`, `!zc_god`, `!zc_cloak`, `!pointnew`, `!pointset`, `!pointremove`

## Source notes

- Mode modules live in `gamemodes/zcity/gamemode/modes/<name>/` (`sh_`, `sv_`, `cl_`).
- Killer classes: `lua/homigrad/playerclass/classes/killers/sh_killer_*.lua`.
- Add a new killer: add a `KillerList` entry in `lua/initpost/menu-n-derma/derma/cl_killer_select.lua` and a matching `killer_<name>` class.
- Logic is server-authoritative; the client only mirrors state and draws HUD.
