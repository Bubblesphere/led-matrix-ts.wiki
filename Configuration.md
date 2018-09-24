

## Parameters
*All parameters are optional*

Parameters | Type | Default | Description 
--- | --- | --- | ---
**`fps`** | number | `30` | The number of frames per second
**`increment`** | number | `1` | The incrementation between frames
**`input`** | string | `"Hello World"` | The input to display on the board
**`padding`** | [Padding](Padding) | `[0, 4]` | The board's padding
**`panelType`** | [PanelType](PanelType) | `PanelType.SideScrollingPanel` | The panel's scrolling logic
**`pathCharacters`** | boolean | `"alphabet.json"` | The path to the json file containing details about the characters
**`renderer`** | [Renderer](Renderer) | `8` | The panel renderer
**`reverse`** | boolean | `false` | Whether the scrolling sequence is reversed
**`spacing`** | number | `2` | The space between characters on the board
**`panelWidth`** | number | `80` | The width of the viewport (panel)

## Properties
Property | Get | Set
--- | --- | ---
index | X | 
spacing | X | X
padding | X | X
width | X | 
height | X |
input | | X
panelType | X | X
renderer | X | X
fps | X | X
increment | X | X
reverse | X | X
panelWidth | X | X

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
