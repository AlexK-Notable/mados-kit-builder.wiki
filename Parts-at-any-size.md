# Parts at any size

The list holds all 63 of the author's parts under his own names and numbers. Four kinds of part also come in sizes he does not make:

| Kind | Sizes | The author's own at |
|---|---|---|
| Block | 20 to 300 mm long, in 20 mm steps | 20, 40, 60, 80, 100 mm |
| Twist block | 20 to 300 mm | 20, 40, 60, 80, 100, 200 mm |
| Double twist block | 20 to 300 mm | 20, 80, 100 mm |
| Cover | 20 to 200 mm wide, 20 to 300 mm long | 20 x 20, 20 x 40, 20 x 100 mm |

Each has one card with a size stepper. At a size the author makes, the card shows his part. At any other size the builder makes the part itself, and labels it "(generated)".

## How a generated part is made

These parts repeat every 20 mm. The builder keeps them as 20 mm **sections**: a first, a middle and a last, each with its joints. A 220 mm block is a first section, nine middles and a last, put together in the browser. For printing, the sections are fused into one solid before the file is written.

The sections are cut from parts made with the author's own joint tools, so a generated part has the same plug and socket shapes as his.

The author's own blocks and twist blocks are kept the same way, each with its own end section carrying its embossed part number. Put back together, each matches the shape made from his file to within 0.03 mm.

## Parts that need the launcher

Wrap covers and hinges at other lengths, and parts with other plug strengths, are made by `serve.py`, which needs the Python packages and the author's files. Until both are there, "Make a part in another size" says which is missing. The README has the commands.

## Scale

"Kit scale" prints the whole kit larger. In a test print, parts at 1.5 times scale fitted slightly looser than at normal size.
