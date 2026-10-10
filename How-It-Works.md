## Booting

`koos_boot.ks` runs when the ship loads. It:

1. Names the kOS processors on the vessel. The one running the boot file becomes `MASTER` (volume `MASTER_DISK`). Any others, if untagged or tagged `SLAVE`, become `SLAVE_1`, `SLAVE_2` and so on. `SLAVE_1_DISK` is used for data, or `MASTER_DISK` if it's the only processor.
2. Before launch, shuts down processors tagged `payload` or `lander`, so they can take over once separated.
3. If the ship is on the pad or has a connection home, copies the latest files from the archive. Libraries go to the boot disk and modules go to the data disk.
4. Loads the core modules (`MIS`, `SYS`, `VES`, `UTL`, `UI`), reads `ship.cfg`, creates the vessel object `VES1`, and loads the core maneuvers into `MNV`.
5. Opens the terminal menu.

## Modules

Each module is a kOS lexicon (a key → value table) of functions, stored in a global variable. You call a function by its key, e.g. `MNV["circ"]()` or `VES1["gear up"]()`.

Maneuvers are loaded on demand to save disk space. `UTL["build MNV lex"](list("core","lnch"))` copies only the maneuver modules a mission needs, plus the libraries they depend on, then loads them into `MNV`.

## Steps

Every mission step follows one rule, which lets the runner check for failures and save progress between steps:

- A step that **returns `true`** is done. If it returns `false`, it's called again on the next cycle, every 0.1 seconds.
- A step that **returns a list of functions** is a sequence of sub-steps, each following the same rule.

Most long maneuvers, like a launch or a node burn, return a list of sub-steps. One-shot actions, like adding a maneuver node, just return `true`.

## Terminal menu

The menu has four entries:

- **Missions:** Lists the mission files for this ship and runs the one you choose.
- **Maneuvers:** Runs any loaded `MNV` function.
- **Vessel:** Runs any `VES1` action, or shows a vessel value (the keys starting with `&`).
- **Reboot**

If a mission's saved progress file exists, a **Delete Persist File** entry also appears, so you can start that mission over from the beginning.

You choose an entry by typing its number and pressing Enter. Long lists are split into pages.

## Mission log

Every status message is printed with mission elapsed time (`T+YY-DDD HH:MM:SS`) and added to `<ship>_log.txt`. While the ship has a connection, the log is sent to `0:/missions/<ship>/`. If not, it's kept on the ship and sent once a connection returns. To turn logging off, set `logmsg:false` in `ship.cfg`.
