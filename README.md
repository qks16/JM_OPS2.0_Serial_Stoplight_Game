# Serial Stoplight Game

An Arduino Nano guessing game. The controller lights a random red or green LED, waits for an answer over serial, and plays a tune to show whether it matched. Consecutive matches build up a score.

## Based on OPS 2.0

This project is based on [Project 7: Serial Communication](https://openproject.space/projects/7-serial-communication/) from OPS 2.0 by IEEE at UCLA. The original is a two-person "Red Light, Green Light" game that teaches UART. A player presses GO or STOP in a Processing app on a computer, the answer travels over an HC-05 Bluetooth module, and the Arduino checks it against a random stoplight.

My version keeps the core idea: a random red or green signal, an answer received over serial, tone feedback, and a score that resets after a wrong answer.

| Feature | OPS 2.0 specification | This project |
|---|---|---|
| Player input | GO/STOP buttons in a Processing app | `G` or `R` typed in the Serial Monitor |
| Connection | HC-05 Bluetooth | Wired serial |
| Score display | Processing app | Text sent over serial |
| Score indicator | White LED blinks once per point | Not included |
| Correct answer | 0.5 s happy tone | Short rising tune and green LED |
| Wrong answer | Red LED and low tone for 5 s | Red LED and low tune for under 1 s |
| Push button | Resets the score | Sends `reset`; score is not cleared |
| Volume control | Potentiometer in series with speaker | Fixed 220 Ω resistor |
| Button debouncing | 10 kΩ and 0.1 µF | Same |

## Breadboard Example

![Breadboard build](media/breadboard.jpg)

<img src="media/nano_closeup.jpg" width="500" alt="Close-up of the Arduino Nano wiring">

## Features

- Random red or green signal each round
- `G` or `R` answers received over serial at 9600 baud
- Separate tunes for right and wrong answers
- Streak score that resets to zero after a miss
- Push button with pull-down resistor and capacitor that sends a `reset` message

## Hardware

- Arduino Nano (a second one for the relay sketch)
- Red LED and green LED
- Piezo buzzer
- Push button
- Three 220 Ω resistors, one 10 kΩ resistor
- 0.1 µF capacitor
- Breadboard, jumper wires, USB cable

## Wiring

![Circuit schematic](media/schematic.png)

| Controller pin | Connects to |
|---|---|
| D2 | Red LED through 220 Ω, then GND |
| D3 | Green LED through 220 Ω, then GND |
| D6 | Button (other side to 5V), with 10 kΩ and 0.1 µF to GND |
| D7 | Buzzer through 220 Ω, then GND |

For the two-board link, each board's TX connects to the other's RX. This project assumes the two Nanos share a common ground, although the schematic does not draw that connection for the second board. Disconnect the TX and RX wires while uploading a sketch.

## UART Communication

UART (Universal Asynchronous Receiver Transmitter) sends data one bit at a time without a shared clock line. Instead, both sides agree on a speed, which is 9600 baud in this project. Each Nano sends on TX (D1) and receives on RX (D0), so the wires cross between boards.

With the Arduino default format (8N1), each byte is sent as 1 start bit, 8 data bits and 1 stop bit:

$$t_{byte} = \frac{10\ bits}{9600\ bits/s} \approx 1.04\ ms$$

How the sketches use it:

| Function | Use in this project |
|---|---|
| `Serial.begin(9600)` | Both sketches set the same baud rate |
| `Serial.available()` | Both sketches wait until a byte has arrived |
| `Serial.read()` | Reads one byte: the controller's answer, or the byte to echo |
| `Serial.write()` | The second board echoes the byte back |
| `Serial.println()` | The controller sends `reset` and the score as text |

The controller compares a single character (`G` or `R`) with its current signal. Any other byte, including a newline, counts as a wrong answer.

D0 and D1 are also used by the USB connection. Disconnect the wires between the boards while uploading a sketch or playing from the Serial Monitor.

## Button Debouncing

A push button's contacts "bounce" when pressed or released, switching on and off several times before settling. The microcontroller can read this as several presses. This project smooths the signal with a resistor and capacitor.

![RC debouncing circuit](media/capacitor_debouncing.png)

*Circuit diagram from [OPS 2.0 Project 7](https://openproject.space/projects/7-serial-communication/).*

Here `Vdd` is 5V, `S1` is the push button, `R1` is 10 kΩ, `C1` is 0.1 µF and `Vout` goes to pin D6.

- **Pressed:** the capacitor charges almost instantly through the switch, and D6 reads HIGH.
- **Bouncing:** during brief gaps in contact, the capacitor holds the voltage up.
- **Released:** the capacitor drains through the resistor, and D6 falls to LOW. The resistor also keeps the pin from floating.

The voltage after the switch opens is:

$$V_{out}(t) = V_{dd}\,e^{-t/RC}, \qquad RC = 10\,k\Omega \times 0.1\,\mu F = 1\ ms$$

The ATmega328P is guaranteed to read LOW below 1.5 V (0.3 × 5 V), which takes:

$$t = RC \ln\left(\frac{5}{1.5}\right) \approx 1.2\ ms$$

This filters very short bounces. Longer bounces may still get through, so a software delay check or a larger capacitor could be added.

## Code Structure

| File | Purpose |
|---|---|
| `SC_Controller.ino` | Game logic, LEDs, button, scoring |
| `SC_Processing.ino` | Relay for a second board: echoes each received byte after 1 s |
| `tunes.h` | Note playback and the two tunes |
| `pitches.h` | Note frequency constants |

## Getting Started

Each `.ino` file is a separate sketch and needs its own folder. Put `tunes.h` and `pitches.h` in the `SC_Controller` folder.

To play with one board:

1. Upload `SC_Controller.ino`.
2. Open the Serial Monitor at **9600 baud** with line ending set to **No line ending**.
3. When an LED lights, send `G` for green or `R` for red (uppercase).

## Equations

**LED current**, assuming a forward voltage of about 2 V (varies by LED):

$$I = \frac{V_{supply} - V_f}{R} = \frac{5 - 2}{220} \approx 13.6\ mA$$

**Note length**, including the pause after it, where *n* is the duration value:

$$t_{note} = 60n + \frac{60n}{3} = 80n\ ms$$

The good tune lasts about 720 ms and the bad tune about 800 ms.

**Chance of guessing** *k* rounds in a row without seeing the LED:

$$P = \left(\tfrac{1}{2}\right)^k$$

## Concepts Learned

- Serial (UART) communication between a device and a host or second board
- Digital input and output
- Pull-down resistors and hardware debouncing
- Current-limiting resistors
- Random number generation
- Generating tunes with `tone()`
- Organizing code with header files

## Known Limitations and Future Improvements

- The two sketches do not yet play a game together. Neither sends an answer first, and the relay later echoes the score text back, which the controller reads as wrong answers.
- The button only sends `reset`. It does not clear the score, and is only checked at the start of a round.
- Without `randomSeed()`, the LED sequence repeats after every restart.
- `playgoodtone()` and `playbadtone()` are missing the `void` return type.
- Waiting for serial input and `delay()` calls block the program.
