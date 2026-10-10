Inputs in *italics* are optional. Back to [Function Reference](Function-Reference).

| Key | What it does |
|---|---|
| `build MNV lex` | Loads the listed maneuver modules and their libraries into `MNV` (`"all"` loads every one) |
| `has file`, `has file contains`, `list file contains` | Finds files on a volume by exact name or partial name |
| `delete file`, `delete files`, `retrieve file`, `retrieve file list` | File management between volumes |
| `refresh mission files`, `refresh config files` | Copies this ship's missions and `.cfg` files from the archive |
| `update lexfiles`, `update libfiles`, `update bootfiles` | Copies the latest code from the archive, if the ship has a connection |
| `read config` | Reads `ship.cfg` into a lexicon |
| `write log` | Adds a line to the mission log |
| `write commands` | Writes a verb/noun command list to the archive, for the analog interface |
| `reboot`, `kill program` | Reboots, or stops the running program |
