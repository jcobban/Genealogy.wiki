# Javascript Programming Guide

Up: [Home](https://github.com/jcobban/Genealogy/wiki/)

The dynamic functionality of the page is implemented in the file “pageName.js” in the same directory folder as the PHP script.

Common functionality for all pages is defined in the function commonInit in /jscripts/util.js.  This function is called for all scripts once the document is loaded.

## Table of Contents
* function getArgs()
* function getHelpPopupOption()
* function addHelpAbbrs(helpDiv, abbrTable)
* function showHelp()
* function hideHelp()
* function keyDown(e)
* function displayHelp(element)
* function eltMouseOver()
* function popupHelp()
* function eltMouseOut()
* function actMouseOverHelp(element)
* function displayMenu(ev)
* function displayDialog(dialog,  templateId,   parms, element, action, defer)
* function addEventHandler(element, type, handler)
* function stopProp(ev)
* function hideDialog(ev)
* function dialogIsDisplayed()
* function dialogMouseDown(event)
* function dialogMouseMove(event)
* function dialogMouseUp()
* function documentOnClick(event)
* function keyDownPaging(e)
* function commonInit(event)
* function traceAlert(message)
* function popupLoading(element)
* function popupLoadingText(element, text)
* function hideLoading()
* function popupAlert(msg, element)
* function createFromTemplate(template, parms, unused)
* function openFrame(name, url, side)
* function closeFrame()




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