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

TODO: explain `new AincClient.GolfRendererClient(...);`

