Up: [Family Tree Implementation](https://github.com/jcobban/Genealogy/wiki/Family-Tree-Implementation)

[Source Code](https://github.com/jcobban/Genealogy/blob/master/FamilyTree/Person.php)

This script displays the main page for a Person.  This page is intended to look as much as possible like a page from a traditional family history with a textual account of the Person's life and footnotes.  Each other Person referenced from the text is defined as a hyper-link to the page for that Person.

When invoked by `method='get'` it supports the following parameters.

| parameter      | description  |
| -------------- | ------------ |
| 'idir'         | unique numeric identifier of the Person.   |
| 'userref'      | unique user assigned reference to the Person    |
| 'lang'         | the language selection         |

To see an example of this page in action go to the [demonstration site](https://www.jamescobban.net/FamilyTree/Person.php?idir=60239&lang=en).


Next: [relationshipCalculator.js](https://github.com/jcobban/Genealogy/wiki/FamilyTree-relationshipCalculator.js)

