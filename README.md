# Office 360 scan: Level 3 → stairs → Level 1

A walkable tour of the office: all of Level 3, down the stairwell, and the Level 1 lobby and lifts, recorded as three short DJI Osmo 360 clips. It opens in any current browser on computers, Android and iPhone.

- **`index.html`** (main): the 3D scan drawn by **CesiumJS** 1.147 as a 3D Tiles 1.1 tileset of Gaussian splats (glTF `KHR_gaussian_splatting` + SPZ), placed on the globe (🌐).
- **`spark.html`**: the same tour with the scan drawn by Spark (three.js). Lighter, for older phones.

## Walking in 3D

- **W A S D** or the **arrow keys** walk (Shift: faster); on a phone, the **joystick**. Walls stop you and the stairs carry you between floors.
- **Click / tap the floor** to walk there; **drag** to look; **pinch** or **wheel** to zoom.
- **Stairs** and **Lift** labels in the view take you to the other floor. **◀ ▶** previous / next stop, **▶ Tour** a guided walk, **1×** walking speed.
- **📷 Photo (F)**: glides to the nearest spot where a 360° photo was taken and shows the photo all around you. Press **F** again, or walk, to go back to 3D.
- **☰ Areas** lists the places on each floor.

## Floor map (top left)

- **2D**: a top-down photo of the floor you are on (from the scan and the photos, ceiling removed), the route, and a blue dot and cone for where you are. The **L3 / Stairs / L1** bar switches floor.
- **2.5D**: Level 3, the staircase and Level 1 stacked at their real heights (Level 1 is 9.25 m below Level 3); drag to turn it, tap a spot to go there.
- **3D** (or **🏢 3D floors**): the building from outside with the ceilings cut, the floors pulled apart so Level 1 shows under Level 3, joined by the staircase and the lift shaft. Pick a floor, drag to turn, pinch or wheel to zoom, tap a dot to go in. **3D scan** shows the Gaussian splats.
- **⤢** enlarges the map.

## Settings (⚙️)

- **Navigation**: walking speed, eye height, field of view, look sensitivity, tour pause, slow turn when idle.
- **Picture**: presets (Neutral, Clear, Punchy, Bright) and sliders for brightness, contrast, colour, haze cut and sharpening.
- **Full screen** and **Copy link to this view**.

## How it was made

1. Both fisheye lenses taken straight from the raw `.OSV` files at 3.75 frames/s.
2. Camera poses from COLMAP 4.2: fisheye lens model, the two lenses as a rig, sequential matching with loop detection, global mapper. Stairwell landings look alike on every floor, so matches that would join different floors were removed before mapping.
3. Each frame cut into 9 overlapping 1800 px perspective views per lens.
4. People and the camera operator masked on every view: YOLOE on the undistorted views, plus everything more than 52° below the horizon (the operator is always under the camera).
5. Splats trained with Brush, then cleaned automatically (as one would by hand in SuperSplat): faint haze, needles, isolated floaters, anything far from the walk, and anything inside the space the operator's body occupied.
6. The floor rebuilt: the cameras only saw it at a shallow angle, so training left a faint haze; it is replaced by flat splats coloured from the stop photos, at the floor height measured from the scan.
7. The 249 stop photos (6144 px; 4096 px on phones) are stitched from the calibrated lenses at the sharpest frame near each stop, with people removed and filled in.

The globe position is a placeholder (Sydney). Set `geo` in `tour.json` to the real longitude, latitude and height to place it.
