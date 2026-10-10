Inputs in *italics* are optional. Back to [Function Reference](Function-Reference).

Each group is a module you load with `UTL["build MNV lex"]`.

## `core`: orbit changes and node execution

| Key | Inputs | What it does |
|---|---|---|
| `exec node` | *last stage* | Warps to the next maneuver node and flies the burn. It throttles down near the end, stages as needed, then turns the solar panels to the sun. |
| `circ` | none | Adds a node to circularize at whichever comes first, apoapsis or periapsis |
| `change apo` | altitude | Adds a node at periapsis to set a new apoapsis |
| `change per` | altitude | Adds a node at apoapsis to set a new periapsis |
| `hoh trans 1` | altitude | First burn of a Hohmann transfer |
| `hoh trans 2` | altitude | Second (circularizing) burn of a Hohmann transfer |
| `change inc lan` | inclination, *LAN* | Adds a plane-change node |
| `change inc lan alt` | inclination, LAN, altitude | Plane change and altitude change in one burn |
| `orbit sun angle` | inclination, altitude, max angle, *min angle* | Picks an orbital plane with a set angle to the sun, e.g. to keep solar panels lit |
| `unlock all` | none | Releases steering and throttle control |

## `lnch`: launch from a body with atmosphere

| Key | Inputs | What it does |
|---|---|---|
| `launch atmo` | altitude, inclination, *PID tuning switch* (default true), *target seconds to apoapsis* (default 45), *pitchover degrees* (default 4), *roll* (default −90) | Launches straight up, pitches over at 300 m or 50 m/s, then follows prograde in a gravity turn. Holds about 45 seconds to apoapsis with a PID throttle, stages automatically, and coasts to the target apoapsis. Deploys fairings, antennas and solar panels near the edge of the atmosphere. |

## `aobt`: more orbit changes

| Key | Inputs | What it does |
|---|---|---|
| `match inc lan` | body | Returns a plane change that matches the body's orbital plane |
| `change arg per` | argument of periapsis, altitude | Moves periapsis to a chosen point in the orbit (start from a circular orbit). See [Known issues](Known-Issues). |
| `change per` | altitude | Same as in `core` |

## `rdvz`: rendezvous

| Key | Inputs | What it does |
|---|---|---|
| `ship transfer` | target vessel, *distance* (default 500 m) | Plans a Hohmann transfer to another ship orbiting the same body, then fine-tunes the node until the closest approach is about that distance |
| `cancel vel cpa` | target | Warps to the closest approach and burns to match the target's speed |

## `dock`: docking with RCS

| Key | Inputs | What it does |
|---|---|---|
| `dock with vessel` | *target vessel* | Full docking sequence: approach, choose ports, open them, line up, plan a path around the target, and dock |
| `undock from vessel` | none | Undocks the nearest port, backs away, and closes the ports' shields |
| `distant approach` | *target*, *speed* | Moves on RCS to 50 m from the target, then stops |
| `close approach` | *target*, *speed* | Follows a path around the target's bounding box (A* search) to a point in front of its port |
| `final approach` | *port position*, *target*, *speed* | Flies straight in to dock, keeping sideways drift at zero |
| `align ports facing` | *target port* | Points the ship opposite the target port |
| `get own port`, `get best tgt port` | | Picks this ship's port, and a free, matching port on the target |
| `prepare port` | port | Opens a port's shield or doors |
| `cancel vel RCS` | *target* | Matches the target's speed using RCS |
| `cancel vel` | *target* | Matches the target's speed using the main engine |

## `mxfr`: moon transfer

| Key | Inputs | What it does |
|---|---|---|
| `moon trans` | moon, periapsis | Plans the transfer burn from the moon's phase angle, then fine-tunes it to hit the periapsis you want at the moon |
| `capture` | *orbit altitude* | Adds a braking node at periapsis to capture into orbit |

## `pxfr`: planet transfer (needs Astrogator)

| Key | Inputs | What it does |
|---|---|---|
| `planet trans` | planet, periapsis, *tolerance* | Adds the transfer node or nodes calculated by Astrogator |
| `node refine` | planet, periapsis, *tolerance* | Fine-tunes the next node toward the periapsis you want at the planet |
| `capture` | *orbit altitude* | Same as in `mxfr` |

## `mret`: moon return

| Key | Inputs | What it does |
|---|---|---|
| `moon return` | periapsis at the planet | Plans the escape burn from a moon back to its planet, then fine-tunes it to that periapsis |
| `launch no atmo` | altitude, *inclination* | Launches from an airless body using a curved ascent profile |

## `land`: powered landing on airless bodies

| Key | Inputs | What it does |
|---|---|---|
| `match landing lat` | target position, *final orbit altitude* | Plane change so the orbit passes over the target. See [Known issues](Known-Issues). |
| `land align init` | target position | Warps until the target is ahead, then makes a rough correction to line up the ground track |
| `land align final` | target position | Fine alignment using RCS, then a braking burn to cancel horizontal speed over the target |
| `pwr land` | *radar offset*, *target*, *altitude offset* | Suicide-burn ("hoverslam") landing. It steers toward the target using the impact point from Trajectories, then reports where it landed. |

## `rtry`: reentry

| Key | Inputs | What it does |
|---|---|---|
| `aero land` | *last stage*, *use RCS* | Below 200 km, drops spent stages, pushes away on RCS, points retrograde, and retracts antennas. Arms parachutes once below 20 km and slower than 280 m/s, then reports the landing site (with biome, if SCANsat is installed). |
