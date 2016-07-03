# Global





* * *

### formattedTabular(matrix, width, options, options.caption, options.hLines, options.vLines) 

Takes an array as matrix and converts it to an latex Tabular.

**Parameters**

**matrix**: `object`, Data Array -> gets sliced in rows of the tabular depending on the width parameter

**width**: `int`, width or breadth of the matrix. Array gets cut depending on this parameter

**options**: `object`, optional options for formatting the tabular

**options.caption**: `string`, a nice caption for the tabular

**options.hLines**: `Array.&lt;boolean&gt;`, an array which elements say if a horizontal line should be printed in top of a row. To get a fully closed tabular the array has to be filled with (rows + 1) true statements.

**options.vLines**: `Array.&lt;boolean&gt;`, an array which elements say if a vertical line should be printed left of a column. To get a fully closed tabular the array has to be filled with (columns + 1) true statements.

**Returns**: `string`, - Latex Tabular



* * *










