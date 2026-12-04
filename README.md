# Blink Lab — Wire · Code · Blink

**Blink Lab** is an interactive, in-browser tutorial that teaches you to build your first Raspberry Pi circuit: making an LED blink. Blinking an LED is the hardware version of "Hello World" — if the LED flashes, you know the Pi, the wiring and the code all work.

There is nothing to install. Open the app on GitHub Pages and follow the steps.

![Blink Lab on desktop](images/overview.png)

## What you will learn

- Which parts you need for a basic LED circuit, and which you don't
- How to wire a Raspberry Pi, T-Cobbler Plus and breadboard together
- How the long and short legs of an LED work, and why a 220 Ω resistor is needed
- How to put a short Python program (`led.py`) in the right order
- How to run it, watch the LED blink, and stop it with `Ctrl+C`

Blink Lab is based on the [Blinking LED Project](https://martinsolent.github.io/Raspberry_Pi_3/docs/section-2/) walkthrough, which credits NERDCAVE's LED Control tutorial.

## How to use the app

### The screen

| Area | What it does |
| --- | --- |
| **Progress bar** (top) | Shows how many of the 10 steps you have completed. |
| **Board / viewer** (left) | A 3D view of the Raspberry Pi, T-Cobbler and breadboard where you build the circuit. |
| **Parts tray** (under the board) | Your available parts. Drag one onto the board, or tap a part and then tap where it goes. |
| **Lesson panel** (right) | Instructions for the current step, split into tabs: **Overview**, **Pinout**, **Why it works** and **Parts**. |
| **Try it yourself** | The terminal and code for the final steps, plus a **Circuit path** showing whether your wiring is complete. |
| **Bottom bar** | Jump to Home, Steps, Parts, Run simulation and Settings. |

### The 10 steps

1. **Gather your kit** – Pick the six parts you need. Three parts on the shelf (10 kΩ resistor, push button, buzzer) don't belong in this project.
2. **Mount the T-Cobbler** – Bring every GPIO pin onto the breadboard.
3. **Connect the ribbon cable** – Cobbler end first, then the Pi.
4. **Ground wire** – Put GND on the power rail.
5. **Signal wire** – Carry GPIO17 down to the LED.
6. **Add the resistor** – A 220 Ω resistor (red-red-brown) limits the current.
7. **Fit the LED** – Long leg to the signal, short leg to ground.
8. **Check Python** – Make sure Python 3 is ready.
9. **Write led.py** – Put the lines of the program in the correct order.
10. **Run it** – Watch the LED blink, then stop with `Ctrl+C`.

Complete each step to unlock the **Next** button. Use **Back** to revisit a step, or open **Steps** in the bottom bar to jump anywhere.

### Moving around the board

- **Pan:** drag, or use `W` `A` `S` `D`
- **Rotate:** `Q` / `E`, or the rotate buttons
- **Zoom:** scroll, or the **+** / **−** buttons
- **Toolbar buttons:** switch between 3D and top-down view, toggle part labels and T-Cobbler pin labels, show a **hint** ("show me where"), and **redo** the current step

### Stuck?

- Press the **lightbulb** button for a hint showing where a part goes.
- Read the **Pinout** and **Why it works** tabs for explanations.
- Use the **redo** button to reset just the current step.

### Settings

Open **Settings** from the bottom bar to turn on **Dark mode** (handy in low light), toggle the **3D view**, show or hide **Part labels** and **Cobbler pin labels**, or **Start over** to clear all progress.

### On your phone

The layout adapts to small screens, so you can follow along beside your real kit.

<img src="images/mobile.png" alt="Blink Lab on a phone" width="320">

## What you'll need for the real build

Raspberry Pi, T-Cobbler Plus with ribbon cable, breadboard, 2 male-to-male jumper wires, an LED and a 220 Ω resistor. For the code you'll need Python 3 and Visual Studio Code with the Python extension.
