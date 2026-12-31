# Troubleshooting

Find what you see, then try the fixes from top to bottom. **Pico Logs**, at the bottom of the app, often names the cause.

## Connection

### The Pico isn't in the port list

1. Close the app and open it again. It looks for ports only when it starts.
2. Try another USB cable. Many cables only charge.
3. Look for a drive called CIRCUITPY. If it isn't there, repeat [Pico Setup](PICO_SETUP.md).

### "Failed to connect"

1. Another program may be using the port. Close Thonny, Mu, the Arduino IDE and any second copy of the app.
2. On Ubuntu, your user may not be allowed to use the port. Run `sudo usermod -aG dialout $USER` in a terminal, then restart the computer.

### It connects, but no STATUS line appears

1. Click **Disconnect** and try the Pico's other port.
2. Check that `code.py` and the `roboarm` folder are at the top of the CIRCUITPY drive.

### A CIRCUITPY drive is still there. Is that a problem?

No, that is normal. Just don't delete the files on it.

## The arms

### No servo moves

1. Is the 5 V supply on, with + on **V+**?
2. Is the mode **Mechanical (RoboArm)**?
3. Look for `Simulated: True`, as described in [Check that the Pico sees the servo driver](PICO_SETUP.md#check-that-the-pico-sees-the-servo-driver).
4. Check the four wires: GP0 to SDA, GP1 to SCL, 3V3 to VCC, GND to GND. Older versions of this guide said GP4 and GP5. That was wrong.

### The wrong arm or joint moves

Compare the plugs with the [servo channels](HARDWARE_EXPLANATION.md#servos). The left arm is on 3, 4 and 5, and the right arm is on 0, 1 and 2. Older versions of this guide had them the other way round.

If you have already taught keys, move the plugs, then teach the keys again.

### The servos shake, or the Pico restarts

1. Use a 5 V supply with 3 A, and add the 1000 µF capacitor.
2. Check that the supply's GND, the PCA9685's GND and the Pico's GND are connected.
3. Move each arm by hand with the power off. It should swing freely.

### A servo buzzes or gets hot

It is pushing against something. Move it away from the end of its travel. On a taught key, record **Press Pos** a little higher.

### The arms jump when I start the Pico

That is normal. They go to the middle position (100) every time.

### The arms suddenly stopped and the app shows Digital HID

The stop button on GP14 was pressed, or the Pico had a problem in Mechanical mode. Choose **Mechanical (RoboArm)** again. If it goes back to Digital, read the `Mechanical mode failed` line in **Pico Logs**.

### An encoder does nothing, or turns the wrong way

1. Check its pins in [Rotary encoders](HARDWARE_EXPLANATION.md#rotary-encoders).
2. If it turns the wrong way, swap CLK and DT.
3. The sliders don't follow the encoders. Click **Get HW Data** to update them.

## Typing

### The finger misses the key

Click the key in **Saved Keys**, record **Hover Pos** and **Press Pos** again, and save. If all keys are off by the same amount, the keyboard has moved. Put it back and mark its place with tape.

### The key isn't pressed, or is pressed twice

Record **Press Pos** a little lower if it isn't pressed, or a little higher if it repeats.

### The arms go to strange places

The sample keys are still in `keys.json`. Clear them as described in [Getting Started](README.md#step-5-teach-your-first-keys).

### Some letters are missing

Those keys haven't been taught. **Pico Logs** says `is not calibrated`. For capital letters, teach LSHIFT and RSHIFT.

### "has no attribute '_move_to_position'"

Your script has a **Hold**, **Release** or **Combo** step. In this version those work in Digital mode only.

### The Typer does nothing in Digital mode

The Typer moves the arms, so it needs Mechanical mode. In Digital mode, use a script with a `TYPE:` step.

### Digital mode types the wrong symbols

The Pico types as a US keyboard. Set the computer's keyboard layout to US English.

### Digital mode does nothing

1. Click into the window where the text should go.
2. Check that `adafruit_hid` is in the `lib` folder on the Pico.
3. A few on-screen keys don't work in Digital mode. See [Good to know in Digital mode](APP_GUIDE.md#good-to-know-in-digital-mode).

## Voice

### "Vosk model not found"

The `vosk-model` folder must be next to the app, with exactly that name.

### It doesn't hear me

1. Allow desktop apps to use the microphone in your computer's privacy settings.
2. The app uses the first microphone that works. Unplug or disable the others.
3. Look for `Audio level` in **Pico Logs**. The number should rise when you speak.

### It hears me, but no script runs

1. **Last Heard** must match **Command Key (for voice)** word for word.
2. After you add or change a command, click **Stop Listening**, then **Start Listening**.
3. Check that the app is connected to the Pico.

## My keys or scripts are gone

The app keeps them in `keys.json` and `scripts.json` in its own folder. Check that you opened the same copy of the app. After an update, copy your two files into the new folder.

## Still stuck?

[Write to us](mailto:donaspeed@gmail.com). Include your operating system, the text from **Pico Logs** and a photo of your wiring.
