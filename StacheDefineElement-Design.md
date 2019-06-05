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
    first: String,
    last: String,
    nameChangeCount: {
      resolve({ listenTo, resolve }) {
        let count = resolve(0);
        listenTo("fullName", () => resolve(++count));
      }
    }
  };

  get fullName() {
    return `${this.first} ${this.last}`;
  }

  static view = `
    <p>First Name: <input value:bind="first"></p>
    <p>First Name: <input value:bind="first"></p>
    <p>Full Name: {{fullName}}</p>
    <p>Name has changed {{nameChangeCount}} times!</p>
  `;
}
customElements.define("can-slide", Slider);

export default Slider;

// slider-test.js
import Slider from "./slider";
import QUnit from "steal-qunit";

QUnit.module("slider");

QUnit.test("basics", () => {
  const slider = new Slider();

  slider.addEventListener("nameChangeCount", ({ count }) => {
    assert.equal(count, 1); // not dispatched by `initialize`
  });

  slider.initialize({ first: "Kevin", last: "McCallister" });
  assert.equal(slider.fullName, "Kevin McCallister");

  slider.last = "Phillips"
  assert.equal(slider.fullName, "Kevin McCallister");

  slider.render();
  let paragraphs = slider.querySelectorAll("p");
  assert.equal(p[2].textContent, "Kevin Phillips");
  assert.equal(p[3].textContent, "Name has changed 1 times!");
});
```

## Constructor

```js
new ExtendedStacheDefineElement();
```

Issues:
- ¿ what does `new MyElement(props)` do ?
  - answer: [throws for now](https://github.com/canjs/can-stache-define-element/issues/new), decide if it should `initialize` or `initializeAndRender` later
- [Remove `construct` hook](https://github.com/canjs/can-stache-define-element/issues/8)

## Connected Callback

- calls `initialize`, `render`, `connect`
- [props passed to `connectedCallback` get passed to `initialize`](https://github.com/canjs/can-stache-define-element/issues/9)
- If user overwrites `connectedCallback`, they're on their own to call super, handle disconnect, etc


### `initialize` hook

```js
initialize({ [key:String]: Any }) { ... }
```

- no events are dispatched during `initialize`
- this uses the `define` property to set up getters/setters
- this is an internal hook. If implemented, you must call `super.initialize()`.


### `render` hook

```js
render({ [key:String]: Any }, nodeList?: NodeList ) { ... }
```

- [if `initialize` hasn't been called, calls it with props passed to `render`](https://github.com/canjs/can-stache-define-element/issues/9)
- [if called twice, doesn't do anything the second time](https://github.com/canjs/can-stache-define-element/issues/new)
- optional `nodeList` can be passed and will be passed to `stache()` renderer
- this is an internal hook. If implemented, you must call `super.render()`.

Issue
- [if `render` is passed a parent nodelist, what needs to happen when it is torn down?](https://github.com/canjs/can-stache-define-element/issues/11)

### `connect` hook

```js
connect({ [key:String]: Any }) { ... }
```

- [if `render` hasn't been called, calls it with props passed to `connect`](https://github.com/canjs/can-stache-define-element/issues/9)
- can you return a teardown function?
  - answer: yes
- this is a user hook. If implemented, you DO NOT need to call `super.connect()`.


## Disconnected Callback

- [`stopListening` will be called _as well as_ any teardown function returned by `connected`](https://github.com/canjs/can-stache-define-element/issues/12)
- calls `disconnect` hook


### `disconnect` hook

- this is a user hook. If implemented, you DO NOT need to call `super.disconnect()`.

## StacheDefineElement `static define`


## StacheDefineElement `static view`



## Other issues

- do we want to formalize (a `finalizeClass` method or something) how to call `_initDefines`?
- support for passing `can-bind` stuff into `initialize`?
  - if we do, you can cause a memory leak by passing props to the constructor (if this calls initialize automatically)
- how does stache know what method to call?
  - add a `can.lifecycle` (or something) symbol that points to `this`, which has an `initialize` method