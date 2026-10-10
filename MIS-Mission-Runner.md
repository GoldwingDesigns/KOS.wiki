Inputs in *italics* are optional. Back to [Function Reference](Function-Reference).

| Key | Inputs | What it does |
|---|---|---|
| `new` | step list, *interrupt list*, *keep progress through reboot* (default true), *mission name*, *Abort key stops mission* (default false) | Creates a mission. Returns `run` and `stop`. |

The interrupt list is checked on every cycle. If progress is kept, it's saved as `<ship name>.json` on the boot disk and deleted when the mission finishes.
