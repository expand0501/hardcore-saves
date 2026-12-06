Hardcore Saves 0.2.4 by Expand

Install in MO2. Disable 203- YACS Better Campfire Saves and the G.A.M.M.A.
YACS no quit variant if enabled. Enable one copy of Hardcore Saves.

Hardcore Saves is enabled by default. It blocks quicksave, menu saves, F6,
and regular scripted saves. Sleep saves use the
character's own sleep slot and are written after waking.
New saves use readable names such as stalker - sleep. A number is added when
the base name is occupied. Existing sleep saves with long names still load.
Quickload loads a sleep slot owned by this campaign while you are alive.
Use Load Game for untagged sleep saves, other checkpoints, or after death.

Allow timed autosaves defaults off. Turn it on to allow the built-in timed
tempsave. Set Autosave every X min in the game options to a positive interval.

Fixed beds and bases only is enabled by default. Fixed map sleep spots always
qualify. Sleeping bags and Hideout Furniture beds qualify within 50 m of a
map-defined NPC base on the current map. Medicine-induced sleep and pass-outs
do not qualify. With the option off, any completed sleep can save. You can
change the radius in MCM. Disabling Hardcore Saves restores ordinary saves.

Restrict level-transition autosaves is off by default. When on, after
arrival the mod archives the autosave and its save data under
savedgames\hardcore_saves_archive. The autosave stays available if the
transition fails before arrival or Continue has no valid fallback for this
campaign. Move archived files back into savedgames to recover them manually,
keeping the matching filenames and extensions.

Native fatal_ctd_save_<number> crash snapshots and developer-console save
commands retain their engine behavior. On engines with the Lua safety dialog,
its reload button uses a fresh <name> - lua recovery checkpoint. If that
checkpoint could not be written, use Load Game to pick an existing one.

The four checkboxes under Keep only last save for default off. Each archives older visible
checkpoints of its own type for this character. If you used the previous
shared switch, enable the individual types you want to retain.
Retire older saves after sleeping also defaults off. It archives older visible
saves of any type for that character after the new sleep checkpoint and its
Lua data are saved. Reloading that checkpoint can resume interrupted cleanup.
Archives are recoverable from savedgames\hardcore_saves_archive. Existing
untagged saves and other characters' saves are skipped. Native crash-save
rotation is handled separately by the engine. Hardcore Saves suspends all
archiving during Ironman runs so Ironman's death rules can reach the saves.

You can install or remove the mod mid-playthrough. Existing saves remain
loadable. Re-enable your previous saving mods after removing Hardcore Saves
if you want their rules back. MCM debug logging is off by default.
