# Hardcore Saves

Sleep checkpoints for GAMMA 0.9.5 and dev2. Expand approved the gameplay rules on 2026-12-05.

- Hardcore Saves (MCM, on): block ordinary save inputs and scripted regular saves. Off: pass those paths through.
- Fixed beds and bases only (MCM, on): fixed map sleep spots always qualify. Portable beds and bags qualify within the base radius of a map-defined base. Medicine and pass-outs do not qualify. Off: all completed sleeps qualify.
- Base radius (MCM, 50 m): distance from the actor to a map-defined base on the current level.
- Restrict location-change checkpoints (MCM, off): when enabled, keep the native transfer file until the destination starts updating, then archive the marked checkpoint. Off: use the regular transition save.
- Fixed: native crash recovery and typed developer-console commands keep their engine behavior. Disable YACS and its alternate MO2 version before enabling this mod.

## Verification plan

Use isolated saves in `G.A.M.M.A` and a test copy of `v33 - going even crazier`. Check the normal engine and use Quark separately for native recovery when a reproducible crash test is available. A scenario is unclear if its underlying save or sleep action did not occur.

| Scenario | Evidence |
|---|---|
| Ordinary saves | F5, menu save, F6 and any scripted save-and-quit leave no new checkpoint. A timed autosave attempt logs a blocked `tempsave` with debug on. |
| Fixed bed | Complete a fixed-bed sleep outside a base. One `- sleep.scop` is written on wake and can be loaded. Cancelled sleep leaves its timestamp unchanged. |
| Portable sleep | Repeat with a bag and furniture bed inside and outside the radius. Only the near-base sleeps advance the checkpoint. Apply a smaller radius live and repeat at the same spot. |
| Medicine and pass-out | Complete both paths with fixed beds on and off. Only off permits a sleep checkpoint. A failed or cancelled sleep has no checkpoint. |
| Transitions | With the option off, cross to another level and load the visible autosave. With it on, cross successfully, find the archive and verify Load Game and Continue. Cross twice and confirm both archives are intact. |
| Recovery | Quark's native `fatal_ctd_save_<number>` remains visible and loadable. Typed `save` remains available for diagnostics. |
| MCM and reload | Verify Apply, Reset and Discard, EN/RU strings, defaults without MCM, and normal game save behavior with the mod disabled. |

Watch for Sleep Animation in the custom profile, and check that waking, HUD restoration and save loading still work.

### 0.1.1 regression checks

- Restore a renamed transition archive while a newer native autosave exists. The newer checkpoint and its sidecar must stay in place. Then cross normally with archiving on and verify that the actual native checkpoint is archived.
- Interrupt an archive before the checkpoint move or make the move fail. The root checkpoint and its Lua sidecar must stay together and load. A successful archive must contain both files with the same stem.
- Quickload with only a sleep checkpoint, then without one. It must request the sleep slot in the first case and leave the game unpaused in the second. Check that disabling Hardcore Saves returns control to stock quickload.
- On an isolated Quark save, exercise the Lua error dialog with an older `tempsave` present. Its reload must use the fresh dedicated recovery file or refuse if the write failed. The timed `tempsave` must still be blocked. Native crash saves must still work. A run without the Lua error dialog does not validate this path.

### Retention checks

- Both MCM switches default off. Same-type retention hides older visible checkpoints of the same character and type. The sleep cleanup switch hides older visible saves of all tracked types for that character after a committed sleep save. Previously hidden saves remain recoverable.
- Exercise both switches independently, a failed sleep write, two characters using the same username, a legacy untagged save, a newer save written during cleanup, and a native crash followed by a safe load. Retired pairs must remain recoverable, and every unrelated checkpoint must stay visible.

### Individual retention checks

- Enable each of the four new MCM switches alone. Only that type's older visible checkpoints for the current character should be archived. With all four off, no same-type retirement runs.
- In the transfer scenario, complete the actual arrival with location-change archiving both on and off. The newly loaded transfer must still be recoverable. In the recovery scenarios, load into a healthy session and verify deferred retirement for the enabled type only.
- Confirm the separate cross-type sleep switch still archives older owned saves across types after a complete sleep write.
- With Save Name Change enabled, load before the actor spawns and cross a level with a character name different from the native autosave prefix. Load a renamed copy of a marked transfer and confirm it cannot move the native slot.

### Timed autosave checks

- With Allow timed autosaves (MCM, off by default) off, the built-in timer cannot write `tempsave`. With it on, the same timer can write `tempsave` at the configured game interval. The game interval remains authoritative, including its off state.
- Apply the new option in a running session. Verify that ordinary manual and scripted saves stay blocked and that the Lua error dialog still writes and loads its own recovery save. A direct scripted request named `tempsave` outside the built-in timer must not use the exception.

### Sleep filename checks

- Sleep as two characters with the same displayed name. Verify readable filenames, no overwrite of the other character's save, and correct quickload for each character. A legacy save with a character ID in its filename must still load and remain eligible for the existing retention rules.
- With cleanup on, verify the mod uses a free filename and keeps the old save after a failed write. With cleanup off, verify a subsequent sleep reuses the current character's readable slot.
- Verify that the MCM level-change option and tooltip call it a level-transition autosave.

### 0.2.4 regression checks

- With either stock Ironman or Sleeping Ironman active, enable the archive options and sleep and cross a level. The checkpoint pairs must stay in the saved-games root. On a disposable one-life run, confirm that final death leaves no newly archived pair for that run. A non-Ironman control should still archive its eligible older saves.
- Load an untagged save for a character whose name matches another campaign's readable sleep slot. Quickload should report it is unavailable. Sleep and verify that quickload now opens the new campaign's own slot, and confirm quickload still finds an owned legacy slot.
- With transition restriction on, cross a level with a newer foreign save and an older owned save present. Continue must target the owned save. Cross with no valid owned fallback and verify the native transition checkpoint remains visible with an in-game message.
- With each sleep retention option on in turn, reload the new sleep checkpoint before or during cleanup. Check that older owned saves retire according to the selected rule, later saves stay visible, and a failed or replaced checkpoint does not resume retirement. Use the ZIP hooks in offline fixtures and repeat the normal input and level-change paths in game when authorized.
