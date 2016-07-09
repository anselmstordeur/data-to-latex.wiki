### tableWrap(input, caption, options, options.center) 
* * *

Wraps a table around the given input string. Should be used for wrapping latex-tabulars.

**Parameters**
* **input**: `string`, the input string or content that should be wrapped in the latex table
* **caption**: `string`, the table caption
* **options**: `object`, optional options for formatting the table
  * **options.center**: `boolean`, should the table center its content?

**Returns**: `string`, input wrapped with a table
* * *

### Example Usage:
```javascript
const dataToLatex = require('data-to-latex');

// wraps it with the table keywords and the caption, option is set to center. Option object is optional
let wrappedMatrix = dataToLatex.tableWrap('some content\n', 'Weatherstations', {
  center: true
});

// output
console.log(wrappedMatrix);
```
Output:
```
\begin{table}[]
\centering
\caption{Weatherstations}
some content
\end{table}
```