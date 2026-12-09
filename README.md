# Glowy

Glowy is a browser-based particle orb. It uses Three.js to draw 15,000 particles and MediaPipe hand tracking to steer them.

## Video demo

[![Watch the Glowy video demo](docs/demo/overview.jpg)](docs/demo/overview.mp4)

Move your palm to steer the orb, open your hand to scatter it, and close your fist to bring the particles back together. The video replays sample hand landmarks through the orb’s gesture controls.

[Watch the 24-second demo](docs/demo/overview.mp4).

<sub>Music by Sascha Ende, “Happy Beats / Business Moves”, Vol. 9 (edited excerpt). [Source](https://ende.app/en) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)</sub>

## Run locally

```bash
python3 -m http.server 8000
```

Open [http://localhost:8000](http://localhost:8000) and allow camera access for gesture controls. Glowy needs a WebGL-capable browser and a network connection to load its browser libraries.
