# CAR-SIMULATOR — Development Plan

## Goal
Build a realistic open-world driving simulator for desktop and mobile, using the Open City Streets project as the technical foundation where its license and assets permit.

## Core requirements
- Driving-focused gameplay; remove walking and flying modes.
- Large city streets and highways.
- Realistic vehicle handling, braking, steering, and acceleration.
- Sedan with cockpit/interior camera and third-person camera.
- Speedometer in km/h.
- Day/night cycle, weather, rain, headlights, and wet-road reflections.
- Keyboard, touch, and mobile-friendly controls.

## Development stages
1. Import and audit the upstream project, dependencies, and asset licenses.
2. Establish a reproducible local development build.
3. Keep driving modes and remove unrelated gameplay modes from the player flow.
4. Configure the primary sedan, camera views, and driving controls.
5. Add and tune speed display, lighting, weather, and road effects.
6. Optimize performance and controls for desktop and mobile browsers.
7. Test on real devices and prepare store-compliance work for Android and iOS.

## Important constraints
- Do not claim a feature is complete until it has been implemented and tested.
- Preserve required upstream and third-party license notices.
- App Store and Google Play release require separate packaging, testing, privacy disclosures, and developer accounts.

## Current status
Planning only. The upstream source has not yet been imported into this repository.