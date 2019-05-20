- [Constructor](#constructor)
  - [`construct` hook](#construct-hook)
- [Connected Callback](#connected-callback)
  - [`initialize` hook](#initialize-hook)
  - [`render` hook](#render-hook)
  - [`connect` hook](#connect-hook)
- [Disonnected Callback](#disconnected-callback)
  - [`disconnect` hook](#disconnect-hook)
- [StacheDefineElement `static define`](#stachedefineelement-static-define)
- [StacheDefineElement `static view`](#stachedefineelement-static-view)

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
  const slider = new Slider();
});
```

## Constructor

```js
new ExtendedStacheDefineElement({ [key:String]: Any });
```

Issues:
- ?

### `construct` hook

Issues:
- ?

```js
StacheDefineElement.prototype.construct = function({ [key:String]: Any }) { ... }
```

Issues:
- ?

## Connected Callback

Issues:
- ?

### `initialize` hook

Issues:
- ?

### `connect` hook

Issues:
- ?

### `render` hook

Issues:
- ?

## Disconnected Callback

Issues:
- ?

### `disconnect` hook

Issues:
- ?

## StacheDefineElement `static define`

Issues:
- ?

## StacheDefineElement `static view`

Issues:
- ?