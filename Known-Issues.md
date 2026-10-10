These turned up while reading through the code:

- **`change arg per`** calls `find_eta_to_true_anomaly`, which doesn't exist. The orbit library has `eta_true_anom` instead.
- **`match landing lat`**, when called without a final altitude, calls `find_landing_tgt_LAN_lowalt`, which doesn't exist. The Mun landing template passes an altitude, so it isn't affected.
- **`update bootfiles`** loops over the library files and uses an undefined variable `b`. It should loop over `BOOTFILES`.
- **The docking template** passes the target as a name (text), but `dock with vessel` expects a vessel. Changing the template to `vessel(targetname)` should fix it.
- **The Abort key** stops a mission only if `MIS["new"]` gets `true` as its 5th input. The templates instead list `UI["abort stop"]` as an interrupt, which only returns true or false and doesn't stop anything.
- **`ui:analog`** in `ship.cfg` is read but never used. The boot file always starts the digital menu.
- **`findLaunchWindow`** assumes a 6-hour day (Kerbin's) instead of using the body's actual rotation period.
- **`change per` and `capture`** are each defined in two modules. Whichever loads first is used. The copies are identical.
- **`lex/padtime.ks`** is a leftover test file and isn't used.
