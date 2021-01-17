
Up: [Javascript Programming Guide](https://github.com/jcobban/Genealogy/wiki/Javascript-Programming-Guide)

Initialization of dynamic browser functionality that is performed for all pages is implemented in [/jscripts/util.js](https://github.com/jcobban/Genealogy/blob/master/jscripts/util.js).  This file also includes functions which are available to all scripts.

When this script is included it checks whether the ECMAScript (JavaScript) implementation in the current browser supports at a minimum the ES2015 standard.  In particular it demands support for `let`, `const`, `addEventListener`, and Unicode.  This means that all versions of Microsoft Internet Explorer prior to release 11 will fail and the user is notified to upgrade. 

## Table of Contents
* [function addOption(select, text, value)](https://github.com/jcobban/Genealogy/wiki/Javascript-addOption)
* [function commonInit(event)](https://github.com/jcobban/Genealogy/wiki/Javascript-commonInit)
* [function closeFrame(lastChoice)](https://github.com/jcobban/Genealogy/wiki/Javascript-closeFrame)
* [function createFromTemplate(template, parms)](https://github.com/jcobban/Genealogy/wiki/Javascript-createFromTemplate)
* [function displayHelp(element)](https://github.com/jcobban/Genealogy/wiki/Javascript-displayHelp)
* [function getParmsFromXml(element)](https://github.com/jcobban/Genealogy/wiki/Javascript-getParmsFromXml)
* [function hide(id)](https://github.com/jcobban/Genealogy/wiki/Javascript-hide)
* [function hideHelp(id)](https://github.com/jcobban/Genealogy/wiki/Javascript-hideHelp)
* [function hideLoading(id)](https://github.com/jcobban/Genealogy/wiki/Javascript-hideHelp)
* [function hideRightColumn()](https://github.com/jcobban/Genealogy/wiki/Javascript-hideRightColumn)
* [function openFrame(name, url, side)](https://github.com/jcobban/Genealogy/wiki/Javascript-openFrame)
* [function openSignon()](https://github.com/jcobban/Genealogy/wiki/Javascript-openSignon)
* [function popupAlert(msg, element)](https://github.com/jcobban/Genealogy/wiki/Javascript-popupAlert)
* [function popupLoading()](https://github.com/jcobban/Genealogy/wiki/Javascript-popupLoading)
* [function popupLoadingText()](https://github.com/jcobban/Genealogy/wiki/Javascript-popupLoadingText)
* [function show(id)](https://github.com/jcobban/Genealogy/wiki/Javascript-show)
* [function showHelp(id)](https://github.com/jcobban/Genealogy/wiki/Javascript-showHelp)
* [function showImage(ev)](https://github.com/jcobban/Genealogy/wiki/Javascript-showImage)
* [function traceAlert(message)](https://github.com/jcobban/Genealogy/wiki/Javascript-traceAlert)

There are a number of functions which are defined but only used by other methods defined in util.js:

* [function addHelpAbbrs(helpDiv, abbrTable)](https://github.com/jcobban/Genealogy/wiki/Javascript-addHelpAbbrs)
* [function documentOnClick(ev)](https://github.com/jcobban/Genealogy/wiki/Javascript-documentOnClick)
* [function getArgs](https://github.com/jcobban/Genealogy/wiki/Javascript-getArgs)
* [function getHelpPopupOption](https://github.com/jcobban/Genealogy/wiki/Javascript-getHelpPopupOption)
* [function getOffsetLeft(element)](https://github.com/jcobban/Genealogy/wiki/Javascript-getOffsetLeft)
* [function getOffsetRight(element)](https://github.com/jcobban/Genealogy/wiki/Javascript-getOffsetRight)
* [function getOffsetTop(element)](https://github.com/jcobban/Genealogy/wiki/Javascript-getOffsetTop)
* [function hideDialog(ev)](https://github.com/jcobban/Genealogy/wiki/Javascript-hideDialog)
* [function keyDown(ev)](https://github.com/jcobban/Genealogy/wiki/Javascript-keyDown)
* [function displayMenu(ev)](https://github.com/jcobban/Genealogy/wiki/Javascript-displayMenu)
* [function keyDownPaging(ev)](https://github.com/jcobban/Genealogy/wiki/Javascript-keyDownPaging)
* [function keyDownMenu(ev)](https://github.com/jcobban/Genealogy/wiki/Javascript-keyDownMenu)
* [function unicodeSupported](https://github.com/jcobban/Genealogy/wiki/Javascript-unicodeSupported)


Next: [Common Dialog Support](https://github.com/jcobban/Genealogy/wiki/Javascript-Common-Dialog-Support)