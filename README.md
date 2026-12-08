# Office 360 scan: Level 3 → stairs → Level 1

A walkable tour of the office: all of Level 3, down the stairwell, and the Level 1 lobby and lifts, recorded as three short DJI Osmo 360 clips. It opens in any current browser on computers, Android and iPhone.

- **`index.html`** (main): photos, floor maps and 3D floors; the 3D scan (ghost mode) is drawn by **CesiumJS** 1.147 as a 3D Tiles 1.1 tileset of Gaussian splats (glTF `KHR_gaussian_splatting` + SPZ), placed on the globe (🌐).
- **`spark.html`**: the same tour with the scan drawn by Spark (three.js). Lighter, for older phones.

## Moving around

- **Point at the floor** (computer) or **touch it** (phone). A ring shows where you can go; click, or lift your finger, to walk there. You can only go to stops you could see from where you stand.
- Moving between stops keeps you in the **real 360° photos**: each photo is projected onto the shape of the room (a depth map made from the 3D scan) and the photo of the next stop fades in, the way Street View moves between panoramas.
- **Drag** to look, **pinch** or **wheel** to zoom, **W / S** or **↑ / ↓** step forward and back, **← / →** turn.
- **◀ ▶** previous / next stop, **▶ Tour** a guided walk, **1×** move speed.
- **Stairs** and **Lift** labels in the view take you between floors.
- **☰ Areas** lists the places on each floor.

## Floor map (top left)

- **2D**: a top-down photo of the floor you are on (made from the scan, ceiling removed), the route, a blue dot and cone for where you are and which way you look. The **L3 / Stairs / L1** bar switches floor.
- **2.5D**: Level 3, the staircase and Level 1 stacked at their real heights (Level 1 is 9.25 m below Level 3); drag to turn it, tap a spot to go there.
- **3D** (or **🏢 3D floors**): the building from outside with the ceilings cut. All floors are shown pulled apart so Level 1 is visible under Level 3, joined by the staircase and the lift shaft; pick one floor, drag to turn, pinch or wheel to zoom, tap a dot to fly in. **3D scan** shows the Gaussian splats instead of the model.
- **⤢** enlarges the map.

## Ghost mode (👻)

- **Off** (default): real photos all the way.
- **On**: the 3D scan shows through the photos while you move, and you can walk freely off the stops (W A S D or the joystick).

## Settings (⚙️)

- **Navigation**: move speed, tour pause at each stop, field of view, look sensitivity, slow turn when idle (for a big screen), ghost mode.
- **Picture**: presets (Neutral, Clear, Punchy, Bright) and sliders for brightness, contrast, colour, haze cut and sharpening.
- **Full screen** and **Copy link to this view** (opens at the same stop, looking the same way).

Settings are remembered in the browser.

## How it was made

1. Both fisheye lenses taken straight from the raw `.OSV` files at 3.75 frames/s.
2. Camera poses from COLMAP 4.2: fisheye lens model, the two lenses as a rig, sequential matching with loop detection, global mapper. Stairwell landings look alike on every floor, so matches that would join different floors were removed before mapping.
3. Each frame cut into 9 overlapping 1800 px perspective views per lens.
4. People and the camera operator masked on every view: YOLOE on the undistorted views, plus everything more than 52° below the horizon (the operator is always under the camera).
5. Splats trained with Brush, then cleaned automatically (as one would by hand in SuperSplat): faint haze, needles, isolated floaters, anything far from the walk, and anything inside the space the operator's body occupied.
6. The 249 stop photos (6144 px; 4096 px on phones) are stitched from the calibrated lenses at the sharpest frame near each stop, with people removed and filled in.

The globe position is a placeholder (Sydney). Set `geo` in `tour.json` to the real longitude, latitude and height to place it.
