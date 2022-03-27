Up: [PHP Programming Guide](https://github.com/jcobban/Genealogy/wiki/PHP-Programming-Guide)

The PHP scripts running on the Web Server have access to a set of services specific to the implementation: 
## common.inc
The code in all of the class implementations, and in the PHP scripts that implement the user interface, depends upon common functionality that is implemented in the include file [/Genealogy/common.inc](https://github.com/jcobban/Genealogy/blob/master/includes/Genealogy/common.inc).  This is included in every script that provides services.  Note, however, that this script uses the services provided by several of the class definitions, so it must be included **after** the includes for all of the classes that are referenced by the script.  This include file takes care of the following functionality:
1. Obtains a PDO connection resource to the database server in the global variable `$connection`.  This resource is initialized such as to deliver consistent behavior, and the only feature that is typically altered by individual scripts is whether fetch and fetchAll return an ordered or associative array.  The parameters for initializing
this connection are obtained from the include file [/Genealogy/configDb.inc](https://github.com/jcobban/Genealogy/blob/master/includes/Genealogy/configDb.inc) and selected based upon the domain name.
2. Initializes the variable `$userid` with the user name of the current user from the session information.  If this is not an empty string the variable `$user` is initialized to an instance of the [class User](https://github.com/jcobban/Genealogy/wiki/class-User).
3. Initializes the variable `$browser` as an associative array of information about the user's browser.  Only the keys: 'browser', 'version', 'majorver', and 'minorver' are guaranteed to be present.
4. Defines a global variable `$msg` which is used to collect serious error messages that prevent the current script from performing its function.  If this variable is not empty its contents are displayed in a paragraph with `class='message'` so that the text is displayed in red.
5. Defines a global variable `$warn` which is used to collect diagnostic information including messages indicating that non-terminal errors, such as ignoring an invalid parameter, have been detected.  Each message that is added to this variable should be enclosed in an HTML &lt;p&gt; tag so that it will appear properly when displayed to the user.  The accumulated contents of this string value are displayed as part of a page by the global function showTrace.
6. Initializes the variable `$authorized` with the set of authorizations of the current user.  To avoid documenting the internal content of this variable, which may change in the future, the `function canUser` should be used to determine whether the current user can perform a particular function.
7. Defines a global variable `$debug` which is set to true if a parameter 'debug=Y' or 'debug=Yes' is passed either by method='get'or method='post' and the current user is authorized to enable debugging output, that is `canUser('debug')` is true.  Almost all scripts check for this global setting and add additional messages to `$warn` if it is true.  In particular the method dump of each of the database record classes adds an HTML table displaying the contents of the current record to `$warn` if `$debug` is `true`.  Normally only an administrator can set this option.

Defines a set of global functions in the namespace Genealogy which provide common services:

* [canUser](https://github.com/jcobban/Genealogy/wiki/common-canUser)
* [globalExpHandler](https://github.com/jcobban/Genealogy/wiki/common-globalExpHandler)
* [htmlHeader](https://github.com/jcobban/Genealogy/wiki/common-htmlHeader)
* [pageTop](https://github.com/jcobban/Genealogy/wiki/common-pageTop)
* [pageBot](https://github.com/jcobban/Genealogy/wiki/common-pageBot)
* [dialogBot](https://github.com/jcobban/Genealogy/wiki/common-dialogBot)
* [isFirstVowel](https://github.com/jcobban/Genealogy/wiki/common-isFirstVowel)
* [translateWords](https://github.com/jcobban/Genealogy/wiki/common-translateWords)
* [pctClass](https://github.com/jcobban/Genealogy/wiki/common-pctClass)
* [curPageURL](https://github.com/jcobban/Genealogy/wiki/common-curPageURL)
* [display_xml_error](https://github.com/jcobban/Genealogy/wiki/common-display_xml_error)
* [showTrace](https://github.com/jcobban/Genealogy/wiki/common-showTrace)
* [debugParm](https://github.com/jcobban/Genealogy/wiki/common-debugParm)
* [arrayToXML](https://github.com/jcobban/Genealogy/wiki/common-arrayToXML)
* [arrayToJSON](https://github.com/jcobban/Genealogy/wiki/common-arrayToJSON)

6. Defines the `function showTrace`.  If `$warn` is not empty this function encloses the value of `$warn` in a `<div class='warning'>` which causes the text of the messages to appear in dark yellow by default.  It then clears `$warn`.  This function may be called multiple times within a single script.
7. Defines the `function canUser` which takes the desired function to perform as a string parameter and returns true if the current user can perform the function.  This searches the string value of the field 'auth' for the currently signed on user for a match on the requested token. This always returns true for an administrator, that is a user who has `$user‑>get('auth') == 'yes'`.  It returns false for casual visitors.
10. Defines the `function htmlHeader` which emits the initial portion of a web page in the case where the script does not yet support the use of Templates including the document type comment, the &lt;html&gt; tag, and the &lt;head&gt; section of the page.  This function takes three parameters:  the first is the title of the page.  The second is an optional array containing the paths to the Javascript files used by this script.  The third parameter is set to true if the current page requires the inclusion of its own CSS style sheet.  This function is scheduled to be removed once the entire system has migrated to the use of templates.  The implementation uses the standard page template to lay out the page.  


Next: [class \Templating\Template](https://github.com/jcobban/Genealogy/wiki/class-Template)