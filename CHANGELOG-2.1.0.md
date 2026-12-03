# PrimedFrame 2.1.0

Fixes and speed work from upstream, plus two optional VR controls. Most of it is Odran's native port 0.43 to 0.46; the beam loading and the map room marker are Nobbie's, and the scan dash switch comes from iChris4's branch. I ported it from [iChris4/MetroidPrimePortVR](https://github.com/iChris4/MetroidPrimePortVR/tree/OpenXR) (`OpenXR` branch) and kept the Frame work on top.

### New

- **SCAN DASH CARRY** on the VR menu's MOVEMENT tab: a scan dash in the air keeps its speed after the lock lets go. Off by default.
- **Mark / unmark map room** for custom controller layouts: bind it to mark a room on the map. Not assigned by default.

### Faster

- Each vertex array is copied into a frame once, not again for every slot that binds it. Less CPU time per frame in busy rooms.
- Beam switching: the new beam starts loading earlier, so the switch waits less.
- Doors do their per-room work once per game step instead of once per frame.
- The shader cache databases keep their temporary data in memory.

### Fixed

- Save states:
  - A state saved under water shows the underwater fog right after it loads.
  - An animation that changed since the save is restored without a blend.
  - The Central Dynamo maze stays as it was saved.
  - The F5/F9 slot is remembered across launches.
  - States made by 2.0.x still load.
- A possible crash when quitting.
- Textures with more than one palette keep their other palettes.
- Particles: model particles keep their effect's orientation, and switched-off emitters make none.
- Pickups' bump shading uses the right scale.
- Map: collected pickups count as seen, and pickup dots show in secret rooms once you've used the map station.
- Samus' left arm stays drawn at the steepest aim.
- Remastered mods: map faces, water in tilted rooms and objects that sit in the same place.
- Frames that take 1 to 5 seconds are logged, for bug reports.

### Known issues

- In a few of the heaviest scenes the game slows down to 75% speed for about half a second, then carries on at full speed.
- Some room loads slow the game down slightly for a moment.

## Download

- `primedframe-2.1.0-linux-arm64.tar.gz`
- `primedframe-2.1.0-framedrop-linux-arm64.zip` and `primedframe.framedrop.json` (for FrameDrop)
- `SHA256SUMS`

## Install or upgrade

Update from FrameDrop, or unpack the tarball on the Frame and run `install.sh`. The [README](https://github.com/simplysanatori/PrimedFrame/blob/main/README.md) has the full steps.
