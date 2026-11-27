# Noah's Number Blocks 🟥🟧🟨🟩🟦🟪

A little 3D number-block game made for Noah. Runs right in the browser — phones, tablets, and computers.

**Play it:** https://smcoyle.github.io/numpyblocks/

## How to play
- **Drag** a buddy onto another buddy to **join** them (1 + 1 = 2!) — all the way up to **1000**
- **Tap** a buddy to **split** it. Small buddies split where you tap; big ones split by place value
  (tap the ones → 340 + 7, tap a ten → 337 + 10, tap a hundred → 247 + 100)
- ➕ adds a **1**, a **10**, or a **100**
- Drag the grass to spin around, pinch / scroll to zoom (the camera backs up automatically for big buddies)
- 🎯 challenge mode · 🧹 tidy up · 🎵 music · 🔊 sound · ↺ start over

Big numbers look like the show's place-value style: tens are columns with coloured borders
(20s orange, 30s yellow… 70s rainbow), hundreds are 10×10 checkerboard squares stacked front to back,
and 1000 is a giant 10×10×10 red cube.

Every so often, joining blocks brings a *knock knock knock*… **DELIVERY! FOR NOAH!!!** 🐶
and splitting them brings a surprise **MEOWAH!** 🐱

Now and then a square-headed cat pops out of the grass and shouts **"NOAH!"** —
tap him quick and **every block gets 1 bigger!**

Grown-up keys: `D` = dog, `C` = cat, `N` = Noah cat, `1` / `0` / `H` = add a 1 / 10 / 100.

## Custom sounds
Drop your own recordings into [`sounds/`](sounds/README.md) to replace the robot voice or the music.

Everything else is a single file: `index.html` (uses [three.js](https://threejs.org) from a CDN).
