# Fruit of the Spirit

A relaxed fruit-matching game based on Galatians 5:22-23. Installable as a Progressive Web App.

## Files

- `index.html` is the whole game.
- `manifest.webmanifest` tells phones the app name, colors, and icons.
- `sw.js` is the service worker that makes the game work offline.
- `icons/` holds the home screen icons.

## Updating

After you upload changed files, open `sw.js` and change `VERSION` (for example `fots-v1` to `fots-v2`) so installed copies refresh their offline cache.
