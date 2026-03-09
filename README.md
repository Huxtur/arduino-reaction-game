# arduino-reaction-game
Arduino reaction time game with single-player and two-player modes, difficulty selection and average reaction time measurement.
# Arduino Reaction Time Game

This project is a reaction time game built with Arduino and a 16x2 LCD display.

Players must press the correct button as quickly as possible when the LED lights up. The Arduino measures the reaction time and calculates the average score.

The game supports both single-player and two-player modes.

---

## Features

- LCD menu interface
- Single-player mode
- Two-player competition mode
- Difficulty level selection
- Random LED activation
- Reaction time measurement
- Average reaction time calculation
- Winner comparison in multiplayer mode

---

## Components

- Arduino Uno
- 16x2 LCD display
- 4 LEDs
- 4 buttons
- Buzzer
- Resistors

---

## How the game works

1. The player selects the game mode on the LCD display.
2. In solo mode the player selects the difficulty level.
3. LEDs light up randomly after a random delay.
4. The player must press the correct button as fast as possible.
5. Arduino measures the reaction time.
6. After three rounds the average reaction time is calculated.
7. In multiplayer mode both players take turns and the system compares results.

---

## Possible improvements

- Sound effects
- Score history
- OLED display
- More difficulty levels
