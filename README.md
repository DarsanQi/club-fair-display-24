# UTCCA club fair controller

For the 2024 EngSoc Club Fair, our team built a handheld controller for a 3D terrain display. I worked on the early ESP32 firmware and the Flask endpoint that received its inputs. My teammates built the browser scene and later added Bluetooth and motion sensing. [Team project](https://github.com/UTCCA/club-fair-display-24)

## My part

The ESP32 read four buttons and a potentiometer, printed their values over serial, and sent the same values over Wi-Fi. On the Flask side, I could see what the board had sent before connecting it to the display. The prototype kept the potentiometer reading between 100 and 999 so it always took up three digits. For example, `1010550` represents button readings of `1, 0, 1, 0` and a dial reading of `550`. [Input encoding](https://github.com/UTCCA/club-fair-display-24/blob/c82886bc942ef3e53a6993595f6451483aa514f5/Firmware-https/src/inputFunctions.cpp) · [Original Flask receiver](https://github.com/UTCCA/club-fair-display-24/blob/6691a780073115dff465d1d6709dc006b71314ff/Firmware-https/flask_app.py)

One small fix shows this path in practice. The fourth button initially read the third button's pin through the wrong helper. I corrected the sketch so pressing the fourth button updated its own field. [Fourth-button fix](https://github.com/UTCCA/club-fair-display-24/commit/c82886bc942ef3e53a6993595f6451483aa514f5)

The team's later version sends movement and motion data to the browser. The dial changes the scene lighting, and the gyroscope steers the camera. You can trace an input from the [ESP32 sketch](https://github.com/UTCCA/club-fair-display-24/blob/main/Firmware-https/src/src.ino) through the [Python bridge](https://github.com/UTCCA/club-fair-display-24/blob/main/Firmware-https/flask_app.py) to the [terrain renderer](https://github.com/UTCCA/club-fair-display-24/blob/main/clubfair-webapp/src/terrain-improvised.js).

## Try the terrain with a keyboard

This fork's [web app folder](./clubfair-webapp/) holds the original React starter. To try the team's terrain display, use its repository. With Git, Node.js 20, and npm installed, run these commands from a directory where you keep projects.

```sh
git clone --depth 1 https://github.com/UTCCA/club-fair-display-24.git club-fair-team
cd club-fair-team/clubfair-webapp
npm ci
npm start
```

Open the local address printed by the development server in a WebGL-capable browser. Use **W, A, S, D** to move, **Space** to jump, and **click and drag** to look around. Keyboard controls work without the ESP32 or the Python bridge.
