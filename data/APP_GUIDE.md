# Using the App

Look up any part of the RoboArm app here. If this is your first time, begin with [Getting Started](README.md).

## At a glance

| Where | What you do there |
| --- | --- |
| Top | Choose the mode and the keyboard layout, then connect |
| **Servo & Key Control** tab | Move the arms and teach keys |
| **Scripts & Voice** tab | Build scripts and run them by voice |
| **Typer** tab | Type text with the arms |
| **Pico Logs** | See what is happening, and why something failed |
| Red button | Stop the motors |

## Connect

Plug in the Pico **before** you open the app. The port list is made only when the app starts, so if the Pico isn't there, close the app and open it again.

Choose the Pico in **Pico Port** and click **Connect**. If you see two ports for the Pico, use the one that puts a `STATUS` line in **Pico Logs**.

## Modes

| | Mechanical (RoboArm) | Digital (USB HID) |
| --- | --- | --- |
| What happens | The arms press real keys | The Pico acts as a USB keyboard and mouse |
| Needs taught keys | Yes | No |
| Needs the arms and 5 V supply | Yes | No |
| Types on | The computer that the keyboard belongs to | The computer that the Pico is plugged into |
| Typer tab | Works | Doesn't work. Use a `TYPE:` script step. |
| Scripts and voice | Work, with some limits | Work |
| Mouse steps | Don't work | Work |

Connect first, then choose the mode. The Pico restarts, which takes about three seconds, and it remembers the mode when you unplug it.

**When you switch back to Mechanical, all servos move to the middle.** Keep your hands clear.

**OS Layout** changes only the names on the on-screen keys: WIN and ALT for Windows, CMD and OPT for macOS. The keys do the same thing.

## Move the arms

These controls are on the **Servo & Key Control** tab.

| Control | What it does |
| --- | --- |
| Sliders S0 to S5F | Move one joint when you let go. F marks the fingers. |
| **Set angle** + **Set All** | Sends all six servos to one position. 100 is the middle. |
| **Duration (ms)** | How long a slider move takes. Try 1000 for slow moves while you teach. Fingers always move at once. |
| **Get HW Data** | Updates the sliders after you have used the encoders |

**Set angle** is also the finger's travel height between keys. Leave it at 100 unless the fingers hit the keys on the way.

## Teach a key

1. Click the key on the **Visual Keyboard**. The app fills in **Key** and **Arm**.
2. Move the finger above the key and click **Hover Pos**.
3. Lower only the finger until the key clicks, then click **Press Pos**.
4. Click **Test**, then **Save**.

Green keys are saved. To correct one, click it in **Saved Keys**, record both positions again and click **Save**.

Each key belongs to one arm:

| Arm | Keys |
| --- | --- |
| Left | ESC, F1–F5, backquote and 1–7, TAB and Q–U, CAPS LOCK and A–J, left SHIFT and Z–M, left CTRL, WIN and ALT, SPACE |
| Right | F6–F12, 8 to BACKSPACE, I to \\, K to ENTER, comma to right SHIFT, right ALT, MENU and CTRL, arrows, INS, DEL, HOME, END, PGUP, PGDN |

### Check your saved keys

| Control | What it does |
| --- | --- |
| **Run** | Moves the arm above the chosen key without pressing it |
| **Use It** | Includes a key in the check |
| **Click** | Also presses the key during the check |
| **All** / **None** | Ticks or clears both boxes for every key |
| **Rep** + **Check** | Goes through the ticked keys, up to 100 times |
| **Delete** | Removes the chosen key |

## Type text

1. Open the **Typer** tab and enter your text.
2. Set **Typing Speed (ms delay)**. This is the pause after each key.
3. Click **Type It!** and click into the window where the text should go.

The Typer works in Mechanical mode only. It can type every character on a US keyboard, as long as you have taught the keys. For capitals and symbols such as `!` or `?`, teach **LSHIFT** and **RSHIFT**: one arm holds SHIFT while the other presses the key. Keys that you haven't taught are skipped, and **Pico Logs** tells you which.

## Scripts

A script is a list of steps that run in order.

### Make a script

1. Open the **Scripts & Voice** tab and enter a **Script Name**.
2. Choose an **Action Type** and click keys on the keyboard to add steps.
3. Add pauses with **Add Delay**. 1000 ms is one second.
4. For voice, enter what you will say in **Command Key (for voice)**.
5. Click **Save Script**.
6. Choose it in **Saved Scripts** and click **Run Script**.

To change a script, choose it in **Saved Scripts**, edit it and save it under the same name. New steps go to the end of the list.

### What each step does

| Step | How to add it | Mechanical | Digital |
| --- | --- | --- | --- |
| Press a key | **Press**, then click the key | Yes | Yes |
| Hold a key, let it go | **Hold** or **Release**, then click the key | Not in this version | Yes |
| Press keys together | **Combo Builder**, click the keys, **Add Combo Step** | Not in this version | Yes |
| Type text | Enter `TYPE: your text` in **Manual**, then **Add** | Lowercase letters, numbers, space, `-` and `=` | Yes, on a US keyboard layout |
| Wait | **Add Delay** | Yes | Yes |
| Move the mouse | **Move X**, **Move Y**, **Add Move** | No | Yes |
| Click the mouse | Choose a button, **Add Click** | No | Yes |
| Scroll | **Scroll**, **Add Scroll** | No | Yes |

> **Don't run combo scripts in Mechanical mode.** The examples `lock`, `run`, `select all`, `minimize`, `snipping tool` and `task manager` are combos. In Mechanical mode they can press the last key alone.

### Good to know in Digital mode

- These on-screen keys do nothing in a script: `` ` `` `[` `]` `\` `;` `'` `,` `.` `/` PGUP and PGDN. For the characters, use `TYPE:`. For the last two, enter `PRESS: PAGEUP` or `PRESS: PAGEDOWN` in **Manual**.
- `TYPE:` stops at a space followed by `(`. Several spaces in a row become one.
- Mouse moves start from where the pointer is now, up to 127 steps at a time. To the right and down are positive.
- A held key is let go after 30 seconds without another step.

### Examples for Digital mode

Lock Windows:

```
COMBO: LGUI L
```

Open Notepad and write in it:

```
COMBO: LGUI R
DELAY: 500 ms
TYPE: notepad
PRESS: ENTER
DELAY: 1000 ms
TYPE: Hello from RoboArm!
```

Enter each line in **Manual** and click **Add**.

## Voice

Voice commands start your saved scripts. They work without the internet, in English, in both modes.

1. Make a script and fill in **Command Key (for voice)**. Use one to three common English words without punctuation, such as `open notes`.
2. Click **Save Script**.
3. Click **Start Listening** and wait for "Listening for commands" in **Pico Logs**.
4. Say the whole phrase.

**Last Heard** shows what the app understood. The app must also be connected to the Pico, or the script won't run.

- **Added or changed a command?** Click **Stop Listening**, then **Start Listening**.
- **Which microphone?** The app uses the first one that works. To use another, unplug or disable the others in your sound settings.

## Stopping

| You want to | Do this |
| --- | --- |
| Stop everything for certain | Switch off the 5 V supply |
| Release the motors | Click **EMERGENCY STOP ALL MOTORS**. The arms go loose and may drop. |
| Stop a running script or the Typer | Click the red button, then switch off the 5 V supply **before you click OK in its message**. After OK the script goes on, so let it finish before you switch the supply back on. |

During a **Delay** step the red button reacts only when the delay ends. In Digital mode it does nothing, because the arms aren't in use.

## Back up your work

The app saves `keys.json` and `scripts.json` in its own folder. Copy both somewhere safe after you have taught your keys.
