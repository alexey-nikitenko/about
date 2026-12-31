# RoboArm: Getting Started

RoboArm is a pair of 3D-printed arms that press real keys on a 75% keyboard. You control them from an app on your computer: teach the keys once, then type text, run scripts or use your voice.

New here? Follow the five steps below in order. Set up the Pico **before** you assemble the arms, because the Pico is also what centers the servos.

## The guides

| Guide | Use it to |
| --- | --- |
| **Getting Started** (this page) | See the whole path, from download to first word |
| [Pico Setup](PICO_SETUP.md) | Put the firmware on the Raspberry Pi Pico |
| [Wiring and Hardware](HARDWARE_EXPLANATION.md) | Connect the servos, encoders and power |
| [Using the App](APP_GUIDE.md) | Look up any button, script step or voice command |
| [Troubleshooting](TROUBLESHOOTING.md) | Fix a problem |

## What you need

| Qty | Part |
| --- | --- |
| 1 | Raspberry Pi Pico with pin headers |
| 1 | PCA9685 16-channel servo driver |
| 6 | MG90D micro servos, with their horns and screws |
| 2 | Rotary encoders with a push button |
| 4 | 695ZZ bearings, 5x13x4 mm |
| 1 | 5 V power supply, 3 A (2 A minimum) |
| 1 | 1000 µF capacitor, 10 V or more |
| 1 | Micro-USB **data** cable (a charge-only cable won't work) |
| 1 | Set of printed parts, screws and wires |

The [RoboArm page](https://aspeedsoftware.top/roboarm.html#parts) has the full list of screws and leads, the print settings and the 15-step assembly animation.

## Download your files

After you buy the kit, we share a Google link with you. It holds the STL files for printing and the app for Windows, macOS and Ubuntu. Can't find the link? [Write to us](mailto:donaspeed@gmail.com).

Download the app for your computer and put it in a normal folder, such as `Documents/RoboArm`. If it is a ZIP file, unzip it first. Don't run it from inside the ZIP or from a system folder such as `Program Files`, because the app saves your keys and scripts next to itself.

Keep these together in that folder:

| Item | What it is |
| --- | --- |
| `RoboArmController` | The app (`RoboArmController.exe` on Windows). There is nothing to install. |
| `pico_firmware` | The files for the Pico |
| `vosk-model` | Speech recognition. Keep it next to the app. |
| `keys.json` | Your taught keys. It arrives with sample keys from our own robot. |
| `scripts.json` | Your scripts. It arrives with a few examples. |

The other `.json` files are not used in this version. Leave them where they are.

## Step 1: Set up the Pico

Follow [Pico Setup](PICO_SETUP.md). You install CircuitPython, add five libraries and copy the firmware.

## Step 2: Wire the boards and center the servos

1. With everything unplugged, connect the Pico, the PCA9685 and the 5 V supply as shown in [Wiring and Hardware](HARDWARE_EXPLANATION.md).
2. Plug the six servos into the PCA9685. Leave the horns off.
3. Switch on the 5 V supply, then plug the Pico into USB.

The servos turn to their middle position. The app shows this position as **100**. Unplug everything again without turning the shafts.

> **Keep your hands clear.** All servos move to the middle every time the Pico starts, and again when you switch back to Mechanical mode.

## Step 3: Build the arms

Follow the [15-step animation](https://aspeedsoftware.top/roboarm.html#build), or [watch it on YouTube](https://www.youtube.com/watch?v=UsFXgdTPbRY). Fit the horns while the servos are still centered.

## Step 4: Connect the app

1. Switch on the 5 V supply and plug the Pico into USB.
2. **Then** open the app. It looks for ports only when it starts. The first time, see [Open the app for the first time](#open-the-app-for-the-first-time).
3. Choose the Pico in **Pico Port** and click **Connect**.
4. Look at **Pico Logs** at the bottom. This line means that you are connected:

```
STATUS: MODE=MECHANICAL, ANGLES=100,100,100,100,100,100
```

Two ports for one Pico is normal. If the `STATUS` line doesn't appear, click **Disconnect** and try the other port.

5. On the **Servo & Key Control** tab, drag each slider a little and let go. The right joint should move:

| Slider | Arm | Joint |
| --- | --- | --- |
| S3, S4, S5F | Left arm | Shoulder, elbow, finger |
| S0, S1, S2F | Right arm | Shoulder, elbow, finger |

Left and right are as you sit at the keyboard. If the wrong joint moves, check the [servo channels](HARDWARE_EXPLANATION.md#servos).

### Open the app for the first time

| Computer | What to do |
| --- | --- |
| Windows | Open `RoboArmController.exe`. If a warning appears, choose **More info**, then **Run anyway**. |
| macOS | Open `RoboArmController`. If macOS blocks it, go to **System Settings > Privacy & Security** and choose **Open Anyway**. |
| Ubuntu | In a terminal, go to the app's folder and run the two commands below. |

```
chmod +x RoboArmController
./RoboArmController
```

If macOS says that it can't run the file, use the same two commands in Terminal.

The Pico has a different port name on each system: `COM` and a number on Windows, `usbmodem` on macOS and `ttyACM` on Ubuntu.

## Step 5: Teach your first keys

**Clear the sample keys first.** They belong to our robot and will send your arms to the wrong place. Close the app, open `keys.json` in a text editor such as Notepad, replace everything in it with the line below, and save:

```json
{"left_arm": {}, "right_arm": {}}
```

Open the app again and connect. No keys should be green now. To teach a key:

1. Click the key on the **Visual Keyboard**. The app chooses the arm for you.
2. Move the finger above the middle of the key. Use the sliders, or turn that arm's encoder. Pressing the encoder switches between shoulder and elbow.
3. Click **Hover Pos**.
4. Move only the finger slider until the key goes down. Go in small steps and stop as soon as it clicks.
5. Click **Press Pos**.
6. Click **Test**. The arm should press the key once.
7. Click **Save**. The key turns green.

**Set angle** (normally 100) is also the height at which the finger travels between keys. At 100 both fingers must clear the keys. If they don't, raise the arms on their posts.

> Nothing stops the two arms from hitting each other. Move one arm at a time while you teach, and keep a hand near the 5 V switch.

## Type your first words

Teach these eight keys: **H, E, L, O, SPACE, W, R, D**.

1. Click in a text editor or note on the computer that the keyboard belongs to.
2. Open the **Typer** tab and enter `hello world`.
3. Click **Type It!**

If the keyboard is connected to the same computer as the app, click into the text editor straight after **Type It!**

For capital letters, also teach **LSHIFT** and **RSHIFT**. For new lines, teach **ENTER**.

## What to do next

- Teach the rest of the keys.
- [Make a script](APP_GUIDE.md#scripts) for something you do often.
- [Set up voice commands](APP_GUIDE.md#voice).
- Try [Digital mode](APP_GUIDE.md#modes), where the Pico acts as a USB keyboard and mouse and the arms stay still.
- Back up `keys.json` and `scripts.json`. Copy them back after you install an update.

## Stay safe

- Switch off the 5 V supply before you touch the arms or the wiring. That is the only sure way to stop them.
- **EMERGENCY STOP ALL MOTORS** in the app releases the motors, but a running script continues when you close its message. Switch off the 5 V supply **before** you click OK. See [Stopping the arms](APP_GUIDE.md#stopping).
- Don't leave RoboArm running alone, and keep children and pets away from it.

## Get help

Look in [Troubleshooting](TROUBLESHOOTING.md) first. If you are still stuck, [write to us](mailto:donaspeed@gmail.com) and include the text from **Pico Logs** and a photo of your wiring.
