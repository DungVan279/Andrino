# Andrino launcher notes

Andrino preserves a JavaScript userscript from an earlier version of Agar.io. The launcher source identifies itself as `AposLauncher` version 2.1 and credits `apostolique` in the userscript header.

## Repository contents

- [`README.md`](README.md) contains the launcher source.
- [`Hack`](Hack), [`Test2`](Test2), and [`test`](test) are other files kept in this repository.

## Compatibility

The source targets the old `http://agar.io/` page and expects page-provided jQuery, a canvas element, and WebSocket services. Compatibility with the current game has not been verified. The GitHub file view can be used to inspect the source without running it.
