# Trust Issues

A pixel-art ragebait platformer that runs in the browser. Open `index.html` to play. There is nothing to install.

Six short levels full of lies: floors that crumble, ground that isn't there, spikes that pop up or slide at you, blocks that fall on your head, invisible blocks that bonk you out of a jump, doors that run away or bite, springs that launch you into the ceiling, controls that flip, and a wall that chases you.

## Controls
- **Move:** ← → or A / D
- **Jump:** Space / ↑ / W. Hold it to jump higher, tap it for a small hop.
- **Restart:** R
- **Menu:** Esc

On phones, on-screen buttons appear.

## Making your own levels
Levels are in the `LEVELS` array near the top of the script in `index.html`. Each row is run-length encoded: `22#2.` means 22 ground tiles followed by 2 empty tiles. The tile legend is in the comment just above the array.
