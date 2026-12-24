# 4D Tesseract Viewer

A single-page interactive visualization of a 4D hypercube (tesseract) rotating through 4D coordinate planes, projected into 3D and rendered on an HTML5 `<canvas>` with built-in cross-eyed stereoscopic 3D viewing.

> Built by **Antigravity** using **Gemini Hydrogen High**.
>
> - **Repository:** [github.com/stephen-riley/quick-hypercube-visualization-demo](https://github.com/stephen-riley/quick-hypercube-visualization-demo)
> - **Live Demo (GitHub Pages):** [stephen-riley.github.io/quick-hypercube-visualization-demo](https://stephen-riley.github.io/quick-hypercube-visualization-demo/)

---

## What It Does

- **Real-time 4D Rotation**: Displays all 16 vertices and 32 edges of a 4D tesseract tumbling continuously through the coordinate planes of 4D Euclidean space.
- **Per-Axis Speed Controls**: Independent sliders (`-1.5` to `1.5 rad/s`) control rotation speed and direction for **X** (`YZ` plane), **Y** (`XZ` plane), **Z** (`XY` plane), and **W** (`XW`/`ZW`/`YW` planes).
- **Cross-Eyed 3D Dual View**: Enabled by default, rendering two slightly offset 3D perspectives side by side with alignment dots above each view so you can cross your eyes gently until the two dots form three and fuse the center tesseract in 3D.
- **Stereo Angle & Zoom**:
  - **3D Angle** (`0°–20°`, default `6.0°`) adjusts the angular separation between the left and right views.
  - **Zoom** (`0.35×–2.40×`, default `0.70×`) scales the rendering size while proportionally scaling the horizontal separation between the two stereo views so smaller cubes stay close together near the center.
- **Playback Controls**: Includes **Pause / Resume** and **Reset** buttons, and automatically pauses rendering when the browser tab is hidden.

---

## How It Works

Everything lives in a single self-contained file ([`index.html`](index.html)) with zero external dependencies:

1. **4D Hypercube Geometry**
   - Vertices are initialized at all 16 combinations of $(\pm 1, \pm 1, \pm 1, \pm 1)$ in $(x, y, z, w)$, lying on a 4D hypersphere of radius $2$.
   - The 32 edges connect every pair of vertices that differ in exactly one coordinate bit.

2. **Incremental 4D Plane Rotations**
   - Each animation frame applies 2D orthogonal plane rotations directly to the 4D vertex coordinates:
     - **X**: `YZ` plane (default `0.22 rad/s`)
     - **Y**: `XZ` plane (default `0.30 rad/s`)
     - **Z**: `XY` plane (default `0.14 rad/s`)
     - **W**: `XW`, `ZW` (`0.65×`), and `YW` (`0.35×`) planes (default `0.36 rad/s`)
   - Every 180 frames, vertices are renormalized to radius $2.0$ to prevent floating-point drift over long runs.

3. **4D → 3D → 2D Perspective Projection**
   - **4D to 3D**: Projects $(x, y, z, w)$ into 3D space using perspective factor $s_4 = \frac{2.0}{3.2 - w}$.
   - **Cross-Eyed Stereo Offset**: Before projecting to 2D, the 3D coordinates are rotated around the vertical $Y$ axis by $-\frac{\theta}{2}$ for the left panel (right-eye perspective) and $+\frac{\theta}{2}$ for the right panel (left-eye perspective), where $\theta$ is the **3D Angle** setting.
   - **3D to 2D**: Applies 3D perspective $s_3 = \frac{5.2}{5.2 - z}$ and scales onto a `devicePixelRatio`-aware `<canvas>`.

4. **Depth Sorting & Color Cueing**
   - Edges and vertex nodes are depth-sorted back-to-front each frame.
   - Color shifts along the 4th dimension $W$ (from violet/indigo in the far $W$ direction to cyan/sky blue in the near $W$ direction) with luminance modulated by pre-stereo 3D depth so both eyes receive identical colors without binocular rivalry.

---

## Running Locally

Open `index.html` directly in a browser, or serve the directory with any static HTTP server:

```sh
python3 -m http.server 8742 --bind 127.0.0.1
```

Then visit `http://127.0.0.1:8742/`.
