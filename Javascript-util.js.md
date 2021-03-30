
Up: [Javascript Programming Guide](https://github.com/jcobban/Genealogy/wiki/Javascript-Programming-Guide)

Initialization of dynamic browser functionality that is performed for all pages is implemented in [/jscripts/util.js](https://github.com/jcobban/Genealogy/blob/master/jscripts/util.js).  This file also includes functions which are available to all scripts.

When this script is included it checks whether the ECMAScript (JavaScript) implementation in the current browser supports at a minimum the ES2015 standard.  In particular it demands support for `let`, `const`, `addEventListener`, and Unicode.  This means that all versions of Microsoft Internet Explorer prior to release 11 will fail and the user is notified to upgrade. 

## Table of Contents
* [function addOption(select, text, value)](https://github.com/jcobban/Genealogy/wiki/Javascript-addOption)
* [function commonInit(event)](https://github.com/jcobban/Genealogy/wiki/Javascript-commonInit)
* [function closeFrame(lastChoice)](https://github.com/jcobban/Genealogy/wiki/Javascript-closeFrame)
* [function getParmsFromXml(element)](https://github.com/jcobban/Genealogy/wiki/Javascript-getParmsFromXml)
* [function hideRightColumn()](https://github.com/jcobban/Genealogy/wiki/Javascript-hideRightColumn)
* [function openFrame(name, url, side)](https://github.com/jcobban/Genealogy/wiki/Javascript-openFrame)
* [function openSignon()](https://github.com/jcobban/Genealogy/wiki/Javascript-openSignon)
* [function popupAlert(msg, element)](https://github.com/jcobban/Genealogy/wiki/Javascript-popupAlert)
* [function showImage(ev)](https://github.com/jcobban/Genealogy/wiki/Javascript-showImage)
* [function traceAlert(message)](https://github.com/jcobban/Genealogy/wiki/Javascript-traceAlert)


Next: [Common Dialog Support](https://github.com/jcobban/Genealogy/wiki/Javascript-Common-Dialog-Support)