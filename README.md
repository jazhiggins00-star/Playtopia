# Playtopia 🌈

A colourful little 3D town adventure designed for touch screens.

## Current prototype
- Three-dimensional town, houses, trees and a glowing portal
- Player character with outfit colour changes
- Touch joystick movement and jump button
- Collectible stars and score counter
- Four enterable player homes with furnished interiors, rugs, sofa, bed, windows and plants
- Installable web-app manifest and basic offline app shell

## Run it
Serve this folder from a web server (for example GitHub Pages). Open the published site in a mobile browser.

## Deployment
GitHub Pages is configured to deploy from the `main` branch using GitHub Actions. Each new commit starts a fresh deployment.

## Android
This repository currently contains a mobile web-game prototype (PWA-ready), not a signed Android APK yet. An Android package still needs to be built and tested before Play Store or direct APK distribution.


## Controller support
Playtopia supports compatible Bluetooth or USB gamepads in browsers with the Gamepad API. Left stick or D-pad moves, A jumps, B enters/leaves a nearby home, X shows the hint, and Y opens the wardrobe. Touch controls remain available.
