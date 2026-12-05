# Changelog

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
