# Javascript Programming Guide

Up: [Home](https://github.com/jcobban/Genealogy/wiki/)

The dynamic functionality of the page is implemented in the file “pageName.js” in the same directory folder as the PHP script.

Common functionality for all pages is defined in the function commonInit in /jscripts/util.js.  This function is called for all scripts once the document is loaded.

## Table of Contents
* [function getArgs()](https://github.com/jcobban/Genealogy/wiki/Javascript-getArgs)
* [function getHelpPopupOption()](https://github.com/jcobban/Genealogy/wiki/Javascript-getHelpPopupOption)
* [function addHelpAbbrs(helpDiv, abbrTable)](https://github.com/jcobban/Genealogy/wiki/Javascript-addHelpAbbrs)
* [function showHelp()](https://github.com/jcobban/Genealogy/wiki/Javascript-showHelp)
* [function hideHelp()](https://github.com/jcobban/Genealogy/wiki/Javascript-hideHelp)
* [function keyDown(e)](https://github.com/jcobban/Genealogy/wiki/Javascript-keyDown)
* [function displayHelp(element)](https://github.com/jcobban/Genealogy/wiki/Javascript-displayHelp)
* [function eltMouseOver()](https://github.com/jcobban/Genealogy/wiki/Javascript-eltMouseOver)
* [function popupHelp()](https://github.com/jcobban/Genealogy/wiki/Javascript-popupHelp)
* [function eltMouseOut()](https://github.com/jcobban/Genealogy/wiki/Javascript-eltMouseOut)
* [function actMouseOverHelp(element)](https://github.com/jcobban/Genealogy/wiki/Javascript-actMouseOverHelp)
* [function displayMenu(ev)](https://github.com/jcobban/Genealogy/wiki/Javascript-displayMenu)
* [function displayDialog(dialog,  templateId,   parms, element, action, defer)](https://github.com/jcobban/Genealogy/wiki/Javascript-displayDialog)
* [function addEventHandler(element, type, handler)](https://github.com/jcobban/Genealogy/wiki/Javascript-addEventHandler)
* [function stopProp(ev)](https://github.com/jcobban/Genealogy/wiki/Javascript-stopProp)
* [function hideDialog(ev)](https://github.com/jcobban/Genealogy/wiki/Javascript-hideDialog)
* [function dialogIsDisplayed()](https://github.com/jcobban/Genealogy/wiki/Javascript-dialogIsDisplayed)
* [function dialogMouseDown(event)](https://github.com/jcobban/Genealogy/wiki/Javascript-dialogMouseDown)
* [function dialogMouseMove(event)](https://github.com/jcobban/Genealogy/wiki/Javascript-dialogMouseMove)
* [function dialogMouseUp()](https://github.com/jcobban/Genealogy/wiki/Javascript-dialogMouseUp)
* [function documentOnClick(event)](https://github.com/jcobban/Genealogy/wiki/Javascript-documentOnClick)
* [function keyDownPaging(e)](https://github.com/jcobban/Genealogy/wiki/Javascript-keyDownPaging)
* [function commonInit(event)](https://github.com/jcobban/Genealogy/wiki/Javascript-commonInit)
* [function traceAlert(message)](https://github.com/jcobban/Genealogy/wiki/Javascript-traceAlert)
* [function popupLoading(element)](https://github.com/jcobban/Genealogy/wiki/Javascript-popupLoading)
* [function popupLoadingText(element, text)](https://github.com/jcobban/Genealogy/wiki/Javascript-popupLoadingText)
* [function hideLoading()](https://github.com/jcobban/Genealogy/wiki/Javascript-hideLoading)
* [function popupAlert(msg, element)](https://github.com/jcobban/Genealogy/wiki/Javascript-popupAlert)
* [function createFromTemplate(template, parms, unused)](https://github.com/jcobban/Genealogy/wiki/Javascript-createFromTemplate)
* [function openFrame(name, url, side)](https://github.com/jcobban/Genealogy/wiki/Javascript-openFrame)
* [function closeFrame()](https://github.com/jcobban/Genealogy/wiki/Javascript-closeFrame)




For each form element the script called once the page is loaded initializes the common dynamic functionality.

* Common keystroke handling for input fields is supported by defining a handler for the keydown event.  The default implementation is the function keyDown in the file /jscripts/util.js;
* Common popup help is implemented by 
```javascript
element.onmouseover = eltMouseOver; 
element.onmouseout  = eltMouseOut;
```
* Each input element can be assigned a standard validation handler by: 
```javascript
element.checkfunc = checkXxxxx;
```

The checkXxxxx functions are called by the onchange method.   These functions add the class “error” if they fail and remove it if they succeed.  The class “error” changes the text color to red.   There is a set of common check functions in /jscripts/CommonForm.js which can be used as a model to create custom validation routines.

As an alternative to using the standard alert function, whose appearance and position cannot be customized, this script should use  popupAlert.  This uses a template in the common page template and positions the popup relative to a specific element on the page.

Next: [HTML Template Guide](https://github.com/jcobban/Genealogy/wiki/HTML-Template-Guide)