> [Wiki](Home) ▸ **API Reference**


## [Ludic (core)](Core)

#### [BaseApp](BaseApp)
Entry points for all games, everything is an App.
* [BaseApp.animate](BaseApp#animate) - request animation frames and calc delta time.
* [BaseApp.run](BaseApp#run) - runs the animation.
* [BaseApp.step](BaseApp#step) - steps the ScreenManager
* [BaseApp.pause](BaseApp#pause) - stops animation cycle

#### [Camera](Camera)
Controls viewport of the Canvas
* [Camera.constructor](Camera#constructor) - inits
* [Canvas.update](Camera#update) - updates camera position 

#### [Canvas](Canvas)
Configuration and Helpers for the Canvas
* [Canvas.constructor](Canvas#constructor) - Sets canvas full screen, loads config, focuses canvas
* [Canvas.setupFullscreen](Canvas#setUpFullscreen) - Requests full screen for canvas element

#### [ScreenManager](ScreenManager)
Manages and steps Screens
* [ScreenManager.step](ScreenManager#step) - steps current Screen, checks if Screen isFinished
* [ScreenManager.addScreen](ScreenManager#addScreen) - pushes, or replaces a Screen on the stack

#### [Screen](Screen)
Controls everything on the screen
* [Screen.step](Screen#step) - Keeps state of the screen, checks if finished
* [Screen.finish](Screen#finish) - Sets finished flag

#### [InputController](InputController)
Receive input events
* [Creating InputEventListeners](InputController#creating-inputeventlisteners)
* [The InputEventListener Class](InputController#the-inputeventlistener-class)



## [Ludic (extensions)](Extensions)
#### [Box2d](Box2d)
Originally written in C++ by Erin Catto, now compiled to JavaScript using [Emscripten](https://github.com/kripken/emscripten)

Better Docs found here [box2d](https://github.com/kripken/box2d.js/)
Box2D Manual [http://box2d.org/manual.pdf](http://box2d.org/manual.pdf)

#### [EiN](EiN)
Minimalistic Entity Component System
[GitHub Repo](https://github.com/SoftwareSyndicate/EiN)