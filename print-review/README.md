# Continuous Solid Spiral on an X1 Carbon

The V6 plugin produced the two dark prints. The white comparison shows the previous V5 plugin and an ordinary planar slice. The photos show the surface under directional light. The samples were photographed at different angles. They do not support numerical estimates of roughness or nozzle clearance.

[Photographs and toolpath diagrams](Manta-X1C-Print-Review.pdf) · [Test output](tests.txt) · [Toolpath data](toolpaths.json)

## V6 prints

| Oval · 28 × 21 mm | Rounded triangle · 25 × 24 mm |
| --- | --- |
| ![Oval with inward spiral and slight mark at the peak](photos/oval.jpeg) | ![Rounded triangle showing a small center mark and a faint radial trace](photos/rounded-triangle.jpeg) |
| 34 turns and 8,806 extrusion moves on the finish | 34 turns and 8,744 extrusion moves on the finish |

Neither print produced audible scraping according to the tester. The oval has a small raised spot at the center. The cause remains undetermined. Both toolpaths reduce flow before lifting from the peak. A controlled follow-up could vary just that reduction and compare the results under the same lighting.

The jobs were exported in OrcaSlicer 2.5.4 with build 3bccc47 for the X1 Carbon and 0.4 mm nozzle. The Bambu PLA Basic profile used a Textured PEI plate at 44 °C and nozzle targets of 220 °C initially and 210 °C thereafter. The lower bed setting calls for compatible glue. The photos show dark filament. The exported color field was white and does not verify the actual spool.

## V5 comparison

![White frog bellies, V5 on the left and planar on the right](photos/belly-comparison.jpeg)

The V5 finish on the left continues to the peak. A faint line extends inward from the upper edge. The planar print on the right has wider steps and a flat central region. No V6 frog print is claimed. The exported V6 frog spiral matched the V5 movement commands.

## Software checks and limitations

All 33 automated tests passed. The generated plugin SHA-256 is `f15cb3dd05923fb37550f9f59df79e5cf0e3573bc22b3182de122f61d68857d6`. The model replays below used a 0.60 mm tip radius and a 1.0 mm vertical body clearance assumption. The modeled peak overlap with recent extrusion was about 0.059 mm for the two small inserts and 0.084 mm for the frog. These are simulated values. Actual contact was not measured.

- [Oval replay](Oval-replay.txt)
- [Rounded triangle replay](Triangle-replay.txt)
- [Frog belly replay](Frog-replay.txt)

The images were supplied for public review. Camera metadata has been removed. This branch holds the review material separately from the proposed code changes. It contains no machine jobs or third-party frog mesh.
