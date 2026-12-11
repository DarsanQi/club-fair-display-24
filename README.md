# UTCCA club fair controller

For the 2024 EngSoc Club Fair, our team built a handheld controller for a 3D terrain display. I worked on the early ESP32 firmware and the Flask endpoint that received its inputs. My teammates built the browser scene and later added Bluetooth and motion sensing. [Team project](https://github.com/UTCCA/club-fair-display-24)

The [controller guide](./controller/README.md) follows one reading from the buttons and dial to the receiver. It includes the input format, how I fixed a button mapping in the sketch, and the source for the team's later version.

## Try the terrain with a keyboard

This fork's [web app folder](./clubfair-webapp/) holds the original React starter. To try the team's terrain display, use its repository. With Git, Node.js 20, and npm installed, run these commands from a directory where you keep projects.

```sh
git clone --depth 1 https://github.com/UTCCA/club-fair-display-24.git club-fair-team
cd club-fair-team/clubfair-webapp
npm ci
npm start
```

Open the local address printed by the development server in a WebGL-capable browser. Use **W, A, S, D** to move, **Space** to jump, and **click and drag** to look around. Keyboard controls work without the ESP32 or the Python bridge.
