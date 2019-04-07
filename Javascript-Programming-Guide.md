# Javascript Programming Guide

Up: [Home](https://github.com/jcobban/Genealogy/wiki/)

The dynamic functionality of the page is implemented in the file “pageName.js” in the same directory folder as the PHP script.

There is a library of utility functions used to present a common appearance in /jscripts/util.js.  This includes

* common functionality for displaying popup or modal dialogs, including element specific help, and alerts.
* To avoid making the family tree editing experience too confusing the screen is tiled into two sub-windows so the user can always see not only the current editing window, but also the window from which the current window was opened.
* Common keystroke and mouse behavior.

For each form element the application-specific script called once the page is loaded initializes the  dynamic functionality of each element.

Common functionality which must be performed for all pages once they are loaded is defined in the function commonInit.

## Table of Contents
* [function commonInit(event)](https://github.com/jcobban/Genealogy/wiki/Javascript-commonInit)
* [function getArgs()](https://github.com/jcobban/Genealogy/wiki/Javascript-getArgs)
* [Common Dialog Support](https://github.com/jcobban/Genealogy/wiki/Javascript-Common-Dialog-Support)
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
* [function traceAlert(message)](https://github.com/jcobban/Genealogy/wiki/Javascript-traceAlert)
* [function popupLoading(element)](https://github.com/jcobban/Genealogy/wiki/Javascript-popupLoading)
* [function popupLoadingText(element, text)](https://github.com/jcobban/Genealogy/wiki/Javascript-popupLoadingText)
* [function hideLoading()](https://github.com/jcobban/Genealogy/wiki/Javascript-hideLoading)
* [function popupAlert(msg, element)](https://github.com/jcobban/Genealogy/wiki/Javascript-popupAlert)
* [function createFromTemplate(template, parms, unused)](https://github.com/jcobban/Genealogy/wiki/Javascript-createFromTemplate)
* [function openFrame(name, url, side)](https://github.com/jcobban/Genealogy/wiki/Javascript-openFrame)
* [function closeFrame()](https://github.com/jcobban/Genealogy/wiki/Javascript-closeFrame)





Next: [HTML Template Guide](https://github.com/jcobban/Genealogy/wiki/HTML-Template-Guide)