
Up: [Home](https://github.com/jcobban/Genealogy/wiki/)

The dynamic functionality of the page is implemented in the file “pageName.js” in the same directory folder as the PHP script.

There is a library of utility functions used to present a common appearance implemented in [/jscripts/util.js](https://github.com/jcobban/Genealogy/blob/master/jscripts/util.js) for older code which does not support ES2015 and in [/jscripts6/util.js](https://github.com/jcobban/Genealogy/blob/master/jscripts6/util.js) for code which has been rewritten to exploit the new capabilities of ES2015, particularly import and export control.

This file includes:

* common functionality for displaying popup or modal dialogs, including element specific help, and alerts.  A Help dialog appears if you click on an input field, press the F1 key while the focus is on a form element, or hover the mouse over a form element for 2 seconds.  
* To avoid making the family tree editing experience too confusing the edit window is tiled into two sub-windows so the user can always see not only the current editing window, but also the window from which the current window was opened.
* Common keystroke and mouse behavior.

For each form element the application-specific script called once the page is loaded initializes the  dynamic functionality of each element.

## Table of Contents
* [Initialization and Global Services](https://github.com/jcobban/Genealogy/wiki/Javascript-util.js)
* [Common Dialog Support](https://github.com/jcobban/Genealogy/wiki/Javascript-Common-Dialog-Support)
* [Common Input Validation](https://github.com/jcobban/Genealogy/wiki/Javascript-CommonForm)
* [Location Services](https://github.com/jcobban/Genealogy/wiki/Javascript-Location-Services)
* [Vital Statistics Services](https://github.com/jcobban/Genealogy/wiki/Javascript-Vital-Statistics-Services)


Next: [HTML Template Guide](https://github.com/jcobban/Genealogy/wiki/HTML-Template-Guide)