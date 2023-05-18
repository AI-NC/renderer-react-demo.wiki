# Commands
Commands are used to allow for control of the renderer from the surrounding application. They are called on the `<golf-renderer>` DOM element so you will need a reference to it.

All the commands are under the HTMLElement.commands, for example to load a model:

```typescript
rendererRef.commands.load(model)
```

_Although this snippet does not include it it is recommended to wait for the renderer to emit a **[Renderer Loaded](https://github.com/AI-NC/renderer-react-demo/wiki/Renderer-Events#onmodelloaded)** event before sending any commands_

## The currently supported commands are:

### `commands.load(golf: ArrayBuffer): void`

Load a .golf file from raw bytes. This command will unload the previously loaded model.

The file must be passed in as a ArrayBuffer containing the raw bytes of the model. Depending on the package being used for API requests this may require an option to be set to prevent JS turning the body into a string. For example, for Axios, the config option responseType must be set to 'arraybuffer'.

.golf files can be created by sending step files to the [AI-NC API](https://github.com/AI-NC/renderer-react-demo/wiki/Getting-'.golf'-files).

### `commands.focus(ids: [String]): void`

Focus the provided faces and edges.

Focus is a stronger highlight than identify. It applies greater opacity to other faces, and overwrites all other focus and identify commands.

Sending a focus event with an empty vector will clear all focus and identify events.

The ID of faces and edges are emitted by 'on_select' events when a user interacts with the model.

### `commands.identify(ids: [String]): void`

Highlight the provided faces and edges.

Identify is a weaker highlight than focus. It applies a lower opacity to other faces, and only overwrites other identify commands.

Sending an Identify event with an empty vector will clear all identify events.

The ID of faces and edges are emitted by 'on_select' events when a user interacts with the model.

### `commands.setConfig(config: [Object]): void`

Change the current colour and function config of the renderer. See [the config page](https://github.com/AI-NC/renderer-react-demo/wiki/Renderer-Configuration) for the allowed fields of the config option and their effects.

_It is recommended to use the `renderer-config` HTML attribute rather than this command_

