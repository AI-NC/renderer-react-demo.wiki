## Creating an event handler

To get events from the renderer you will need to create event listners on the `<golf-renderer>` DOM element. For example to add a listener for logging events:

```typescript
renderer.addEventListener("log", (event) => { this.log(event.detail.level, event.detail.message) }, signal)
```

There are 3 important elements to note:
1. The name of the event "log", you can add many event listeners to trigger on various events.
2. The any data carried with the event, that will be contained in `event.detail` in this case there are two fields, event and message.
3. signal, a signal from an Abort controller, that can be used to terminate all listeners when you are un-mounting the component.

An to get the signal create an `AbortController` in a file where you have imported the renderer, you can then use the abort controller to terminate all listners.

```typescript
// Create the abort controller
let unsubscriber = new AbortController();
let signal =  { signal: unsubscriber.signal };

// Use it to add a listner
renderer.addEventListener("log", (event) => { this.log(event.detail.level, event.detail.message) }, signal)

// Then terminate the listener using the abort controller.
unsubscriber.abort();
```

For a more practical example see the demo project.

### Maintaining `this`

To make sure the context of `this` allows you to update external elements with your listeners you should either create your event listeners with closures:

```typescript
renderer.addEventListener("selectionChanged", (event: any) => { this.onSelectionChanged(event.detail) }, signal)
```

or just create the functions as closures in the first place, for example in react this might look like:

```typescript
class MyComponent extends React.Component {
    // ....

    // note the () => ... binding. We want `this` to resolve to this component instance.
    onSelectionChanged = (event: CustomEvent<{ target: string; selected: string[]; }>) => {
        const { target, selected } = event.detail;
        this.setState({ currentSelection: selected });
    };

    // ....

    componentDidMount(): void {
        // .....
        renderer.addEventListener("selectionChanged", this.onSelectionChanged as any, signal);
    }
}
```

## Events

Currently there are 5 events that occur in the renderer

### `connected`

Indicates the renderer is loaded and ready to receive commands

**`event.detail`** - `undefined`

### `modelLoaded`

Indicates the model sent by a **[load event](https://github.com/AI-NC/renderer-react-demo/wiki/Renderer-Commands#commandsloadgolf-arraybuffer-void)** has finished loading, and it is now possible to send model specific commands

**`event.detail`** - `undefined`

### `selectionChanged`

This event is emitted every time a user selects a face or edge, or clicks off the model to clear their selection.

**`event.detail`** - `{ target?: String, selected: String[] }`

`target` - is an optional field indicating which face was clicked (or none if the user clicked off the model).

`selected` - is an array of all the currently selected faces and edges, or is empty if none are selected.

### `log`

**`event.detail`** - `{ level: String, message: String }`

There are various logging levels depending on the message:

`info` - The renderer has information to log, primarily helpful in development.

`warn` - The renderer has run into a recoverable problem and will continue.

`error` - The renderer has run into an un-recoverable problem.

As these error names match the methods of console it is possible to log all logging events at their appropriate level using:

```typescript
log(level: String, message: String) {
    console[level](message);
 }
```