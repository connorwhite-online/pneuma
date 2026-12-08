# Pneuma v9 (interior-only change to the v8 front shell)

front-shell.stl = v8 front shell with two interior counterbores carved (exterior verified unchanged, ray top-surface grid):
- speaker cup: cylinder r 7.75 mm at (-8, 12.4), z 10.2 to 11.85 removed (speaker raised 1.3 mm to rest on the Core1106 module's 8.15 mm top layer; ceiling now 11.85, speaker top 11.65)
- LRA cup: cylinder r 5.25 at (-10.5, 30.5), z 10.5 to 12.2 removed (LRA rests on the module at 8.05, top 12.05)
Parts to update in enclosure-L-electronics.json: speaker cyl_center z 8.6 -> 9.9, lra cyl_center z 8.6 -> 10.05.
Module top read from Core1106-3D.stp placed per the board (voxel fill 0.1 mm, +-0.05 mm). Held check: loadpath contacts on m.json (all parts held; band/pwr/battery overlaps are box-model artefacts).
Other STLs are v8 unchanged. cup-lift-sections.png = x sections v8 vs v9.
