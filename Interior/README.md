# Pluto interior and covers

Everything inside the body of Pluto: battery, Jetson, circuit boards and the covers around them.

**Draft. Checked for collisions in CAD, but not printed, cut or tested yet.** Measure the real parts first, see [Before you print or cut](#before-you-print-or-cut).

![Interior](images/interior.png)

![Covers](images/covers.png)

## Parts
| File | Qty | Made from | Volume | Job |
|---|---|---|---|---|
| `interior_tray_v4` | 1 | 3D print | 97 cm³ | carries the battery and the distribution board |
| `interior_jetson_carrier_front_v5` | 1 | 3D print | 18 cm³ | carries the Jetson and the 12 V converter |
| `interior_jetson_carrier_rear_v5` | 1 | 3D print | 8 cm³ | carries the Jetson |
| `interior_power_switch_holder_v2` | 1 | 3D print | 13 cm³ | carries the power switch behind the Jetson |
| `interior_battery_clamp_hinge_v1` | 1 | 3D print | 6 cm³ | hinge on the upper middle profile |
| `interior_battery_clamp_v1` | 1 | 3D print | 15 cm³ | folds over the battery and carries the USB isolator |
| `cover_top_v1` | 1 | polycarbonate, 0.75 mm | 53 g | top and sides |
| `cover_bottom_v1` | 1 | polycarbonate, 1 mm | 51 g | bottom, replaces the printed bottom plate |

`interior_assembly_v6.step` shows all parts in place, in the same coordinates as `Pluto_main.step`. Names that start with `placeholder_` are simple blocks for electronics, not parts to make.

The circuit boards are in the [pluto_pcb](https://github.com/wggRobotic/pluto_pcb) repository.

## 3D printing
- Use a material that handles heat better than PLA, for example PETG or nylon.
- Tray: print it with the flat bottom on the bed.
- Battery clamp and hinge: these hold the battery when the robot falls. Print them with at least four walls and choose the orientation so that the layers do not split at the hinge or the screw tabs.

## Cutting and bending the covers
The files are in `cutting/`:

- `*_cut.dxf`: for a machine, in millimetres. Layer `CUT` is cut. Layer `BEND` only marks the bends, **do not cut it**.
- `*_template.pdf`: for cutting by hand. Print on A3 at 100 % and check the 100 mm line.

| Cover | Flat sheet | Bends |
|---|---|---|
| Top | 304 × 199 mm | 60°, 30°, 30°, 60° |
| Bottom | 214 × 199 mm | 60°, 30°, 30°, 60° |

1. Use polycarbonate, not acrylic. Acrylic cracks.
2. Bend a narrow test strip first and compare it with the body plate. The flat size does not include a correction for the bend radius.
3. Mark the bends lightly with a pen. Do not scratch them, the sheet can crack there.
4. The drawing shows the inside. Bend all sides towards you.
5. The battery flap is cut on three sides only. The uncut side is the hinge.

Many laser cutters are not suitable for polycarbonate. Ask first, or use a CNC router or a knife.

## Assembly
All screws are M3. Slot nuts must fit your 10 × 10 and 15 × 15 mm profiles. Choose the screw length so that the screw does not touch the bottom of the slot.

| Place | Screws |
|---|---|
| Top cover, upper long profiles | 4 |
| Bottom cover, lower long profiles | 6, the two middle ones also hold the top cover |
| Bottom cover, lower middle profile | 2 |
| Battery clamp hinge, upper middle profile | 3 |
| Battery clamp, outer upper profile | 2 |
| Hinge pins | 2 × M3×30 with lock nuts |

On the sides the bottom cover goes **over** the top cover.

### Changing the battery
1. Press the emergency stop, open the flap and unplug the battery.
2. Remove the six screws of the top cover and take it off.
3. Remove the two outer screws of the battery clamp and fold it up. The battery is free at about 110°.
4. Lift the battery out.

The flap makes it possible to unplug the battery quickly without tools. Lead the battery plug to the flap.

## Before you print or cut
- [ ] Battery height. The CAD leaves 2.5 mm for foam between battery and clamp.
- [ ] Jetson height (33 mm assumed) and its hole pattern
- [ ] Size of the USB isolator with plugs
- [ ] Holder for the main fuse F1. At most 22 × 52 × 29 mm, a mount is still missing.
- [ ] Print the cover templates on paper and hold them against the robot
- [ ] Temperature of Jetson and power switch with closed covers under load

Water and dust can get in through the ventilation slots and the openings for the battery clamp.
