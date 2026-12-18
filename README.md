Knightjumps
===========

Visualisation of the Knight movements on the chess board.

This started as a "let's play with HTML5 Canvas" idea, but I like what it turned into.
It is probably worth pushing to GitHub, then maybe I will clean up the code and maybe I will add some more features to it.

The usually latest version can be found at:

https://tamas-szabo.com/demos/knightjumps/

and it currently looks like this:

![Knightjumps Screenshot](https://raw.github.com/sztamas/knightjumps/master/img/screenshot.png)

Running it
----------

The code is CoffeeScript, in `coffee/`; it's compiled into `js/`, which isn't committed.
With [nvm](https://github.com/nvm-sh/nvm), for the Node version in `.nvmrc`:

    nvm use
    npm install
    npm run build     # coffee/ into js/; npm run watch recompiles on every change
    python3 -m http.server 8000

Then open http://localhost:8000/. Browsers don't load the fonts from a `file://` page.

Pushes to `next_release` deploy to UAT and pushes to `master` to production, through
GitHub Actions (`.github/workflows/deploy.yml`).
