# Trust Issues

A pixel-art ragebait platformer that runs in the browser. Open `index.html` to play. There is nothing to install.

Eighteen short levels, each built around lies you only learn by dying:

1. **Totally Normal Level:** the floor gives way before the exit, and the door runs away.
2. **Mind Your Head:** a "coin" block fires a spikeball that follows you. An invisible block punishes holding jump. Spikes pop out of flat ground, and the "EXIT" door has teeth.
3. **Heads Up:** stones fall from the ceiling. One of two identical springs launches you into spikes. A spike block slides at you.
4. **Free Coins:** a coin trail sits over fake ground. The door at the top of the tower bites. The real exit is behind a wall you can walk through.
5. **Opposite Day:** your controls flip while you cross lava on a collapsing bridge.
6. **Run.:** a spike wall chases you through everything.
7. **Leap of Faith:** an invisible floor with a hole in it, and fake spikes next to real ones. The visible bridge is fake; the real one is invisible.
8. **Bait and Switch:** the ground moves when you jump near it. Islands run away or slide toward you, and floors drop if you jump. There's also a fake checkpoint.
9. **Just Kidding:** the exit at the end is fake and sends you back to the start. The real exit is somewhere you never looked.
10. **Every. Single. Jump.:** ten jumps, and each one has its own trick.
11. **Lights Out:** it's pitch dark apart from occasional lightning. Glowing coins lie, and you can hear the spikes click.
12. **Run. Again.:** the wall is back, and this time the new tricks come with it.
13. **Greed:** the door stays locked until you hold every coin. Each coin sits on its own trap, and the greenish ones are not coins.
14. **Do Not Press:** buttons swap which blocks are solid. The signs lie about which ones to press, and one button hides inside a wall that closes on you.
15. **Upside Down:** the picture flips, rotates and mirrors as you go. The controls never change.
16. **The Pit:** one pit kills you, the sparkling ones drop you back in from the sky. The exit runs somewhere you can only reach by falling.
17. **Red Light:** an eye opens on a rhythm. Anything moving while it watches dies, and some of its warnings are fake.
18. **Echo:** a shadow repeats everything you did a moment ago. Touch it and you die, and the key is at the far end of the level.

Skulls mark where you died before. Some signs change what they say the more you fail.

## Controls
- **Move:** ← → or A / D
- **Jump:** Space / ↑ / W. Hold it to jump higher, tap it for a small hop.
- **Restart:** R
- **Menu:** Esc

On phones, on-screen buttons appear.

## Making your own levels
Levels are in the `LEVELS` array near the top of the script in `index.html`. Each row is run-length encoded: `22#2.` means 22 ground tiles followed by 2 empty tiles. The full tile legend is in the comment just above the array.
