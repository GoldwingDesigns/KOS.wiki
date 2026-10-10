1. Put this repo's contents in `Ships/Script/`.
2. On the ship's main kOS processor, set the boot file to `koos_boot.ks`.
3. Optional: tag any extra kOS processors (`SLAVE`, `payload` or `lander`) as described in [Booting](How-It-Works#booting).
4. Make a folder named after the ship: `Ships/Script/missions/<ship name>/`.
5. Copy the mission files you want from `template/missions/` into that folder. Any file with `mission` in its name shows up in the Missions menu.
6. Optional: add a `ship.cfg` to the same folder (see below).

## ship.cfg

Each line is `key:value`.

| Key | Values | Default | What it does |
|---|---|---|---|
| `solar` | `fore`, `aft`, `side` | `side` | Which way the solar panels face. After a burn, the ship turns that side toward the sun. |
| `lastlaunchstage` | stage number | `0` | Auto-staging during launch stops at this stage. |
| `rcsgain` | number | `1` | Scales RCS thrust during docking. Lower it for small or light craft. |
| `rtryRCS` | `true`, `false` | `true` | Whether to use RCS to push away from the spent stage before reentry. |
| `logmsg` | `true`, `false` | `true` | Whether to write the mission log. |
| `ui` | `digital`, `analog` | `digital` | Read but not currently used (see [Known issues](Known-Issues)). |
