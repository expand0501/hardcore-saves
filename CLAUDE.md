# Hardcore Saves

Sleep checkpoints for GAMMA 0.9.5 and dev2. Expand approved the gameplay rules on 2026-12-05.

- Hardcore Saves (MCM, on): block ordinary save inputs and scripted regular saves. Off: pass those paths through.
- Fixed beds and bases only (MCM, on): fixed map sleep spots always qualify. Every other non-forced sleep (bags, placed beds, safe-zone sleeps) qualifies within the base radius of a listed base. Medicine and pass-outs do not qualify. Off: all completed sleeps qualify.
- Base radius (MCM, 50 m): distance from the actor to a listed base on the current level.
- Bases (fixed, ltx): `smart_name = owner_faction` in `hardcore_saves_bases.ltx` (major bases, faction camps, Garbage hangar, smaller Agroprom base, Rostok and Monolith camps). Not `props.base` (also marks camps and ruins) and not Revival System's sleep places (mixes lone spots with bases). For `faction_controlled` smarts the live `smart.faction` wins over the listed owner.
- Only friendly or neutral bases (MCM, on; approved 2026-12-09): within the radius of any hostile listed base nothing saves, free or after sleep, fixed spots and Fixed beds and bases only = off included. Spots away from bases are unaffected. Off: no faction checks. Replaced the separate Monolith rule; Monolith characters follow the same rules as everyone.
- Hostile (fixed, script): `community_relation(owner, current community) + community_goodwill(owner, actor) <= game_relations.ENEMIES`. The current community follows the disguise and reverts when exposed, so there are no disguise hooks.
- Free saving (MCM list, Off): Save at bases = quicksave, menu save and F6 allowed within the base radius. Save near beds = also requires a map sleep zone or a placed bed / sleeping bag within 3 m (fixed). Approved 2026-12-08.
- No saving in combat (MCM, on): refuses free saves while `xr_combat_ignore.fighting_with_actor_npcs` is non-empty. The wake save is never blocked. Off: no combat check.
- Quickload: newest owned save of kind `sleep` or `base`.
- Sleep detection: completion = `actor_on_sleep` while `actor_is_sleeping` is set (works with Sleep Animation's bed path and alarm watch). Type: `sleep_forced` wrapper = forced; `sleep_active` info = fixed; anything else = portable.
- Restrict location-change checkpoints (MCM, off): when enabled, keep the native transfer file until the destination starts updating, then archive the marked checkpoint. Off: use the regular transition save.
- Fixed: native crash recovery and typed developer-console commands keep their engine behavior. Disable YACS and its alternate MO2 version before enabling this mod.

## Files

- `zz_hardcore_saves.script`: options, save/load input, console wrapper, sleep detection, free saving.
- `src/gamedata/configs/misc/hardcore_saves_bases.ltx`: the base list (DLTX-extendable).
- `hardcore_saves_retention.script`: owner tags (kinds sleep, base, transfer, crash, recovery, other), sleep slot names, quickload lookup, retention jobs.
- `hardcore_saves_transitions.script`: transfer markers, archive moves.
- `hardcore_saves_mcm.script`: MCM tree (defaults from `zz_hardcore_saves.option_default`).

## Related installed mods

- SleepAnimationImSleep (profile `Claude Test`): ships its own `ui_sleep_dialog.script`; `im_sleep` replaces `sleep` and `sleep_bag` on first update.
- G.A.M.M.A. Sleep Balance: base GAMMA `ui_sleep_dialog.script`.
- 349- Hideout Furniture Expansion: `placeable_bed_N` sections open the sleep dialog via `ui_on_interaction`.
- 125- New Safe Zones: `ph_sleepbag` use calls `ui_sleep_dialog.main()`.

## Open items

- Warfare mode: captured bases are judged by the listed owner; not researched (Expand accepted, 2026-12-09).
- 1.3.0 released without an in-game test (Expand, 2026-12-09). Owners worth checking there: smaller Agroprom base (stalker), jup_b41 (ecolog), zat_b18 and Doctor (stalker).
- Retention reads whole `.scoc` sidecars on the main thread; measure on a large save folder before optimizing.

## More detail

- `docs/history.md`: verification plans and regression checks up to 1.0.0.
