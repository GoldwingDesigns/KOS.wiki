KOOS is a mission-automation framework for Kerbal Space Program, written for the [kOS](https://ksp-kos.github.io/KOS/) mod. A ship boots into a menu on its kOS terminal, and from there you can run a whole mission (launch, rendezvous, dock, fly to a moon, land, return, reenter) or any single maneuver or vessel action.

Missions are short scripts that list steps in order. KOOS runs the steps, saves progress so a mission picks up where it left off after a reboot, watches for part failures, and writes a timestamped mission log back to the archive.

## Pages

- [Repository Layout](Repository-Layout)
- [How It Works](How-It-Works)
- [Setting Up a Ship](Setting-Up-a-Ship)
- [Writing a Mission](Writing-a-Mission)
- [Function Reference](Function-Reference)
  - [MIS: mission runner](MIS-Mission-Runner)
  - [SYS: time and warp](SYS-Time-and-Warp)
  - [VES: vessel](VES-Vessel)
  - [MNV: maneuvers](MNV-Maneuvers)
  - [UTL: files and setup](UTL-Files-and-Setup)
  - [UI: terminal](UI-Terminal)
  - [Libraries](Libraries)
- [Optional Mods](Optional-Mods)
- [Tools](Tools)
- [Known Issues](Known-Issues)
- [Credits](Credits)
