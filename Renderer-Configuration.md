# UI Configuration [WIP]

Various elements of the renderer can be configured to fit better with your website and application. A config JSON can be sent to the renderer using the `setConfig` command, or stringified and set as an HTML attribute on the `<golf-renderer>` element.

```typescript
// An example config
const rendererConfig = {
    base_color: [0, 0, 255],
    watermark: false,
    cam_sens: 0.5,
}
```

It is recommended to use the HTML attribute rather than the setConfig event.

```typescript
render(): ReactNode {
    return (
        <golf-renderer renderer-config={JSON.stringify(rendererConfig)}></golf-renderer>
    );
  }
```

**NOTE:** The attribute must be stringified, but the setConfig command takes the un-stringified object.

# The fields of the config JSON are:

## Colours:

### `base_color: [number, number, number]` - default `[255, 255, 255]`

What is the primary colour of the background

### `gradient_color: [number, number, number]` - default `[255, 255, 255]`

What is the secondary colour of the background

### `model_color: [number, number, number]` - default `[255, 255, 255]`

What is the primary colour of the model

### `hover_color: [number, number, number]` - default `[255, 255, 255]`

What colour does a face change to when the user hovers it with their mouse

## Controls:

### `zoom_sens: number` - default `1`

The amount each scroll wheel movement zooms the user in or out

### `cam_sens: number` - default `1`

The speed at which dragging with right click spins the model

## UI Elements:

### `watermark: bool` - default `true`

Should an AI-NC watermark be shown in the bottom right.

### `inspection_on: bool` - default `false`

Should the button to toggle inspection mode be available.

## Rendering:

### `enable_variable_resolution: bool` - default `true`

If set to true when loading a new model the renderer will first load a low resolution model, while computing a higher resolution one in the background, which it will load in when ready. If set to false the renderer will just load a medium resolution model.