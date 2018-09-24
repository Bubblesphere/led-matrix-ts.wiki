# AsciiRenderer
Parameters | Type | Optional? | Default | Description 
--- | ---| :---: | --- | ---
`element` | `HTMLElement` | |  | The element upon which its rendered
`characterBitOn` | `string` | <ul><li>- [x] </li></ul> | `"X"` | The character corresponding to the on state bits
`characterBitOff` | `string` | <ul><li>- [x] </li></ul> | `" "` | The character corresponding to the off state bits

# CanvaRenderer (Abstract)
Parameters | Type | Optional? | Default | Description  
--- | ---| :---: | --- | ---
`canva` | `HTMLCanvasElement` |  |  | The canva upon which its rendered
`colorBitOn` | `string` | <ul><li>- [x] </li></ul> | `"#00B16A"` | The color corresponding to the on state bits
`colorBitOff` | `string` | <ul><li>- [x] </li></ul> | `"#22313F"`  | The color corresponding to the off state bits
`colorStrokeOn` | `string` | <ul><li>- [x] </li></ul> | `"#67809F"` | The color of the stroke around each on state bit
`colorStrokeOff` | `string` | <ul><li>- [x] </li></ul> | `"#67809F"` | The color of the stroke around each on state bit

# Usage
## AsciiRenderer
```typescript
const asciiRenderer: AsciiRenderer = new AsciiRenderer({
  element: document.getElementById("ascii-renderer")
})
```
![AsciiRenderer](https://i.imgur.com/IuZtYEc.gif)

## CanvaRenderer.Rect
```typescript
const rectRenderer = new CanvaRenderers.Rect({
  canva: document.getElementById("rect-renderer") as HTMLCanvasElement
})
```
![CanvaRenderer.Rect](https://i.imgur.com/VPdCATD.gif)

## CanvaRenderer.Ellipse
```typescript
const ellipseRederer = new CanvaRenderers.Ellipse({
  canva: document.getElementById("ellipse-renderer") as HTMLCanvasElement
  colorBitOn: '#9B59B6',
  colorBitOff: '#67809F',
  colorStrokeOn: '#5C97BF',
  colorStrokeOff: '#5C97BF'
})
```
![CanvaRenderer.Ellipse](https://i.imgur.com/IPVDphn.gif)

# Make your own
To implement your own renderer, extend the Renderer abstract class situated at `src/lib/rendering/renderer`.
