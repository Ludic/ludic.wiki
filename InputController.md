The InputController is the main interface for receiving input events. Ludic attaches mouse and keyboard event listeners on the Canvas element to handle inputs. The InputController is created in the BaseApp constructor and set on the `Ludic` singleton object as `Ludic.input`.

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
