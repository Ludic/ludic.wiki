## InputController


##### constructor(canvas, camera)
Initializes the InputController with the canvas and camera objects
* Arguments:
 * `{Canvas} canvas`
 * `{Camera} camera`

* Usage:
    ``` js
    Ludic.input = new InputController(canvas, camera)
    ```


##### addEventListener(listener)
Adds an event listener to the controller
* Arguments:
 * `{InputEventListener} listener`

##### newEventListener(keyConfig[[, binder,] alsoAdd])

Creates a new event listener. Can also add the listener to the controller

* Arguments:
 * `{Object} keyConfig` - Options object for mapping keys to methods/actions
 * `{Object} [binder]` - [optional] object used for binding the call of listener methods
 * `{boolean} [alsoAdd]` - [optional] tells the controller to also add the returns listener to the controller

* Usage:
 * [See API Guide](Guide-InputController#creating-inputeventlisteners)
