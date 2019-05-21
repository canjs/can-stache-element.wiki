- [Constructor](#constructor)
- [Connected Callback](#connected-callback)
  - [`initialize` hook](#initialize-hook)
  - [`render` hook](#render-hook)
  - [`connect` hook](#connect-hook)
- [Disonnected Callback](#disconnected-callback)
  - [`disconnect` hook](#disconnect-hook)
<!-- - [StacheDefineElement `static define`](#stachedefineelement-static-define) -->
<!-- - [StacheDefineElement `static view`](#stachedefineelement-static-view) -->

## Full Example

```js
// slider.js
import { StacheDefineElement } from "can";

class Slider extends StacheDefineElement {
  static define = {
  };

  static view = `
  `;

  constructor() {
    super();
  }

  connectedCallback() {
    super.connectedCallback();
  }

  disconnectedCallback() {
    super.disconnectedCallback();
  }

  construct() {
    super.construct(); // call can-define-class mixin's construct
  }

  initialize() {
    super.initialize(); // call can-define-class mixin's initialize
  }

  render() {
    super.render(); // call can-stache mixin's render
  }

  connnect() {
    const teardown = () => { };
    return teardown;
  }

  disconnect() {
  }
}
customElements.define("can-slide", Slider);

export default Slider;

// slider-test.js
import Slider from "./slider";
import QUnit from "steal-qunit";

QUnit.module("slider");

QUnit.test("basics", () => {
  const slider = new Slider({ prop: "val" });

  slider.initialize(); // viewmodel is ready

  slider.render(); // view is ready
});
```

## Constructor

```js
new ExtendedStacheDefineElement({ [key:String]: Any });
```

Issues:
- ¿ what does `new MyElement(props)` do ?
  - answer: Punt for now, decide if it should `initialize` or `initializeAndRender` later

## Connected Callback

- calls `initialize`, `render`, `connect`
- props passed to `connectedCallback` get passed to `initialize`
- If user overwrites `connectedCallback`, they're on their own to call super, handle disconnect, etc

Issues:
- 

### `initialize` hook

```js
initialize({ [key:String]: Any }) { ... }
```

- no events are dispatched during `initialize`

Issues:
- ?

### `render` hook

```js
render({ [key:String]: Any }) { ... }
```

Issues:
- if `initialize` hasn't been called, calls it with props passed to `render`
- if called twice, doesn't do anything the second time
- should this take a NodeList?

### `connect` hook

```js
connect({ [key:String]: Any }) { ... }
```

Issues:
- if `render` hasn't been called, calls it with props passed to `connect`
- can you return a teardown function?
  - answer: yes


## Disconnected Callback

- `stopListening` will be called _as well as_ any teardown function returned by `connected`
- calls `disconnect` hook

Issues:
- 

### `disconnect` hook

Issues:
- ?

## StacheDefineElement `static define`

Issues:
- ?

## StacheDefineElement `static view`

Issues:
- ?


## Other issues

- do we want to formalize (a `finalizeClass` method or something) how to call `_initDefines`?
- support for passing `can-bind` stuff into `initialize`?
  - if we do, you can cause a memory leak by passing props to the constructor (if this calls initialize automatically)
- how does stache know what method to call?
  - add a `can.lifecycle` (or something) symbol that points to `this`, which has an `initialize` method