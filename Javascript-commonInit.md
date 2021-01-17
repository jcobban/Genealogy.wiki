# function commonInit()

Up: [Javascript Global Services](https://github.com/jcobban/Genealogy/wiki/Javascript-util.js)

Source: [/jscripts/util.js](https://github.com/jcobban/Genealogy/blob/master/jscripts/util.js)

The function `commonInit` is called for all application-specific pages once the document has been loaded.

1. add an event handler for [mouse button clicks](https://github.com/jcobban/Genealogy/wiki/Javascript-documentOnClick) that happen anywhere on the displayed document.  This event handler closes any open modal dialog.
1. add an event handler for [common key down events](https://github.com/jcobban/Genealogy/wiki/Javascript-keyDownPaging).  This assists scrolling through large tables which are displayed in pages.
1. add an event handler for [mouse button clicks](https://github.com/jcobban/Genealogy/wiki/Javascript-displayMenu) on the menu button in the page header.
1. compute the total width of all of the potential elements in the page header. If there is not enough room, hide the social media elements.
1. If a registered user is signed on set up the menu item to display the current user's account information and, if the user has requested it, suppress popup help.  Otherwise set up the menu item to provide the option to sign on or register as a new user.
1. Activate popup help for all form elements. 
1. If the script is running as a result of being invoked for a page that was invoked by method=GET, initialize the global variable `args` to contain a JavaScript object which for each parameter passed to the server script contains a member which is identified by the parameter name shifted to lower case and contains the value of the parameter. If the object contains a member named 'debug' then the global variable `debug` is set to its value.  If the object contains a member named 'text' then activation of TinyMCE visual editors is suppressed.  If the object contains a member named 'lang' the global variable `lang` is set to its value.
1. Specifies action to take when the page is resized by the function [`commonResize`](https://github.com/jcobban/Genealogy/wiki/Javascript-commonResize). This hides or re-displays the FaceBook portion of the header depending upon whether there is enough space.  This also supports changing the orientation of mobile devices.
1. Specifies action to taken when the page is scrolled by the function [`commonScroll`](https://github.com/jcobban/Genealogy/wiki/Javascript-commonScroll).  This implements handling of table displays which are too large to be displayed in a single page.  This includes supporting the PgUp and PgDn keys.
1. Activate support for [Facebook](https://www.facebook.com/) integration.

Next: [function closeFrame(lastChoice)](https://github.com/jcobban/Genealogy/wiki/Javascript-closeFrame)
