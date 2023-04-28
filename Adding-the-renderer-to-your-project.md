The AI-NC renderer is provided via CDN so you can directly import it into your project. It is hosted on `TODO: URL HERE`

## Different methods of importing
There are lot of different ways of working with a CDN package depending on your app and environment

### As a direct import:
Most modern frameworks will support html imports without too much stress (you will need a @ts-ignore in typescript)

```typescript
import { GolfRendererClient } from "TODO: URL HERE";

// .....

let client = new GolfRendererClient(...);
```

### As a dynamic import
This is a little more cumbersome but may be necessary if your framework does not support the method above.

```typescript
let AincClient = await require("TODO: URL HERE");

let client = new AincClient.GolfRendererClient(...);
```

## Creating a client

To initialise a new renderer, create a new `GolfRendererClient` object:

```typescript
let client = new GolfRendererClient(iframe, handler, debug);
```

### iframe: `HTMLIFrameElement`

The first argument is the dom element of the IFrame that is targeting `Other URL here`:

```html
<iframe style={{ width: "100%", height: "100%" }} frameBorder="0" src="http://localhost:8000/"></iframe>
```

**NOTE:** the source url of the iframe is different from the source of the client module.

### handler `EventHandler`

A JavaScript object that will recieve any events originating from the renderer. See [Renderer Events for more info on the requirements of this object](https://github.com/AI-NC/renderer-react-demo/wiki/Renderer-Events).

### debug `boolean`

Should the renderer print debug info. Highly recommended in development.


