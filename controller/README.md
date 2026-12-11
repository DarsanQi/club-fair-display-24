# From the controller to the screen

## Four buttons and a dial

My ESP32 sketch read four buttons and a potentiometer, printed their values over serial, and sent the same values to a Flask endpoint over Wi-Fi. This let me compare the board's output with what arrived at the computer. [Input functions](https://github.com/UTCCA/club-fair-display-24/blob/c82886bc942ef3e53a6993595f6451483aa514f5/Firmware-https/src/inputFunctions.cpp) · [Original Flask receiver](https://github.com/UTCCA/club-fair-display-24/blob/6691a780073115dff465d1d6709dc006b71314ff/Firmware-https/flask_app.py)

For example, in `1010550` the first four digits are the button readings (`1, 0, 1, 0`). The remaining `550` is the dial reading. I mapped the ADC range of 0–4095 to 100–999 so the last field always occupied three digits.

The fourth input initially called the third button's helper. That made two fields report the same pin. I changed the call so the fourth field tracked its own button. [Fourth-button fix](https://github.com/UTCCA/club-fair-display-24/commit/c82886bc942ef3e53a6993595f6451483aa514f5)

## The team's terrain display

The later controller also sends motion data. The dial changes the scene lighting, while the gyroscope steers the camera. To follow a reading through that version, start with the [ESP32 sketch](https://github.com/UTCCA/club-fair-display-24/blob/main/Firmware-https/src/src.ino), then open the [Python bridge](https://github.com/UTCCA/club-fair-display-24/blob/main/Firmware-https/flask_app.py) and the [terrain renderer](https://github.com/UTCCA/club-fair-display-24/blob/main/clubfair-webapp/src/terrain-improvised.js).

[Try the terrain with a keyboard](../README.md#try-the-terrain-with-a-keyboard)
