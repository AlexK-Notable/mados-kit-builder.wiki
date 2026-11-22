# How parts join

MADOS works on a 10 mm grid. Every place a part can connect is called a **port** here: either a socket, or a plug of some kind.

## The rule

Two ports join when

1. one is a plug and the other a socket,
2. they are at the same spot,
3. they face each other, and
4. their joint directions line up. Each joint runs along a diagonal of its 10 mm cell, and a plug only enters a socket whose diagonal matches.

That last point is why a part sometimes fits one way and not a quarter turn round. It was measured from the author's own joint tools: a plug in a true socket overlaps it by about 1 mm³ (the click you feel), and a quarter turn off by about 17 mm³ (it does not go in).

## Kinds of plug

| Plug | Found on | How it goes in |
|---|---|---|
| snap | hinges and other parts that push on | pushed straight in |
| half snap | covers | pushed in; shallower, easier to remove |
| twist | twist blocks | set in and turned |
| diagonal | braces | slid in along the diagonal |

Plain blocks have sockets only, on every face. That is why two plain blocks never join directly: something with plugs, or a joiner, goes between them.

## Three other kinds of joint

- **The opening in the middle of each face tile of a block.** It is threaded. The grub joiner screws through it, and the bar joiners slide into the same channel. See [[Joiners]].
- **The hollow on the pointed side of a plate tile.** Plate joiners sit in it. See [[Joiners]].
- **Moving joints** inside one part: the leaves of a hinge and the panels of a wrap cover. Select the part to swing or fold it.

## What "fits" means in the builder

- Two parts may not occupy the same space. This is checked on 5 mm cubes.
- A part is accepted with only some of its plugs in sockets. In a test print a twist block held by one plug of four stayed on, but weakly, so the builder allows it and marks the part as partly joined.
- The builder checks that a part fits where it ends up. It does not check that you can physically get it there.

## How we know

The rule is checked against the real shapes: every placement the builder allows is tested as solid meshes, and must not overlap by more than the click. Two test prints (PLA, 0.2 mm and 0.12 mm layers) stand behind the rules for twist joints, joiners and plates.
