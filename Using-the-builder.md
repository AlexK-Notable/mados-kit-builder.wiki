# Using the builder

## Starting it

The quickest way is the copy on the web: https://alexk-notable.github.io/mados-kit-builder/

To run it on your own computer you need Python 3 and a current browser. In the repository's folder:

    python3 serve.py

opens the builder at http://127.0.0.1:8377/. The `app/` folder is a plain static page, so any web host can serve it as it is; [[Putting it on a web host]] says how to make a copy that also works without a connection.

## Building

Drag a part out of the list, or click it to stand it on the floor. Hold it over another part: a green outline shows where it will go, and if it cannot go there the builder says why. Let go and it snaps in.

| While holding a part | |
|---|---|
| `R` or the mouse wheel | spin it to the next way it fits |
| `F` | tip it over |
| `Esc` | put it back |

- A part held near several joiners takes the place that joins the most of them, so a bar laid across two posts closes the frame.
- Green rings mark the free plugs a held part can join. Plain blocks only have sockets, so two of them need something between; the builder says so and points at the parts that do it.
- Drag a placed part to move it. `Shift` brings everything joined to it; `Alt` carries off a copy. Dragging a part back onto the list removes it.
- Click a part to see what it is, how big it is and what it weighs, and to copy, turn, tip, lift or remove it. "Turn in place" (`T`) turns one joined part in its joint. Hinges and wrap covers show buttons to swing or fold them.
- Shadows on the floor show how high a part is. If taking a part out leaves others in the air, the builder says so and sets them down in one press.
- Undo and redo cover everything. The build is kept in the browser as you go.

## Without a mouse

`[` and `]` step through the placed parts. `Enter` on a part in the list joins one onto the selected part, and `N` moves it to the next place it fits.

## Finding parts

The search box knows sizes ("40mm", "20x60"), part numbers ("20KG") and everyday words ("lid", "connector", "bracket").

## Printing

"Download for printing" shows how many of each part to print, about how much filament that is, and which parts want finer layers. It gives a zip with one STL for each kind of part, a parts list with the author's print advice, and the build itself so it can be opened again.

The builder is for working out what to print, not for printing the finished build as one object.

## Keeping and sharing

The Build menu saves a build to a file and opens it again, copies a link that carries the whole build, saves a picture of the view, and opens four small example builds. A saved build can also be dropped onto the page.

## Other screens

There are dark colours (they follow the system, or Build > Dark colours). On a phone the list moves under the view: pull a part up out of it, or rest a finger on it, to pick it up.
