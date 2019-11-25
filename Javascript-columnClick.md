# function columnClick(ev)

Up: [Common Form Handling](https://github.com/jcobban/Genealogy/wiki/Javascript-CommonForm)

Source: [/jscripts/commonForm.js](https://github.com/jcobban/Genealogy/blob/master/jscripts/commonform.js)

The function columnClick is the event handler for "left" button mouse click events on table header cells.   It hides the entire column if the column is displayed, except for enough width to permit clicking on the "hidden" column, and redisplays the entire column if it is hidden.  It has one parameter, an instance of a DOM `Event` which contains information about the mouse click. The global `this` contains a reference to the `<input>` field.

Next: [function columnWiden(ev)](https://github.com/jcobban/Genealogy/wiki/Javascript-columnWiden)

