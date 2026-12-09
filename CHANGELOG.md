# Changelog

## 1.3.0

- Add Only friendly or neutral bases (on by default): no free save and no sleep save within the base radius of a hostile base. A disguise counts until you are exposed.
- Remove the separate Monolith rule. Monolith bases are now ordinary entries of the base list, so faction relations decide who can save there. Monolith characters can now save at fixed sleep spots away from bases.
- The base list now names each base's owner. `[hardcore_saves_monolith_bases]` is merged into `[hardcore_saves_bases]`.

## 1.2.0

- Monolith characters save only at Monolith bases: free saves and sleep saves, fixed sleep spots included.
- Other characters can no longer use Monolith bases for free saves or portable sleep.
- Add two Monolith bases on the Call of Pripyat map: the theater room and the service center.

## 1.1.1

- Fix saving at places that are not bases, such as the campfire at the ruined rail bridge in Cordon.
- Bases are now a fixed list of major bases and faction camps (`configs/misc/hardcore_saves_bases.ltx`) instead of every spot the game flags as a base. This affects free saving and sleeping in a bag or placed bed.

## 1.1.0

- Add Free saving in MCM: Save at bases or Save near beds (fixed sleep spots, placed beds and sleeping bags at a base).
- Add No saving in combat (on by default) for free saves.
- Quickload opens the newest sleep or base save of the campaign.
- Fix the missing save after waking with Sleep Animation (bed animation and alarm watch).
- Count every sleep that is not forced or at a fixed spot as portable sleep for the base radius rule.
- Close the main menu when a menu save is refused, so the message is visible.

## 1.0.0

- Promote the 0.2.4 checkpoint fixes to stable after Expand's in-game validation.

## 0.2.4

- Suspend all Hardcore Saves archiving during Ironman runs so Ironman can apply its death rules to visible checkpoints.
- Require a matching campaign for sleep quickload, including for readable slots shared by character names.
- Keep the level-transition autosave available when Continue has no verified fallback for the same campaign.
- Resume interrupted retention from the sleep checkpoint that started it while preserving later saves.

## 0.2.3

- Use readable sleep save names and keep character ownership in the save data. Existing sleep saves still load.
- Call level-transition autosaves by name in MCM.

## 0.2.2

- Group the four retention checkboxes under Keep only last save for.
- Add an off-by-default option to allow Anomaly's timed autosaves with Hardcore Saves active.

## 0.2.1

- Replace the shared retention switch with separate options for sleep, location transfer, native crash saves, and Lua recovery. All four default off.
- Run location-transfer retention after arrival and resume Lua recovery retention after loading into a healthy session.
- Fix a save-loading crash with Save Name Change by using the engine's actual transfer filename before the actor spawns.

## 0.2.0

- Add optional per-character retention for each checkpoint type.
- Add optional cross-type retirement after a successful sleep checkpoint.
- Give each character a separate sleep slot and retain retired saves in a recoverable archive.

## 0.1.1

- Quickload uses the sleep checkpoint and leaves the game running when it is unavailable.
- Identify the actual transfer file before archiving and keep its Lua data with the loadable checkpoint throughout the operation.
- Give the Lua error dialog its own fresh recovery checkpoint. Timed `tempsave` autosaves stay blocked.

## 0.1.0

- Save on wake with optional fixed-bed and base restrictions.
- Block regular save inputs and scripted saves, including timed `tempsave` autosaves.
- Add optional archiving of newly created travel checkpoints after arrival.
- Add English and Russian MCM settings.
