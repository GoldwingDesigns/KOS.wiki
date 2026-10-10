A mission file loads the maneuvers it needs, lists the steps, lists the interrupt checks, and runs. This is a trimmed copy of `template/missions/0_mission_launch.ks`:

```
parameter reboot_persist to true.

local launch_alt to 80000.
local pitchover to 4.
local launch_inc to ship:geoposition:lat.

UTL["build MNV lex"](list("core","lnch")).

local event_list to list(
    VES1["prelaunch checks"]@,
    MNV["launch atmo"]@:bind(launch_alt,launch_inc,true,45,pitchover),
    MNV["circ"]@,
    MNV["exec node"]@
).

local interrupt_list to list(
    VES1["check fail"]@
).

local MIS1 is MIS["new"](event_list,interrupt_list,reboot_persist,scriptPath():name).
MIS1["run"]().
```

The `@` turns a function into a delegate (a reference to call later), and `:bind(...)` fills in its inputs ahead of time. See the kOS docs on [delegates](https://ksp-kos.github.io/KOS/language/delegates.html).

## Included templates

| File | What it does |
|---|---|
| `0_mission_launch.ks` | Launch to an 80 km orbit, circularize |
| `1_mission_rdvz_STATION-1.ks` | Plan and fly a rendezvous to within 100 m of "Station - 1", then match speed |
| `2_mission_dock_STATION-1.ks` | Dock with "Station - 1" |
| `3_mission_undock.ks` | Undock and back away |
| `4_mission_kerbin_to_moon.ks` | Transfer to Minmus and capture into orbit |
| `5_mission_mun_landing.ks` | Line up the orbit over a target on the Mun, lower orbit, and make a powered landing |
| `7_mission_reentry.ks` | Lower periapsis to 35 km, warp to the upper atmosphere, and reenter with parachutes |
| `9_mission_exec_node.ks` | Fly the next maneuver node |
