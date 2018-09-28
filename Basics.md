# HTML
**html**
```html
<div id="root" style="font-family: monospace; white-space: pre"></div>
```
# Import
```ts
import { LedMatrix } from 'led-matrix-ts'; // webpack
var LedMatrix = require('led-matrix-ts'); // commonjs (Node)
import { LedMatrix } from 'led-matrix-ts/esm/LedMatrix'; // ES2015 environments
```
```html
<script src="./path/to/dist/umd/led-matrix.js"></script> <!-- Web Browsers via script tags -->
```

# JS
```ts
const ledMatrix = new LedMatrix();
ledMatrix.init();
```




