# Simon Says

**COMP120 Project 2**

This is an interactive Arduino memory game built with two LEDs, two pushbuttons, and a piezo buzzer. The game generates an expanding sequence of left and right light and tone cues that the player must repeat within a 3-second time limit per input.

---

## Table of Contents
- Game Overview
- Hardware & Wiring
- How to Play
- Features
- Code Structure
- Concepts Used
- Serial Monitor Output


---

## Game Overview
1. The game begins with a single random light (`Left` or `Right`).
2. Each time you successfully repeat the sequence, the game adds a new light to the end, increasing the difficulty.
3. You have 3 seconds to press each button in the sequence.
4. Pressing the wrong button or running out of time triggers a game over tune and automatically resets the game to **Level 1**.

---

## Hardware & Wiring

### Components
* **1 ×** Arduino Uno
* **2 ×** LEDs (Left and Right)
* **2 ×** Pushbuttons (Left and Right)
* **1 ×** Piezo buzzer
* **3 ×** Resistors (for the LEDs and buzzer)
* **1 ×** Breadboard
* Wires

### Pinout Reference
| Component | Arduino Pin | Notes |
| :--- | :--- | :--- |
| **Pushbutton 1 (Left)** | `13` | Wired to GND (`INPUT_PULLUP`)|
| **LED 1 (Left)** | `12` | Connected via resistor to GND|
| **Piezo Buzzer** | `11` | Positive lead to resistor and negative lead to GND|
| **LED 2 (Right)** | `10` | Connected via resistor to GND|
| **Pushbutton 2 (Right)** | `9` | Wired to GND (`INPUT_PULLUP`)|

<img width="400" height="600" alt="image" src="https://github.com/user-attachments/assets/38aaa6fc-ce88-4508-9dff-500166114825" />
<img width="547" height="528" alt="image" src="https://github.com/user-attachments/assets/034913bb-5e7d-4fa2-b5dd-f9dcb9edfdcd" />



---

## How to Play
1. **Power on** the Arduino Uno and listen for the introductory tune.
2. **Watch and listen** carefully as the LEDs flash a random sequence.
3. **Repeat the sequence** by pressing the corresponding Left and Right buttons in the exact same order.
4. **Stay within the time limit:** You must press each button within **3 seconds**.
5. **Advance or restart:**
   * **Correct sequence:** A confirmation chime plays and the next level starts with one extra step.
   * **Wrong button or timeout:** An error tone and game-over melody play, and the game automatically restarts at Level 1.

### Gameplay Example
* **Arduino displays:** `L → L → R → L → R`
* **Player presses:** `Left → Left → Right → Left → Right` *(Pass)*
* **Player presses:** `Left → Right...` *(Fail — Game Over)*

---

## Features
* **Random Sequence Generation:** Dynamically appends a new random left or right step after each cleared level.
* **Audio-Visual Cues:** Distinct LEDs and piezo buzzer tones differentiate Left, Right, Intro, Error, and Game Over states.
* **3-Second Input Timeout:** Tracks player response time per button press using non-blocking timing.
* **Button Debouncing:** Stops accidental double presses when a button is clicked.
* **Automatic Reset:** Loops back to Level 1 after a loss without needing a hardware reset.

---

## Code Structure

| Function | Task |
| :--- | :--- |
| `setup()` | Configures LED, button, and buzzer pins; initializes Serial Monitor (`9600` baud); plays the intro tune. |
| `loop()` | Manages the main game state, appends random steps, tracks the current level, and handles win/loss transitions. |
| `showSequence()` | Plays back the stored sequence using the LEDs and corresponding buzzer frequencies. |
| `checkPlayerInput()` | Validates each player button press against the stored sequence array. |
| `waitForButton()` | Polls button inputs and enforces the 3-second response timeout. |
| `waitForRelease()` | Pauses execution until the pressed button is released to prevent duplicate reads. |
| `playIntroTune()` | Plays the startup melody when the game begins or restarts. |
| `playErrorSound()` | Plays a low buzz when the player presses the wrong button or times out. |
| `playEndTune()` | Plays the game-over melody before resetting the game. |

### Concepts Used
* **Arrays:** Stores the growing sequence of `Left`/`Right` steps in a array.
* **Static Variables:** Preserves the sequence array and current level across `loop()` iterations.
* **Constants:** Centralizes pin numbers, tone frequencies, debounce delays, and max sequence length.
* **Logic & Loops (`if`/`else`, `for`, `while`):** Drives sequence playback, input verification, and button state polling.
* **Timing (`millis()` & `delay()`):** Uses `millis()` for accurate 3-second timeout tracking and `delay()` for LED/tone pacing.
* **Randomization (`random()`):** Generates unpredictable left/right steps every round.

---

## Serial Monitor Output
Example out of Serial Monitor:

```text
Game starting...
Level 1:
LED sequence: L
You pressed: L
Correct! Move to next level!

Level 2:
LED sequence: LR
You pressed: LR
Correct! Move to next level!

Level 3:
LED sequence: LRL
You pressed: LRL
Correct! Move to next level!

Level 4:
LED sequence: LRLR
You pressed: LRLL
Incorrect button!
Wrong or timeout! Game Over!
