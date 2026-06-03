# 🏓 Build Pingpong

A webcam-controlled **3D synthwave ping pong** game that runs entirely in your browser. Show your hands to the camera and play doubles against a rotating CPU squad.

**▶️ Play it: https://ashleywolf.github.io/build-pingpong/**

## How to play
- Click **Start**, allow camera access, and show **both hands** — each hand controls a paddle (play solo or with a friend).
- Your face rides your green & cyan paddles; the CPU team rides theirs.
- **Closed fist** = smash the ball for a speed boost.
- Watch out for the **rising net barrier**, shape-shifting paddles, and the occasional **donut paddle** the ball can fly straight through.
- First to **7** wins.

No build step, no dependencies to install — it's a single self-contained `index.html` using [Three.js](https://threejs.org/) and [MediaPipe Hands](https://developers.google.com/mediapipe).

## Run locally
```bash
python3 -m http.server 8899
# then open http://localhost:8899/
```

> A camera is recommended, but if access is denied you can play with your mouse.
