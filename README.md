# Object Dropper — Terminal Velocity & Buoyancy Lab

An interactive HTML5 physics simulation that models a spherical object falling through a fluid-filled graduated tube. Built to visualize buoyancy, drag, terminal velocity, and surface impact behavior across different liquid and material combinations.

## Features

- **7 Simulated Liquids:** Water, Salt Water, Milk, Vegetable Oil, Honey, Mercury, and Jello/Gelatin—each with distinct density, viscosity, visual sheen, and surface meniscus effects.
- **10 Ball Materials:** Styrofoam, Cork, Wood (Oak), Ice, Rubber, Glass, Aluminum, Steel, Lead, and Gold with realistic densities and custom shading.
- **Interactive Controls:**
  - **Right-click** anywhere on the canvas (or click the **Drop** button) to release the sphere.
  - Adjustable ball radius (`10–40 mm`) and drop height (`5–30 cm`).
  - Instant reset to test new combinations.
- **Automatic Precision Timer & Telemetry:**
  - Stopwatch starts automatically on first liquid surface contact (complete with splash particles) and stops when the ball hits the bottom of the tube.
  - Detects buoyant equilibrium and reports **Floats** when the ball is less dense than the liquid.
  - Live readouts for velocity, depth, density ratio, and net force.
- **Run History:** Logs previous drops so you can compare sink times and behavior side by side.

## Physics Model

The simulation computes the net vertical force acting on the sphere inside the fluid column using:

- **Gravity:** $F_g = \rho_{\text{ball}} \cdot V \cdot g$
- **Buoyancy:** $F_b = \rho_{\text{fluid}} \cdot V_{\text{submerged}} \cdot g$
- **Viscous / Fluid Drag:** Opposes motion based on fluid viscosity and ball velocity.

## Getting Started

No build step or dependencies required—everything runs in a single HTML file.

1. Clone or download this repository.
2. Open `object_dropper_lab.html` in any modern web browser.
3. Choose a liquid, ball material, radius, and drop height.
4. **Right-click** on the canvas (or press **Drop**) to release the ball and watch the timer run.

## Project Structure

```text
.
├── object_dropper_lab.html   # Complete single-file HTML/CSS/JS simulation
└── README.md
