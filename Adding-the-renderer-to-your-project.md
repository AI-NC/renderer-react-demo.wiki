The AI-NC renderer is provided via CDN so you can directly import it into your project. It is hosted on `https://cdn.ai-nc.com/renderer/client.js`

## Different methods of importing
There are lot of different ways of working with a CDN package depending on your app and environment

### As a direct import:
Most modern frameworks will support html imports without too much stress (you will need a @ts-ignore in typescript). For example in react:

```typescript
import "https://cdn.ai-nc.com/renderer/client.js";

// .....

render(): ReactNode {
  return (
    <golf-renderer style={{ width: "100%", height: "100%" }} ref={this.renderer}></golf-renderer>
  );
}
```

### Using a script element

You can simply import the module to your entire project using a script element in your HTML.

```html
<script src="https://cdn.ai-nc.com/renderer/client.js" type="module"></script>
```

### As a dynamic import
This is a little more cumbersome but may be necessary if your framework does not support the method above.

```typescript
await require("https://cdn.ai-nc.com/renderer/client.js");
```

## Creating a renderer element

Once you have imported the package you can use the `<golf-renderer>` tag to create the renderer. Internally this tag will create an Iframe, and set up some systems to allow you to communicate back and forward with the renderer. You can use styles and classes to make style this element to your liking, and you will want to create a `ref` or give it an ID so that you can get the renderer DOM element to call methods on.

```html
<golf-renderer style="{ width: "100%", height: "100%" }" id="renderer" ></golf-renderer>
```

You can then use your reference to the DOM element to control the renderer with [Commands](https://github.com/AI-NC/renderer-react-demo/wiki/Renderer-Commands) or create listeners that will update your app when various [Events](https://github.com/AI-NC/renderer-react-demo/wiki/Renderer-Events) occur.