# Dead Punch

A free boxing game that runs in the browser. The webcam or phone camera follows your arms, so you fight by really punching, and you move by saying "straight", "left", "right" or "backward".

Play: https://cyriled1014.github.io/dead_punch/

## Files

- `index.html`: the whole game, in plain HTML, CSS and JavaScript. There is no build step.
- `how-to-play/`: instructions and privacy.
- `mp/`: body tracking, Google MediaPipe Tasks Vision 0.10.35 with its Pose Landmarker and face detector models (Apache License 2.0).
- `lib/`: 3D drawing, three.js 0.188 (MIT License).
- `fonts/`: Barlow and Bowlby One (SIL Open Font License).

To run it on your own computer, serve the folder and open it, for example with `python3 -m http.server`. Browsers only allow the camera on `localhost` or over HTTPS.

Camera video and added pictures never leave the player's device.
