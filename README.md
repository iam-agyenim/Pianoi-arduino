# Mini Arduino piano

Three buttons play three notes on a piezo buzzer, and a potentiometer bends
the pitch of all of them.

| Button pin | Note | Frequency |
|---|---|---|
| 2 | C4 | 262 Hz |
| 3 | E4 | 330 Hz |
| 4 | G4 | 392 Hz |

C, E and G together make a C major chord, so any combination sounds in tune.

The potentiometer on **A0** scales every note by **0.8× to 1.2×**:
`map(potValue, 0, 1023, 80, 120) / 100.0`. `map` works with whole numbers,
so the multiplier moves in steps of 0.01. The buzzer is on **pin 8**, driven
with `tone()`; when no button is held, `noTone()` silences it.

`TODO(you):` add a photo or short clip, and say which class this was for.

## Wiring

| Part | Pin |
|---|---|
| Piezo buzzer | 8 |
| Buttons (C, E, G) | 2, 3, 4; pressed = HIGH, so each needs a pull-down resistor to GND |
| Potentiometer wiper | A0 |

## Known limits

- **One note at a time.** `tone()` can only play one frequency per pin.
  If several buttons are held, each `tone()` call replaces the last, so the
  highest-numbered pressed button (G) is what you hear.
- The buttons use `INPUT`, not `INPUT_PULLUP`, so without external
  pull-down resistors the pins float and notes play at random.

`TODO(you):` if you used AI coding assistants on this, add the line "Built with help from AI coding assistants."
