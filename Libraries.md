| File | Functions |
|---|---|
| `koos_mnv_lib` | `man_check_stage` (stages on flameout or no thrust) and `find_burntime` (burn duration from the rocket equation, across several stages) |
| `koos_obtcalc_lib` | Orbital math: `cpa` (closest approach to a target, found by bisection), `orbit_period`, `orbit_circumference`, `etatoaltitude2`, `pitchangle`, `findLaunchWindow` and `findLaunchWindowToTarget`, `plane_change_info`, `getLANForSunAngle`, `find_landing_tgt_LAN`, `eta_true_anom`, `circle_distance` (great-circle distance), `calc_lng_from_tgt`, `calc_ejection_UTC` |
| `koos_hillclimb_lib` | `hillclimb`, which nudges a maneuver node's time and burn direction until the result hits a target periapsis, closest approach, inclination or eccentricity within a tolerance |
| `koos_pathfinding_lib` | `get_path_to_apprpoint`, which finds a path around the target ship's bounding box to a point in front of its docking port (A* search) |
| `lib_LAZcalc` | `LAZcalc_init` and `LAZcalc`: launch heading for a target inclination, corrected for the body's rotation |
| `lib_enum` | `ENUM`: list helpers (`map`, `select`, `reduce`, `sort` and more), from KSLib |
