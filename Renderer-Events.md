## Creating an event handler

When [creating a client](https://github.com/AI-NC/renderer-react-demo/wiki/Adding-the-renderer-to-your-project#creating-a-client) you need to pass in an `eventHandler`, the renderer will try and send this object events.

```typescript
let client = await connect(frame, ORIGIN, eventhandler);
```

The `eventHandler` can be any javascript object, the client will then call various methods on the object in response to various events occurring in the renderer's I-frame.

A very simple event handler that just listens to and logs some events from the renderer might be:

```typescript
class EventHandler {
    onRendererLoaded() {
        console.log("Renderer successfully loaded");
    }
    onModelLoaded() {
        console.log("model loaded");
    }
    log(level: "info"|"warn"|"error", message: String) {
        console[level](message);
    }
}
```

## Events

Currently there are 4 events that occur in the renderer

### `onRendererLoaded()`

Indicates the renderer is loaded and ready to receive commands

### `onModelLoaded()`

Indicates the model sent by a **[load event](https://github.com/AI-NC/web-renderer/wiki/Renderer-Commands#loadgolf-uint8array-void)** has finished loading, and it is now possible to send model specific commands

### `onSelectionChanged( event: { target?: String, selected: String[] })`

This event is emitted every time a user selects a face or edge, or clicks off the model to clear their selection.

`target` - is an optional field indicating which face was clicked (or none if the user clicked off the model).

`selected` - is an array of all the currently selected faces and edges, or is empty if none are selected.

### `log(level: String, message: String)`

There are various logging levels depending on the message:

`info` - The renderer has information to log, primarily helpful in development.

`warn` - The renderer has run into a recoverable problem and will continue.

`error` - The renderer has run into an un-recoverable problem.

As these error names match the methods of console it is possible to log all logging events at their apropriate level using:

```typescript
log(level: String, message: String) {
    console[level](message);
 }
```