Check out `src/demos/playground` for more details

## Parameters
*All parameters are optional*

Parameters | Type | Default | Description 
--- | --- | --- | ---
**`fps`** | `number` | `30` | The number of frames per second
**`increment`** | `number` | `1` | The incrementation between frames
**`input`** | `string` | `"Hello World"` | The input to display on the board
**`padding`** | [`Padding`](Padding) | `[0, 4]` | The board's padding
**`panelType`** | [`PanelType`](PanelType) | `PanelType.SideScrollingPanel` | The panel's scrolling logic
**`panelWidth`** | `number` | `80` | The width of the viewport (panel)
**`pathCharacters`** | `boolean` | `"alphabet.json"` | The path to the json file containing details about the characters
**`renderer`** | [`Renderer`](Renderer) | `8` | The panel renderer
**`reverse`** | `boolean` | `false` | Whether the scrolling sequence is reversed
**`size`** | `number` | `1` | The resolution of the based on the initial characters
**`spacing`** | `number` | `2` | The space between characters on the board

### Example
```ts
const ledMatrix = new LedMatrix({
  fps: 60,
  increment: 1,
  input: "Test",
  padding: [0, 5],
  panelType: PanelType.SideScrollingPanel,
  panelWidth: 60,
  pathCharacters: "alphabet.json",
  renderer: new CanvaRenderers.Rect({
    canva: document.getElementById("led-matrix") as HTMLCanvasElement
  }),
  reverse: false,
  size: 1
  spacing: 1
});
```

## Properties
Property | Get | Set
--- | --- | ---
fps | <ul><li>- [x] </li></ul> | <ul><li>- [x] </li></ul>
height | <ul><li>- [x] </li></ul> |
increment | <ul><li>- [x] </li></ul> | <ul><li>- [x] </li></ul>
index | <ul><li>- [x] </li></ul> | 
input | | <ul><li>- [x] </li></ul>
padding | <ul><li>- [x] </li></ul> | <ul><li>- [x] </li></ul>
panelType | <ul><li>- [x] </li></ul> | <ul><li>- [x] </li></ul>
panelWidth | <ul><li>- [x] </li></ul> | <ul><li>- [x] </li></ul>
renderer | <ul><li>- [x] </li></ul> | <ul><li>- [x] </li></ul>
reverse | <ul><li>- [x] </li></ul> | <ul><li>- [x] </li></ul>
spacing | <ul><li>- [x] </li></ul> | <ul><li>- [x] </li></ul>
size | <ul><li>- [x] </li></ul> | <ul><li>- [x] </li></ul>
width | <ul><li>- [x] </li></ul> | 

## Methods
Method | Description
--- | --- 
**`init(callback?: () => any)`** | Initializes the ledMatrix. The `callback` method is called when the initiation is done.
**`pause()`** | Pauses the panel at the current frame
**`play()`** | Places the panel at the first frame and starts ticking at the the fps speed
**`resume()`** | Resumes the panel at the current frame
**`seek(frame: number)`** | Seek the panel to the specified frame
**`stop()`** | Places the panel at the first frame and stops it
**`tick()`** | Ticks the panel one frame

## Events
Event | Description
--- | --- 
**`PanelUpdate: (display: PanelDisplay) => void`** | Triggered whenever the panel updates
**`ReachingBoundary: () => void`** | Triggered everytime the board loops
**`Ready: () => void`** | Triggered when the panel is ready
