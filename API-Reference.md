> [Wiki](Home) ▸ **API Reference**

Everything in Ludic is scoped under the `Ludic` namespace.

Ludic uses [semantic versioning](http://semver.org). Latest in in (dev) branch

Quick Ref:

####Core
* [BaseApp](#BaseApp) - The Start of all Games
* [ScreenManager](#ScreenManager) - Manages Screens
* [Screen](#Screen) - Init and control everything on the screen
* [Util](#Util) - Utilities for everything else


#### Extensions
* [Box2d](#Box2d) - The standard of 2d physics, now powered by [Emscripten](https://github.com/kripken/box2d.js/)

## [Ludic (core)](Core)

#### [BaseApp](BaseApp)
Entry points for all games, everything is an App.
* [BaseApp.animate](BaseApp#animate) - request animation frames and calc delta time.
* [BaseApp.run](BaseApp#run) - runs the animation.

## [Ludic (extensions)](Extensions)

#### [Box2d](Box2d)
Better Docs found here [box2d](https://github.com/kripken/box2d.js/)
