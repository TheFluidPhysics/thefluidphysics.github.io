# The Fluid Physics – Flow Visualisation Lab

By Sarthak Inamdar

Live at https://thefluidphysics.github.io

Two browser-based fluid dynamics simulators, written in plain HTML and JavaScript with no build step.

- **incompressible/** – lattice Boltzmann (D2Q9) wind tunnel: cylinders, NACA airfoils, drawn obstacles, vortex shedding, Cl, Cd and Strouhal number.
- **compressible/** – 2D finite-volume Euler / laminar Navier–Stokes solver (Mach 0.3–4) with selectable flux (Rusanov, HLL, HLLC, Roe), MUSCL limiters, SSP Runge–Kutta time stepping, a boundary-layer probe, and 2,000+ airfoils from the UIUC database.

## Run locally

The compressible page loads `airfoils.json`, so serve the folder rather than opening the file directly:

    python -m http.server 8000

then open http://localhost:8000.

## Credits

Airfoil coordinates: UIUC Airfoil Coordinates Database (Michael Selig, University of Illinois), resampled to 48 points per surface.

## Copyright

© 2026 Sarthak Inamdar. All rights reserved. The code and content in this repository may not be copied, modified or redistributed without the author's permission. Airfoil coordinate data comes from the UIUC Airfoil Coordinates Database and remains credited to its original authors.
