# Pico Setup

This puts the RoboArm firmware on your Raspberry Pi Pico. You do it once. You don't need Thonny or any programming.

> The firmware runs on **CircuitPython**, not MicroPython. If your Pico has the older MicroPython version (`main.py` and `servo.py`), follow all the steps below. They replace it.

## Before you start

You need:

- the Raspberry Pi Pico and a micro-USB **data** cable
- the `pico_firmware` folder that came with the app
- an internet connection

Leave the 5 V supply switched off.

## Step 1: Install CircuitPython

The firmware was built with CircuitPython **10.x** libraries, so we recommend version 10.x.

1. Open the [CircuitPython page for the Pico](https://circuitpython.org/board/raspberry_pi_pico/). The big button there may offer a newer version. For 10.x, scroll to **Previous Versions**, choose **Browse S3** and open the `en_US` folder.
2. Download the newest `.uf2` file for version 10. Skip any with `alpha`, `beta` or `rc` in the name.
3. Hold down the white **BOOTSEL** button on the Pico, plug in the USB cable, then let go.
4. A drive called **RPI-RP2** appears. Drag the `.uf2` file onto it.

After a few seconds that drive disappears and a new one called **CIRCUITPY** appears.

A Pico W or Pico 2 needs its own CircuitPython file. We describe the original Pico here.

## Step 2: Add the libraries

The libraries are not in the `pico_firmware` folder. They must have the **same first number** as your CircuitPython: 10.x with 10.x.

1. Open [circuitpython.org/libraries](https://circuitpython.org/libraries) and download the **Bundle for Version 10.x**.
2. Unzip it and open its `lib` folder.
3. On the CIRCUITPY drive, open the `lib` folder. Create it if it isn't there.
4. Copy these five items into it:

| Copy this | Type |
| --- | --- |
| `adafruit_pca9685.mpy` | File |
| `adafruit_motor` | Folder |
| `adafruit_bus_device` | Folder |
| `adafruit_register` | Folder |
| `adafruit_hid` | Folder |

Don't copy the whole bundle. It is too big for the Pico.

Skip `download_libraries.bat` in the firmware folder: it downloads the 9.x libraries, which don't match.

## Step 3: Copy the firmware

From `pico_firmware`, copy these three items to the top of the CIRCUITPY drive. Replace the `code.py` that is already there.

- `boot.py`
- `code.py`
- the `roboarm` folder

The drive should now look like this:

```
CIRCUITPY
├── boot.py
├── code.py
├── lib
│   ├── adafruit_pca9685.mpy
│   ├── adafruit_bus_device
│   ├── adafruit_hid
│   ├── adafruit_motor
│   └── adafruit_register
└── roboarm
    ├── __init__.py
    ├── config.py
    ├── encoder.py
    ├── hid_mode.py
    ├── mechanical_mode.py
    ├── safety.py
    └── servo_controller.py
```

## Step 4: Restart and check

1. Eject the CIRCUITPY drive, unplug the Pico and plug it in again.
2. Open the RoboArm app, choose the port and click **Connect**.
3. **Pico Logs** should show `STATUS: MODE=MECHANICAL` and six angles.

That's it. Go on to [Wiring and Hardware](HARDWARE_EXPLANATION.md), or back to [Getting Started](README.md).

## Check that the Pico sees the servo driver

Do this once the PCA9685 is wired. Keep your hands clear of the arms.

1. In the app, connect to the Pico.
2. Choose **Digital (USB HID)**, wait three seconds, then choose **Mechanical (RoboArm)** again. The Pico restarts and shows its start-up messages.
3. Look for these lines in **Pico Logs**:

| Message | Meaning |
| --- | --- |
| `Found devices at ['0x40', ...]` | The driver is connected |
| `No devices found on bus` or `Hardware init failed` | Check SDA, SCL, VCC and GND |
| `PCA9685 lib missing` | A library is missing. Repeat step 2. |
| `Simulated: True` | The Pico answers, but it can't move any servo. Look for one of the messages above. |

## Update the firmware

Copy the new `boot.py`, `code.py` and `roboarm` folder over the old ones, then unplug the Pico and plug it in again. Your keys and scripts are on the computer, so they aren't affected.
