# Class: Document
* * *
A simple abstraction for a latex document. It saves a lot of work...

### constructor(content, options) 
* * *
Creates the document. Provides documentClass, package, author, title, document-begin and document-end for you.

**Parameters**
* **content**: `string`, The Content of your document
* **options**: `object`, optional option object
  * **options.author**: `string`, the author of the document
  * **options.title**: `string`, the title of the document
  * **options.class**: `string`, latex documentClass. For Example: 'article' or 'report'
  * **options.options**: `Array[string];`, latex documentOptions. For Example: ['twocolumn','11pt']
  * **options.packages**: `Array[object]`, an object array with each object representing an package
     * **options.packages[].name**: `string`, name of the package
     * **options.packages[].options**: `Array[string]`, options of the package

### Document.toString() 
* * *
Converts the full document to one string. This is what you should call before you output your document.

**Returns**: `string`

* * *

## Example Usage: 
Creating it only with content will give you good default values to start with:
```javascript
const dataToLatex = require('data-to-latex');
// creates the document with the whole content
let doc = new dataToLatex.Document('Your Content\n');
// output the document as string
console.log(doc.toString());
```
Output will be the default documentClass with a bunch of useful packages imported. The encoding is set to utf-8 as well:
```
\documentclass[10pt,a4paper]{article}
\usepackage[utf8]{inputenc}
\usepackage{amsmath}
\usepackage{amsfonts}
\usepackage{amssymb}
\begin{document}
Your Content
\end{document}
```
You can modify nearly everything of this to suit your needs:
```javascript
const dataToLatex = require('data-to-latex');
// creates the document with the whole content
let doc = new dataToLatex.Document('Your Content\n', {
  'class': ['report'], // set documentClass to report
  options: ['11pt'], // set bigger font
  packages: [ // this will overwrite the default packages
    { // use inputenc package with utf8 options
      name: ['inputenc'],
      options: ['utf8']
    },
    { // use graphics packages with no options
      name: ['graphicx']
    }
  ]
});
// output the document as string
console.log(doc.toString());
```
Output:
```
\documentclass[11pt]{article}
\usepackage[utf8]{inputenc}
\usepackage{graphicx}
\begin{document}
Your Content
\end{document}
```

