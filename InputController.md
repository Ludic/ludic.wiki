The InputController is the main interface for receiving input events. Ludic attaches mouse and keyboard event listeners on the Canvas element to handle inputs. The InputController is created in the BaseApp constructor and set on the `Ludic` singleton object as `Ludic.input`.


### The InputListener class

The `InputListener` class is an interface for adding callbacks to receive events from the `InputController`

Its methods are used to abstract input handling to a smaller set of actions.

For Example: 
```js
listener.home = function(){
  console.log('on home');
}
```
You can map any key(s) to the `home` action. 
This also allows for the use of Gamepads via the [Gamepad API](https://developer.mozilla.org/en-US/docs/Web/API/Gamepad_API)

Full API reference at [InputListener](InputListener)

### Creating Input Listeners

To create a listener: 
```js
var listener = Ludic.input.newEventListener(keyConfig);
Ludic.input.addEventListener(listener);
```

The above can also be shortened to:
```js
var listener = Ludic.input.newEventListener(keyConfig, true);
```
Passing `true` as the last parameter auto adds the listener to the InputController
There is an additional parameter that can be used. A `binder` object will be used as the `thisArg` when calling the listener callback methods.
```js
var listener = Ludic.input.newEventListener(keyConfig, this, true);
```

The `keyConfig` is an object that maps KeyboardEvent keycodes to listener methods.
```js
var keyConfig = {
  '32': this.onSpaceDown // maps the spacebar to the function 'onSpaceDown'
}
```
