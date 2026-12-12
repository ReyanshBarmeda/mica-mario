# Mario Evolve

A Lua script that teaches a computer to play **Super Mario Bros.** (NES) in the BizHawk emulator. It starts out pressing buttons almost at random and keeps the players that get farthest.

By Reyansh Barmeda


## What you need

- [BizHawk](https://tasvideos.org/BizHawk)
- Your own copy of the Super Mario Bros. ROM (not included)
- `mario_evolve.lua`

## How to run

1. Open BizHawk and load Super Mario Bros.
2. Start level 1-1.
3. Save a state named `SMB1-1.state` in the same folder as the script.
4. Open **Tools → Lua Console**.
5. Open `mario_evolve.lua`.

Training starts by itself.

## How it works

1. **Sensors:** 22 numbers describe what is around Mario: walls and pits in the next 6 columns, the 2 closest enemies, his speed, whether he is on the ground and where he is within a tile.
2. **Brain:** a small neural network (22 inputs, 10 hidden, 3 outputs) decides the direction, jumping and sprinting.
3. **Score:** the distance Mario travels. Finishing the level adds a bonus, larger for a faster finish.
4. **Evolution:** 60 players take turns. The best 10 survive, and the other 50 are mutated children of those 10. If the best score stops improving, the mutations get bigger.

A player's turn ends when Mario dies, reaches the flagpole or makes no progress for 180 frames.

## Control panel

| Control | What it does |
| --- | --- |
| Show brain | Draws the sensors, strong connections and outputs |
| Watch best player | Replays the current leader |
| Save now | Saves the players |
| Load save | Loads the last save |
| Start over (keeps a backup) | Backs up the players, then begins again |

## Files it creates

| File | Contents |
| --- | --- |
| `mario_evolve_save.txt` | The current players. Saved after every generation and loaded at startup |
| `mario_evolve_history.csv` | Generation, best score, average score |
| `mario_evolve_backup_<number>.txt` | Made by **Start over** |

The save file is overwritten each time, so copy it if you want to keep a particular run. To restore a backup, close the script, keep a copy of the current save under another name, then copy the backup to `mario_evolve_save.txt`.

A save made partway through a generation does not keep the scores of that generation, so loading it replays the generation from the first player.

## Settings

These are at the top of the script.

| Setting | Default | Meaning |
| --- | --- | --- |
| `PLAYERS` | 60 | Players per generation |
| `SURVIVORS` | 10 | Players kept each generation |
| `THINK_EVERY` | 4 | Frames between decisions |
| `PATIENCE` | 180 | Frames allowed without progress |

Changing `PLAYERS`, or the network sizes (`SENSORS`, `HIDDEN`, `ACTIONS`), makes old save files incompatible.

## Limits

- Made for level 1-1. Other levels need their own savestate and may need retraining.
- It does not see moving platforms or some hazards.
