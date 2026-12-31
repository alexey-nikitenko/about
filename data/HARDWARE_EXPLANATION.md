# Wiring and Hardware

How to connect RoboArm, and what each part does. The pin numbers here match the firmware in your kit.

![Wiring diagram: the Pico connects to the PCA9685 with four wires, the servos plug into channels 0 to 5, and the 5 V supply connects to V+](../images/roboarm_wiring.svg)

> **Unplug the USB cable and the 5 V supply before you connect or move any wire.**

## Pico to PCA9685

| PCA9685 | Raspberry Pi Pico | Pin on the board |
| --- | --- | --- |
| SDA | GP0 | 1 |
| SCL | GP1 | 2 |
| VCC | 3V3(OUT) | 36 |
| GND | GND | 38 |

`OE` stays empty. `VCC` only runs the chip. The motors get their power from `V+`.

## Servos

| Joint | Left arm | Right arm |
| --- | --- | --- |
| Shoulder | Channel 3 | Channel 0 |
| Elbow | Channel 4 | Channel 1 |
| Finger | Channel 5 | Channel 2 |

Left and right are as you sit at the keyboard. The left arm types Q, W, E and R. Channels 6 to 15 are free.

| Servo wire | PCA9685 row |
| --- | --- |
| Brown | GND |
| Red | V+ |
| Orange | PWM |

## Rotary encoders

Each encoder moves one arm. Turn it to move the joint. Press it to switch between shoulder and elbow. The finger has no encoder, so move it with its slider in the app.

| Encoder pin | Left arm | Right arm |
| --- | --- | --- |
| CLK | GP21 | GP26 |
| DT | GP22 | GP27 |
| SW | GP19 | GP20 |
| + | 3V3(OUT) | 3V3(OUT) |
| GND | GND | GND |

Use 3.3 V, never 5 V: the Pico's pins can't take 5 V. If an arm turns the wrong way, swap CLK and DT.

## 5 V power supply

Connect this last.

1. **+** goes to **V+** on the green screw terminal, and **−** goes to **GND**.
2. Put the 1000 µF capacitor across the same two screws, with its striped leg on GND.
3. Check + and − once more. Swapped wires can ruin the driver and the servos.

- Use 5 V and 3 A. 2 A is the minimum.
- Never join V+ to VCC, and never power the servos from the Pico.
- The Pico gets its power from the USB cable.

## Optional: switch, lights and stop button

RoboArm works without these. Add them if you want them.

| Part | Pico pin | What it does |
| --- | --- | --- |
| Mode switch | GP15 to GND | Open: Mechanical mode. Closed: Digital mode. It is read when the Pico starts. |
| Green LED, with a 330 Ω resistor | GP16 to GND | On in Mechanical mode |
| Blue LED, with a 330 Ω resistor | GP17 to GND | On in Digital mode |
| Stop button | GP14 to GND | Stops the current movement |

Two things to know:

- **The mode switch works only until you choose a mode in the app.** The Pico remembers the app's choice and ignores the switch from then on.
- **The stop button doesn't cut the power.** The motors keep holding their position, and the Pico then restarts in Digital mode. Choose **Mechanical (RoboArm)** in the app to use the arms again. To be sure that the arms stop, switch off the 5 V supply.

## How it works

```
App on your computer
   │  USB
Raspberry Pi Pico
   │  2 wires (SDA and SCL)
PCA9685 servo driver
   │  6 channels
6 servos: 3 in each arm
```

1. The app tells the Pico where each joint should go. `M 0 90 500`, for example, means "move servo 0 to 90 in 500 milliseconds".
2. The Pico moves the shoulder and elbow in small steps, so they glide. Longer moves can take more time than you asked for. The finger moves at once, so it can press a key.
3. The PCA9685 sends each servo a steady signal, and gives the motors their own power.

The servo driver is there because the servos need more current than the Pico can supply. It also needs only two signal wires for all six servos.

## Servo positions

The app counts from 0 to 200, with **100 in the middle**. These are not exact degrees.

| Joint | Lowest | Middle | Highest |
| --- | --- | --- | --- |
| Shoulder | 10 | 100 | 190 |
| Elbow | 20 | 100 | 180 |
| Finger | 10 | 100 | 200 |

The firmware doesn't go past these limits, even if a slider does. If a servo buzzes at the end of its travel, move it back a little: it is pushing against its stop.

| Position | Signal |
| --- | --- |
| 0 | 500 µs |
| 100 | 1500 µs |
| 200 | 2500 µs |

Next: [Getting Started](README.md) or [Using the App](APP_GUIDE.md).
