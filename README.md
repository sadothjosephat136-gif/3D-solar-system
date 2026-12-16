# 🌌 3D Solar System Explorer (Three.js)

An interactive, responsive 3D Solar System built with **Three.js**.

## 🚀 How to Run

1. **Option A (Direct Double-Click):**
   - Simply double-click `index.html` in your file explorer to open it directly in any modern web browser (Chrome, Edge, Firefox, Safari).
   - No build tools, Node.js, or complex setups are required!

2. **Option B (Local Web Server):**
   - If you prefer a local server, you can use:
     ```bash
     # Using Python:
     python -m http.server 8000

     # Or using Node.js:
     npx serve .
     ```
   - Then open `http://localhost:8000` or `http://localhost:3000` in your browser.

---

## ✨ Features

- **☀️ Central Sun & Glowing Corona:**
  - Procedurally generated solar texture with surface granulations and warm lighting.
- **🪐 All 8 Planets + The Moon:**
  - **Mercury, Venus, Earth (+ Moon), Mars, Jupiter, Saturn, Uranus, Neptune**.
  - **Saturn's Iconic Rings:** Realistic concentric ring system with Cassini division and transparency.
  - **Uranus' Rings & Axial Tilt:** Accurate 98° tilted rotation.
  - **Earth's Moon:** Orbiting Earth in real time.
- **🎨 100% Procedural Textures:**
  - Built dynamically using HTML5 Canvas—**no external image files or CORS errors**.
  - Distinct surface patterns for continents, polar ice caps, Jupiter's Great Red Spot, and planetary cloud bands.
- **✨ Starfield Background:**
  - 3,500 3D particle stars scattered with subtle astronomical color variations.
- **🎮 Interactive Controls & Navigation:**
  - **Click to Inspect:** Click on any planet (or use the top-right menu) to smoothly fly the camera to that planet and track its orbit.
  - **Interactive HUD:** Displays real-world astronomical data (diameter, orbital period, distance from Sun, moons, and fun facts).
  - **Orbit Controls:**
    - **Left Click + Drag:** Rotate camera view.
    - **Right Click + Drag:** Pan camera.
    - **Scroll Wheel:** Zoom in and out.
  - **Simulation Speed:** Adjust simulation speed from 0x to 3.0x or pause anytime.
  - **Orbit Paths:** Toggle orbit guide lines on/off.
