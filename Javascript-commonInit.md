# function commonInit()

Up: [Javascript Programming Guide](https://github.com/jcobban/Genealogy/wiki/Javascript-Programming-Guide)

Source: [/jscripts/util.js](https://github.com/jcobban/Genealogy/blob/master/jscripts/util.js)

The function commonInit is called for all application-specific pages once the document has been loaded.

1. add an event handler for [mouse button clicks](https://github.com/jcobban/Genealogy/wiki/Javascript-documentOnClick) that happen anywhere on the displayed document.
1. add an event handler for [pageUp and pageDown key down events](https://github.com/jcobban/Genealogy/wiki/Javascript-keyDownPaging).
1. add an event handler for [mouse button clicks](https://github.com/jcobban/Genealogy/wiki/Javascript-displayMenu) on the menu button in the page header.
1. compute the total width of all of the potential elements in the page header. If there is not enough room, hide the social media elements.
1. If a registered user is signed on set up the menu item to display the current user's account information and, if the user has requested it, suppress popup help.  Otherwise set up the menu item to provide the option to sign on or register as a new user.
1. Activate popup help for all form elements. 

Next: [Javascript Programming Guide](https://github.com/jcobban/Genealogy/wiki/Javascript-Programming-Guide)
