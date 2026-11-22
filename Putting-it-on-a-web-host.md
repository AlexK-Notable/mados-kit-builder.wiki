# Putting it on a web host

The builder is on the web at https://alexk-notable.github.io/mados-kit-builder/. That copy is made the way this page describes, and is published by hand (see GitHub Pages below), so it changes only when someone starts the workflow.

The builder is a static page: no server code, no accounts, nothing to configure. Any host that serves files will do.

## The quick way

Put the `app/` folder on the host as it is. Everything works except making wrap covers and hinges at other lengths, which needs the Python launcher on someone's own computer.

## The better way

    python3 tools/publish.py _site

makes a copy in `_site` for the host. It needs nothing but Python and takes a few seconds. Run it again after any change to `app/`. The copy differs from `app/` in three ways:

- **It is kept on the visitor's device as one whole version.** The page's own files (30 of them, 2.2 MB) are fetched once, checked against a list, and used from then on, so a second visit starts without fetching anything. When you publish a newer version the page says "A newer version of the builder is ready. Your build is kept." and changes over when the visitor presses "Use it now".
- **It can be used with no connection.** Build > Use without a connection offers to fetch every mesh and picture (about 7 MB). After that the whole builder works offline, print files included, and can be installed like an app.
- **It does not ask for the launcher.** The page knows it is on a host and leaves out the requests only the launcher answers.

The copy is 9 MB. A first visit fetches about 2 MB of it, under 1 MB through a host that compresses text. Meshes and pictures are fetched when a part is first looked at, and never again: their names carry a fingerprint of their content.

The copy works from the top of an address or from any folder of one.

## GitHub Pages

`.github/workflows/pages.yml` runs the quick tests, makes the copy and publishes it. It runs only when started by hand (Actions > Publish the site > Run workflow). GitHub gives every file a ten-minute life in its own cache, so a newly published version can take that long to reach a visitor.

## Other hosts

The copy includes a `_headers` file that Cloudflare Pages and Netlify read: it tells browsers that meshes and pictures never change. Hosts that do not read it lose nothing, because the service worker keeps those files itself.

## Checking a copy

`tools/browser_offline.js` opens a published copy in a real browser, cuts the connection, and checks that it still opens, draws and makes print files; then that a newer version takes over when asked. The commands are at the top of the file.
