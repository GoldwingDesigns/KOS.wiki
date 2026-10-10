```
source/          Readable source code. Edit these files.
  boot/            Boot file that starts everything
  lex/             Modules (MIS, SYS, UTL, UI, VES and the maneuver modules)
  lib/             Shared math and helper libraries
boot/ lex/ lib/  Minified copies of source/, built by minify.sh. These are what ships load.
template/        Example mission files and ship config
missions/        Your own mission files, one folder per ship (not tracked by git)
minify.sh        Rebuilds the minified copies from source/
minifier.py      The kerboscript minifier used by minify.sh
scan_solver_3.py Standalone tool for planning SCANsat mapping orbits
sunang.ks        Debug script that draws sun and orbit vectors on screen
```

The repo is laid out to sit in the kOS archive folder (`Ships/Script/` in your KSP install), which kOS calls volume `0:`.

Code on ships is stored on small in-game disks, so ships load the minified copies to save space. After editing anything in `source/`, run `./minify.sh` to rebuild them.
