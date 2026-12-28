# CAR-SIMULATOR

A browser-based 3D city-driving prototype, built as the first playable foundation for a larger open-world driving simulator.

## Current prototype
- Procedural city blocks and a connected street grid
- Player-controlled sedan with acceleration, braking and steering
- Traffic vehicles moving through the city
- Third-person, hood and cockpit camera modes
- Speed display in km/h
- Headlights, rain/cloud mode and day/night toggle
- Keyboard and touchscreen controls

## Controls
- **W / Up:** accelerate
- **S / Down:** brake / reverse
- **A, D / Left, Right:** steer
- **C:** cycle camera
- **Space:** handbrake
- Touch controls are available on mobile screens.

## Run
Open `index.html` in a modern browser with internet access. The prototype loads Three.js from jsDelivr, so the first load requires a network connection. WebGL must be enabled.

## Deployment
A GitHub Actions workflow is included at `.github/workflows/deploy-pages.yml` to publish the static site to GitHub Pages on pushes to `main`. The Pages deployment must complete successfully before the public game URL becomes available.

## Roadmap
1. Replace procedural placeholder car with a detailed licensed vehicle model.
2. Improve vehicle physics, collisions, suspension and camera behavior.
3. Add richer city assets, traffic rules, sound and weather effects.
4. Optimize and test on desktop and mobile devices.
5. Evaluate Android/iOS packaging and store requirements.

This is an early prototype, not a finished commercial game. Features must be tested before being marked complete.
