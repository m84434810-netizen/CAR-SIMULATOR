# CAR-SIMULATOR

A browser-based 3D city-driving prototype, built as the first playable foundation for a larger open-world driving simulator.

## Current prototype
- Procedural city blocks and a connected street grid
- Detailed BMW M3 GLB model loaded from the Open City Streets project (requires internet)
- Player-controlled sedan with acceleration, braking and steering
- Traffic vehicles moving through the city
- Third-person, hood and cockpit camera modes with dashboard and animated steering wheel
- Speed display in km/h with a live gear indicator
- Basic traffic collision response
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
A GitHub Actions workflow is included at `.github/workflows/deploy-pages.yml` to publish the static site to GitHub Pages on pushes to `main`. If the workflow reports that the Pages site cannot be created, open **Settings → Pages** in the repository and set the build source to **GitHub Actions**, then rerun the workflow. The public game URL is `https://m84434810-netizen.github.io/CAR-SIMULATOR/` once deployment succeeds.

## Roadmap
1. Replace procedural placeholder car with a detailed licensed vehicle model.
2. Improve vehicle physics, collisions, suspension and camera behavior.
3. Add richer city assets, traffic rules, sound and weather effects.
4. Optimize and test on desktop and mobile devices.
5. Evaluate Android/iOS packaging and store requirements.

This is still an early prototype, not a finished commercial game or a GTA-level simulation. The current city remains procedural and vehicle physics are simplified. Review `ASSET_CREDITS.md` before any public/commercial distribution; the upstream BMW model's separate redistribution terms need confirmation. Features must be tested before being marked complete.
