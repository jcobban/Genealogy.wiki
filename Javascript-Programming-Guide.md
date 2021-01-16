
Up: [Home](https://github.com/jcobban/Genealogy/wiki/)

The dynamic functionality of the page is implemented in the file “pageName.js” in the same directory folder as the PHP script.

There is a library of utility functions used to present a common appearance implemented in [/jscripts/util.js](https://github.com/jcobban/Genealogy/blob/master/jscripts/util.js).
This includes

* common functionality for displaying popup or modal dialogs, including element specific help, and alerts.  A Help dialog appears if you click on an input field, press the F1 key while the focus is on a form element, or hover the mouse over a form element for 2 seconds.  
* To avoid making the family tree editing experience too confusing the edit window is tiled into two sub-windows so the user can always see not only the current editing window, but also the window from which the current window was opened.
* Common keystroke and mouse behavior.

For each form element the application-specific script called once the page is loaded initializes the  dynamic functionality of each element.

Common functionality which must be performed for all pages once they are loaded is defined in the function commonInit.

## Table of Contents
* [Initialization and Global Services](https://github.com/jcobban/Genealogy/wiki/Javascript_util.js)
* [Common Dialog Support](https://github.com/jcobban/Genealogy/wiki/Javascript-Common-Dialog-Support)
* [function keyDown(ev)](https://github.com/jcobban/Genealogy/wiki/Javascript-keyDown)
* [function displayMenu(ev)](https://github.com/jcobban/Genealogy/wiki/Javascript-displayMenu)
* [function addEventHandler(element, type, handler)](https://github.com/jcobban/Genealogy/wiki/Javascript-addEventHandler)
* [function keyDownPaging(ev)](https://github.com/jcobban/Genealogy/wiki/Javascript-keyDownPaging)
* [function keyDownMenu(ev)](https://github.com/jcobban/Genealogy/wiki/Javascript-keyDownMenu)
* [function traceAlert(message)](https://github.com/jcobban/Genealogy/wiki/Javascript-traceAlert)
* [function openFrame(name, url, side)](https://github.com/jcobban/Genealogy/wiki/Javascript-openFrame)
* [function closeFrame()](https://github.com/jcobban/Genealogy/wiki/Javascript-closeFrame)
* [Common Input Validation](https://github.com/jcobban/Genealogy/wiki/Javascript-CommonForm)
* [Location Services](https://github.com/jcobban/Genealogy/wiki/Javascript-Location-Services)


Next: [HTML Template Guide](https://github.com/jcobban/Genealogy/wiki/HTML-Template-Guide)