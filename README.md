# Arduino Snake

A small Snake game for an Arduino-compatible board, using an **8×8 LED
matrix** as the display and a **two-axis analogue joystick** as the input
device.

The project was originally prepared for a Hackers at Porto workshop and is
preserved as a compact example of direct LED-matrix multiplexing and
joystick-controlled gameplay without external libraries.

## Demo

[![Watch the Arduino Snake demo](https://img.youtube.com/vi/Y5qZ6YtVEtI/hqdefault.jpg)](https://www.youtube.com/watch?v=Y5qZ6YtVEtI)

[Watch the demo on YouTube](https://www.youtube.com/watch?v=Y5qZ6YtVEtI).

## What it does

- renders Snake on an 8×8 LED matrix;
- reads direction changes from an analogue joystick;
- wraps movement around the edges of the display;
- generates fruit and grows the snake when fruit is collected;
- detects self-collisions;
- displays a cross when the game ends.

## Hardware

- an Arduino-compatible board;
- an 8×8 LED matrix;
- a two-axis analogue joystick;
- suitable resistors, wiring and a breadboard.

The matrix row and column mappings are defined directly in `snake.ino`:

```cpp
const int row[8] = { 2, 7, 19, 5, 13, 18, 12, 16 };
const int col[8] = { 6, 11, 10, 3, 17, 4, 8, 9 };
```

The joystick axes are read from `A0` and `A1`.

Matrix pin order and polarity vary between modules. Check the datasheet for
your matrix and adjust the `row` and `col` arrays when necessary.

## Uploading

1. Clone the repository:

   ```sh
   git clone https://github.com/diogogithub/arduino-snake.git
   cd arduino-snake
   ```

2. Open `snake.ino` in the Arduino IDE.
3. Select the correct board and serial port.
4. Verify and upload the sketch.

No third-party Arduino libraries are required.

## Controls

Move the joystick horizontally or vertically to change direction. The game
ignores a direction change that would immediately reverse the snake into
itself.

## Project status

This is a small historical workshop project. The implementation is kept
simple and close to the original hardware experiment.
