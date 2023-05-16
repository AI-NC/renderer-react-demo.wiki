# UI Configuration [WIP]

Various elements of the renderer can be configured to fit better with your website and application. A config JSON can be stringified and sent to the renderer using the `NAME_HERE` command:

```typescript
//.. Example
```

# The currently supported fields of the config JSON are:

## Colours:

### `base_color: [number, number, number]` - default `[255, 255, 255]`

What is the primary colour of the background

### `gradient_color: [number, number, number]` - default `[255, 255, 255]`

What is the secondary colour of the background

### `model_color: [number, number, number]` - default `[255, 255, 255]`

What is the primary colour of the model

## Controls:

### `zoom_sens: number` - default `1`

The amount each scroll wheel movement zooms the user in or out

### `cam_sens: number` - default `1`

The speed at which dragging with right click spins the model

## UI Elements:

### `watermark_on: bool` - default `true`

Should an AI-NC watermark be shown in the bottom right.

### `inspection_on: bool` - default `false`

Should the button to toggle inspection mode be available.