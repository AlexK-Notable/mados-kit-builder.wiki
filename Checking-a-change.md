# Checking a change

| Check | Command | Takes | Proves |
|---|---|---|---|
| The app against the Python reference | `node --test tests/app/*.test.mjs` | seconds | the page's joint rule, scene, sizes, mesh reader and links give the reference answers |
| The rule against real shapes | `python tools/check_kit.py` | a few minutes | every placement the rule allows seats without the solids overlapping, and wrong placements are refused |
| Generated parts against the author's | `python tools/check_against_stock.py` | minutes | a generated part matches his part of the same kind and size |
| The interface | `tools/browser_smoke.js` in a real browser | a minute | dragging, snapping, keys, touch, sizes and the download do what they should |
| The sections | `python tools/build_tiles.py` | about 20 minutes | every part rebuilt from sections matches the mesh it was cut from |
| A published copy | `tools/browser_offline.js` in a real browser | a minute | the copy is kept on the device, opens and makes print files with the connection cut, and changes to a newer version when asked |

The first one needs only Node and runs on every push and pull request. The others need the Python packages and the author's files; see [[Rebuilding the data]].

## Which to run

| You changed | Run |
|---|---|
| anything in `app/` | the first |
| the interface | the first and the interface check; retake the README pictures if it looks different |
| how parts join, a generator, or a part's joints | the first two, after rebuilding the parts involved |
| blocks, twist blocks or covers | also the sections |
| the service worker, `offline.js` or `tools/publish.py` | the first and the published copy |
| the mesh format | the first, after `tools/refresh_data.py` |

## Controls

Each check that could pass by accident has a control that must fail: a cover slid one cell along is refused by the rule and collides as meshes; a hinge pushed 10 degrees past its stop collides. If you add a kind of joint, add its check and its control to `tools/check_kit.py`.

## Evidence for joint rules

A rule about how parts join needs a source: a measurement from the author's files, his instructions, or a print. Say which in the pull request.
