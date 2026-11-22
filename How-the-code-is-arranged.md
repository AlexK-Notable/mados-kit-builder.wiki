# How the code is arranged

## Two halves

**Python knows geometry.** It reads the author's files, finds every plug and socket on every part by probing the mesh with the author's own joint tools, makes parts at other sizes, and writes everything the browser needs into `app/data/`.

**The browser knows only data.** `app/` is a static page with no build step. It reads `app/data/catalog.json`, which says where each part's joints are and which 5 mm cubes it fills, and decides snapping from that alone.

So the joint rule is written twice: `src/mados_kit/joints.py` is the reference, checked against real meshes, and `app/kit.js` is what people run. `tests/app/vectors.json` holds answers computed by Python, and the JavaScript tests must reproduce them.

## The browser side

| File | What it does |
|---|---|
| `app/kit.js` | the joint rule: when two ports mate, and which ways a part can sit on another |
| `app/scene.js` | the build: placed parts, joints between them, collisions, the places offered to a held part, undo, saving and loading |
| `app/families.js` | parts at any size, put together from sections the first time they are asked for |
| `app/app.js` | the interface: the 3D view, the part list, dragging, messages, the print list |
| `app/mesh.js` | reads the compact mesh files |
| `app/solid.js` | fuses a part's sections into one solid for printing (Manifold, as WebAssembly) |
| `app/stl.js`, `app/zip.js` | write the download |
| `app/share.js` | packs a build into a link |

## The Python side

The package is `src/mados_kit/`. `serve.py` at the top of the repository is a thin launcher for `server.py`, so nothing needs installing to run the builder.

| File | What it does |
|---|---|
| `src/mados_kit/generators.py` | part generators: blocks, twist blocks, covers, wrap covers, hinges |
| `src/mados_kit/joints.py` | the joint rule and the detection of plugs, sockets, openings and hollows |
| `src/mados_kit/parts.py` | parts as bodies, ports and moving joints; the joiner data set by test prints |
| `src/mados_kit/catalogue.py` | a part's catalogue record, meshes and description |
| `src/mados_kit/meshfile.py` | the compact mesh format |
| `src/mados_kit/server.py` | the local launcher, and parts made to order |

## A part's journey

1. `tools/fetch_upstream.py` downloads the author's file.
2. `tools/build_app_data.py` turns it into a mesh, finds its ports, and writes its record.
3. `tools/build_tiles.py` cuts blocks, twist blocks and covers into shared 20 mm sections.
4. The page loads the catalogue; `kit.js` and `scene.js` decide where a held part may go.
5. On download, the print sections are read, fused and written as STL in a zip.

## The data

`catalog.json` has the parts, the shared sections (`tiles`) and the families (kinds of part that come at any size). A part's body lists its `ports`, its `voxels` (the 5 mm cubes it fills), and either one mesh file or a list of sections with where each goes.

Meshes are kept in a small format of the project's own (`.mkm`), described at the top of `src/mados_kit/meshfile.py`. Points are whole micrometres. The file walks the surface from triangle to neighbouring triangle, so most triangles cost one small number, and the whole is gzipped. Nothing is lost: what is read back is exactly what was written. The catalogue's 221 meshes are 6.7 MB; as STL they would be 196 MB. `app/mesh.js` is the browser's reader, and the two change together.

Every mesh and picture has ten digits of its content's SHA-256 in its name (`src/mados_kit/store.py`), so a name never comes to mean something else and a browser can keep the file for good. `catalog.json` is the one data file that keeps its name.

## What the build remembers

`app/scene.js` keeps what it has worked out about a part (where its joints and cubes are in the world) until the part is given another pose or other angles, and keeps each answer about the whole build (which joints are engaged, which parts make one piece) until anything moves. That is what keeps large builds quick. It has one rule for anyone changing the code: a pose or a list of angles is replaced (`item.pose = {...}`), never changed in place, or every answer about that part goes stale. A test compares the scene with one that remembers nothing after every kind of change.

## Keeping files and working without a connection

`app/sw.js` is a service worker; `app/offline.js` is the page's side of it. Meshes and pictures are kept the first time they are fetched. The page's own files are handled in one of two ways. In a copy made with `tools/publish.py` they are kept as one set, checked against a list of digests written into the worker, and a newer version takes over all at once when the visitor agrees. In `app/` served as it stands there is no list, so the page is asked for afresh every time and the kept copy is used only when there is no answer. See [[Putting it on a web host]].
