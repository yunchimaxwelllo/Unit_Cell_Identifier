# Primitive Unit Cell Identifier 

An interactive, web-based educational tool designed to help students, educators, and researchers identify the primitive unit cells of various 2D lattice patterns and real-world architectural mosaics.

## Overview

This application provides a hands-on approach to learning crystallography concepts. By allowing users to interactively draw basis vectors over both procedural patterns and uploaded real-world textures, it bridges the gap between theoretical geometry and practical material science.

## Features 

* **Interactive Vector Lab:** Define your own primitive basis vectors ($\vec{a}$ and $\vec{b}$) using an intuitive drag-and-click interface directly on the canvas.
* **Pattern Library:** Practice identifying unit cells on procedurally generated ideal lattices including Square, Hexagonal, Brick, Polka Dots, and Oblique patterns.
* **Real Tiles Gallery:** Test your crystallography skills on high-resolution textures of real-world materials like mosaics, parquet, and ceramics.
* **Upload Lab (Calibration Mode):** Upload your own repeating images to visually calibrate and define their unit cells with a real-time tiling overlay.
* **Custom Practice Challenges:** Export your calibrated uploaded images into the main Pattern Library so you or your students can practice on them.
* **Smart Validation System:** Uses linear algebra to verify primitivity, allowing for valid alternate bases rather than rigidly enforcing a single "correct" answer.
* **Responsive Design:** Fully functional on mobile, tablet, and desktop screens with multi-touch support.

## Technologies Used 

* **HTML5 Canvas:** For high-performance rendering of patterns, textures, and interactive vectors.
* **Vanilla JavaScript:** Zero-dependency logic for vector math, UI state, image caching, and file handling.
* **Tailwind CSS:** Rapid, responsive, and modern UI styling via CDN.

## Getting Started 

Because this project is a single, self-contained HTML file without a build step, getting started is incredibly simple.

1. Clone or download this repository.
2. Open `index.html` directly in any modern web browser (Chrome, Firefox, Safari, Edge).
   * *Note: No local server (like Node or Live Server) is strictly required to run the core app, though local image uploads may behave better depending on your browser's strict CORS policies.*

## How to Play 

1. **Select a Material:** Choose a geometry type or a real tile from the Pattern Library.
2. **Draw Vector $\vec{a}$:** Click and drag from the central origin point to define your base vector.
3. **Draw Vector $\vec{b}$:** Click anywhere on the canvas to set the tilt vector, completing the parallelogram.
4. **Validation:** The app will calculate if your drawn parallelogram is a valid *primitive* unit cell. If correct, you gain Mastery Points!
5. **Custom Uploads:** Switch to the "Upload Lab" tab, upload your own repeating texture, define the vectors, and click "Export to Practice Library".

## License 

MIT License 