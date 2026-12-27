# The Incredible Machine in DOSBox

A static web page that runs the DOS game The Incredible Machine in the browser, with mouse, touch and keyboard controls.

**No game files are included.** You open your own zip of the game on the page. The zip and your saved machines stay in your browser.

## Run it

Serve the folder from any static host, such as GitHub Pages, or locally:

    python3 -m http.server 8000

Then open http://localhost:8000. Opening `index.html` straight from disk may not work, because the emulator is loaded over HTTP.

## Credits and license

The emulator files (`emulators.js`, `wdosbox.*`, `wlibzip.*`) are unmodified from the npm package [`emulators`](https://www.npmjs.com/package/emulators) 8.3.9, part of [js-dos](https://github.com/caiiiycuk/js-dos), which is built on DOSBox. They are GPL-2.0: see `LICENSE.txt`.
