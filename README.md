# UBOAT – Synchronised Torpedo Detonation Calculator

A small web tool for the submarine simulator **UBOAT**. It tells you **when to launch each torpedo** (up to 4 targets) so that all of them hit **at the same moment**, before anyone can raise the alarm. It also has a built-in stopwatch with sound and colour cues.

**Open it:** https://&lt;your-username&gt;.github.io/&lt;repository-name&gt;/  
**English version:** add `/en.html` to the address. The page at the main address is in Italian.

## How to use

1. Measure each target and fill in one row per target (A–D):
   - **Torp. (kn)** – torpedo speed in knots (not the same for every torpedo type)
   - **Dist. (m)** – distance from your Uboat to the target, in metres
   - **Spd (kn)** – target speed in knots
   - **AOB (°)** – angle on the bow of the target (sign convention explained in the page notes)
2. The page picks by itself which target to fire at first (the one with the longest torpedo run) and lists the others in order, e.g. *"Fire at target B at 00:58"*.
3. Launch the first torpedo, then press **START**.
4. Launch each of the other torpedoes when the stopwatch reaches the time shown.

**Delay** is the stopwatch time at which to launch that torpedo; **Impact** is how long it runs before hitting.

## Stopwatch cues

- A low beep 20 seconds before a launch, and the row turns **yellow**.
- Short beeps at 3, 2 and 1 seconds; a long beep and a **red** row at launch time.
- The stopwatch stops by itself after the last launch.
- It asks the browser to keep the screen on while running (if the device allows it).
- **Reset** clears the stopwatch and the inputs, except the torpedo speed.

## Notes

- Keep your Uboat **stationary** for the whole attack, and measure distances and AOB right before launching the first torpedo.
- Calculations follow the formulas of the original calculator (see Credits); they assume constant target course and speed and straight torpedo runs.
- The tool runs entirely in your browser: nothing is sent anywhere. Your inputs are saved locally in the browser.

## Credits

This is a **non-profit reworking** of code taken from the UBOAT Calculator web page, https://uboat.yepdidthat.com/ — all rights to the original belong to its author(s). This project is not affiliated with them or with the game's developers, and is shared for free for the UBOAT community.
