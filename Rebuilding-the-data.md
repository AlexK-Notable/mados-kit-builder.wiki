# Rebuilding the data

`app/data/` is generated from the author's files. You only need to rebuild it if you change how parts are read, made or described.

## Setting up

    python3 -m venv .venv
    .venv/bin/pip install -r requirements.txt
    .venv/bin/python tools/fetch_upstream.py --step-only
    .venv/bin/python tools/fetch_upstream.py --recommended MADOS-20HA MADOS-20HB MADOS-20HC MADOS-20HD MADOS-20HK MADOS-20HM MADOS-20AV

The author's files go into `upstream/` and are not committed.

## Building

    .venv/bin/python tools/build_app_data.py            # everything: about a quarter of an hour
    .venv/bin/python tools/build_app_data.py MADOS-20BA # only the named parts
    .venv/bin/python tools/build_tiles.py               # sections: about 20 minutes

`build_app_data.py` writes each part's record, meshes and the test vectors. A partial build leaves the sections and families as they are.

`build_tiles.py` cuts the repeating parts into 20 mm sections, keeps each distinct section once, and checks every part: put back together from its sections it must lie within 0.03 mm of the mesh it was cut from. It stops with an error if any does not.

## Pictures

- Part pictures: `tools/make_thumbnails.js`, then `tools/save_thumbnails.py`.
- README pictures: `tools/screenshots.js` (the commands are at the top of the file).

## Things worth knowing

- Sections are cut 1 mm past each 20 mm boundary. The author's blocks have faces exactly on the boundaries, and a cut there changes shape when stored.
- Because of that offset, a section's shape depends on what follows it, so a middle section before another middle is kept separately from a middle section before the end.
- manifold3d's `to_mesh()` is 32-bit; the tools use `to_mesh64()`.
