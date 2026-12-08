# Office 360 scan: Level 3 → stairs → Level 1

A walkable 3D tour of the office: all of Level 3, down the stairwell, and the Level 1 lobby and lifts. Recorded as three short DJI Osmo 360 clips. It opens in any current browser on computers, Android and iPhone.

- **`index.html`** (main): CesiumJS 1.147. The scan is a 3D Tiles 1.1 tileset of Gaussian splats (glTF `KHR_gaussian_splatting` with SPZ compression), placed on the globe; 🌐 flies out to it.
- **`spark.html`**: the same tour drawn with Spark (three.js). Lighter, for older phones.

## Moving around

- **Point at the floor** (computer) or **touch it** (phone). A ring shows where you can go; click, or lift your finger, to walk there. You can only go to stops visible from where you stand: walls block, desks don't.
- **Drag** to look around; **pinch** or **wheel** to zoom.
- **Map** (top left): the plan of the floor you are on, with a blue dot and a cone for where you are and which way you look. Tap the map to jump. The **L3 / Stairs / L1** bar beside it is the building section: tap a level to view its plan.
- **Labels in the view:** *Stairs ↓ Level 1* walks you down the stairwell stop by stop; *Lift ↓ Level 1* and *Lift ↑ Level 3* jump between floors.
- **☰** lists the areas; **▶ Tour** plays a guided walk; **3D** shows the scan only (then W A S D or the joystick walk freely).

At each of the 249 stops you see the real 360° photo (6144 px; 4096 px on phones). Between stops, and where people were in a photo, you see the 3D scan, which is softer.

## How it was made

1. Both fisheye lenses taken straight from the raw `.OSV` files at 3.75 frames/s (no stitching loss).
2. People, including the camera operator, masked with YOLOE.
3. Camera poses from COLMAP 4.2: a fisheye lens model, the two lenses as a rig, sequential matching with loop detection, and the global mapper. Stairwell landings look the same on every floor, so pairs that would join different floors were removed before mapping. Result: all 2,398 images registered, 0.52 px mean error, Level 1 measured 9.25 m below Level 3.
4. Each frame cut into 9 overlapping 1800 px perspective views per lens, at about the lens's native resolution.
5. Splats trained with Brush (50,000 steps), then cleaned of oversized blobs and isolated floaters and converted to 3D Tiles.
6. The 360° stop photos are stitched from the calibrated lenses at the sharpest frame near each stop.

The globe position is a placeholder (Sydney). Set `geo` in `tour.json` to the real longitude, latitude and height to place it.
