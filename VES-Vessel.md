Inputs in *italics* are optional. Back to [Function Reference](Function-Reference).

`VES["new"](ship, config)` builds a vessel object, stored as `VES1` at boot. It finds the ship's engines, parachutes, fairings, antennas, launch clamps, and parts that can fail.

**Values** (show these from the Vessel menu):

| Key | Value |
|---|---|
| `&name` | Ship name |
| `&lastengine` | Lowest stage that has an engine |
| `&firstchute`, `&lastchute` | Highest and lowest stage that has a parachute |
| `&launchstage`, `&rcsGain`, `&rtryRCS`, `&solardir`, `&uitype` | Settings from `ship.cfg` |
| `&chuteslist`, `&commslist`, `&failablelist` | Lists of the matching parts |

**Actions:**

| Key | What it does |
|---|---|
| `sas on/off`, `rcs on/off`, `gear down/up`, `ladders on/off`, `panels on/off` | Toggles that system and logs it |
| `comms ext`, `comms ret` | Extends or retracts deployable antennas |
| `fairing deploy` | Jettisons fairings (except parts tagged `NOSTAGE`) |
| `arm chutes` | Arms RealChute parachutes |
| `stage` | Stages when ready, then rescans the ship's parts |
| `extract stage` | Pushes forward on RCS for 2 seconds to clear a spent stage |
| `extract stage lite` | A gentler version, at 25% RCS for 1 second |
| `extract stage stbd` | *seconds* (default 2). Pushes sideways one way, then the other. |
| `prelaunch checks` | If the ship has launch clamps, sets 10% throttle, ignites, waits 1 second, and stops the launch if a part has failed |
| `check ign` | Stages past engines that are out of ignitions (needs an ignition-limit mod) |
| `check fail` | Logs and beeps when a part fails (OhScrap or Kerbalism). Meant for the interrupt list. |
| `refresh parts` | Rescans the ship's parts |
