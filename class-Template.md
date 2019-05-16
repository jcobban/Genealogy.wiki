# class \Templating\Template

Up: [PHP Programming Guide](https://github.com/jcobban/Genealogy/wiki/PHP-Programming-Guide)

[Source Code](https://github.com/jcobban/Genealogy/blob/master/includes/Genealogy/TemplateOnly.inc)

The Template class provides the ability to load a model of a document into the server and then customize it by inserting information obtained from the user or from the database.  This separates the presentation of information to the client from its internal representation.  There are several reasons to do this:
* The expertise required for doing web presentation is very different from the expertise required to design the application logic of the system.  Web presentation should be done by staff who are as close to the end user as possible using tools which facilitate this aspect of development.
* Different environments may require different styles of presentation.  One particular case is support of internationalization.  Another is if a web-site is to be embedded within a site which already has a standard presentation.
## Template Design
The template file is a valid file following the syntax of a particular format, usually a HypertText Markup Language (HTML), eXtensible Markup Language (XML) or JavaScript Object Notation (JSON) document containing named insertion points.   It is particularly important that tags are properly closed in templates, as otherwise template expansion may behave unpredictably. 

Unlike most popular PHP template tools, including PHP itself, this template engine does not incorporate any procedural logic code.  There is complete separation of application logic and page appearance.

Insertion points for text are identified using a notation based upon [Perl](https://www.perl.org/) and [PHP (PHP Hypertext Preprocessor)](https://www.php.net/) string literal interpolation and have case sensitive names.  For example '$MAIN' in a template is replaced by the value of the substitution with name 'MAIN'.  If an insertion point is immediately followed by digits or letters  or a left square bracket or an object member reference “->” which are **not** part of the name of the substitution the insertion point can be delimited by using either '${name}' or '{$name}'.  For example in the following:
```html
<a href="Census{$censusYear}Details.php?District=$district&SubDistrict=$subDistrict&Division=$division&page=$page">Display Page</a>
```
the insertion must be marked off with braces so that it is not interpreted as a request to insert the value of 'censusYearDetails'.

The template engine supports the syntax of variable insertion in a string literal constant enclosed in double quotes '”' as defined by PHP 7. Specifically if the character before or after the dollar sign is not a left brace “{“ then the name cannot start with a digit or a special character other than underscore, although it can start with any UNICODE character that is not part of ASCII.  For example "$15.25" is not interpreted as a request to insert the value of variable "15", "${}" is not interpreted as a request to insert the value of variable "", but “$Ümłãůt” is interpreted as a request to insert the value assigned to 'Ümłãůt'.  To match PHP 7 the “name” can contain an unquoted subscript or a member name reference: for example “$array[1]”, “$array[name]”, or “$object->member”.  However a non-numeric subscript should not be enclosed in quotes: for example “$array['name']” is interpreted as  the insertion point '$array' followed by literal text “['name']” for consistency with PHP.  There is no validation of the contents of anything inside braces, for example "{$array*$index}" or “${end-$start}” are accepted by the template engine.  However all expressions, whether valid or not for PHP, are interpreted by the template engine as literal strings to search the set of substitution values.  “$array[1]” is replaced by the value assigned by `$template‑>set('array[1]', 'value')` not the second element of the array assigned by `$template‑>set('array', array('1stvalue','2ndvalue'))`.  If a dollar sign is not to be interpreted as the beginning of an insertion point but is followed by a character that would make it look like an insertion point, the dollar sign should be escaped: “\\$”.

The application script can insert at each insertion point:
1. A file, referred to as a sub-template.  This supports using a master template that provides a common appearance to pages on the site, plus separate templates for major sub-divisions of the page to customize it for a particular application.  This is specified by calling `$template‑>includeSub($filename, $insertionpointname)`.  For example the sample template [/templates/pageen.html](https://www.jamescobban.net/templates/pageen.html) defines a page divided into HTML5 header, main, and footer sections, initializes the contents of the header and footer, and contains an insertion point $MAIN that permits using a sub-template to define the contents of the main section.
2. A simple text substitution.  This is specified by calling:
```php
 $template‑>set($insertionpointname, $string).
```
By convention substitution points whose value is assigned by method Template::set are identified by all upper-case identifiers.  There are special insertion identifiers that the application should not specify:

| name | contains |
| ---- | -------- |
| MSG | If any error messages have been accumulated by the application script in the global variable $msg then that text is included inside a paragraph with class "message" which the distributed styles.css causes the text to be displayed in red. |
| TRACE | If any trace messages have been accumulated by the application script, including trace messages generated by the template processor if debugging is enabled, then these messages are displayed inside a &lt;div class='warning'&gt so the text is displayed in dark yellow by the distributed styles.css.  Note that if the template file does not contain this insertion point, the warning messages generated during the processing of the template are displayed at the end of the output. |
| TITLE | If the script does not define this value it is set to the text contents of the first &lt;h1&gt; tag in the generated page after application of all preceding substitutions.  This value is typically displayed by the browser as the title of the window. |

Classes derived from Template can define further values based upon the environment.  For example the class FtTemplate which is used by the Family Tree application defines the following:

| name | contains |
| ---- | -------- |
| DEBUG | 'Y' if debugging is activated, otherwise 'N'.  This is used to pass the debugging activation state of the current script to any scripts requested from this script. |
| ADURL | the URL of an advertising page to display.  This is a randomly chosen page from the Advertisements directory. |
| IECRAP | special attributes that are required in some tags to support IE7 |
| USERID | the identifier of the current user |
| AUTHORIZED | a string containing a comma-separated list of capabilities of the current user |
| OPTION | a numeric value representing a bit-mask of options chosen by the current user |
| BLOGFLAG | If the current user has messages from other users this is a piece of HTML that is displayed to draw the user's attention.  The standard version is a bold red exclamation mark. |
| CONTRIBUTE |if there is no user signed on from the browser this is a string to display in place of the userid |
| KEYWORDS | this contains additional keywords to add to the page header |
| CONTACTKEY | if the current page is associated with a particular record in the database, this field contains the key of that record |
| CONTACTTABLE | if the current page is associated with a particular table in the database, this field contains the name of that table |
| CONTACTSUBJECT |this is the subject used for messages sent to administration when the user clicks on the "Contact Author" button. |
| BREADCRUMBS | this is a trail of breadcrumbs, consisting of a set of hyperlinks, which shows the place in the site hierarchy where the current page is located.  This is the contents of a &lt;div id='breadcrumbs'&gt;. |

In addition the application script can apply a set of instructions controlling how a specific tag in an HTML or XML document is to be presented.  Among other services a tag can be removed, or repeated multiple times with any insertion points within the tag expanded with values specific to each copy.  See [TemplateTag::update](https://github.com/jcobban/Genealogy/wiki/TemplateTag::update).

This more-powerful substitution mechanism is modeled on JavaScript Document Object Model (DOM) support as used in a browser or in Node.js.  This mechanism permits defining modifying HTML tags which are identified either by the use of the id attribute, or by navigating through the DOM.  It not only permits modifying insertion points which are contained within a specific tag, but also creating multiple copies of a tag, or deleting a tag.

A master template file may be used to define the common appearance of all pages on the site.  For example it typically specifies the appearance of the header and footer sections of all pages, and identifies the common Cascading Style Sheet which defines the appearance of almost all elements within the site.

If the page requires dynamic functionality that runs in the browser then add one or more &lt;script&gt; tags at the bottom of the file.
```html
    <script src="/jscripts/js20/http.js" type="text/javascript">
    </script>
    <script src="/jscripts/util.js" type="text/javascript">
    </script>
    <script src="/jscripts/default.js" type="text/javascript">
    </script>
```

It is recommended to include these at the bottom of the file because scripts are acted on when they are encountered as the page is loaded from the server.   
* Placing scripts at the bottom of the template file ensures these scripts have access to the DOM for all of the tags defined in the template file prior to the &lt;script&gt; tag.  Otherwise the scripts would have to define a method to be called once the entire DOM is loaded and only examine the DOM from that function.
* Placing script includes at the bottom also speeds up the presentation of the page because the browser does not have to wait for the scripts to be loaded before starting to display the body of the page. 

## Alternate Syntax
The template engine supports an alternate syntax for defining insertion points, enclosing them between double braces.  In this syntax “{{name}}” has the same behavior as “$name” in the PHP style.  The two formats cannot be mixed in the same template file.

## Table of Contents:
* [new Template($filename)](https://github.com/jcobban/Genealogy/wiki/new-Template)
* [$template->customization()](https://github.com/jcobban/Genealogy/wiki/Template::customization)
* [$template->open($filename)](https://github.com/jcobban/Genealogy/wiki/Template::open)
* [$template->fileExists()](https://github.com/jcobban/Genealogy/wiki/Template::fileExists)
* [$template->includeSub($filename, $submarker, $after)](https://github.com/jcobban/Genealogy/wiki/Template::includeSub)
* [$template->set($marker, $value, $doSubs)](https://github.com/jcobban/Genealogy/wiki/Template::set)
* [$template->setFields($array)](https://github.com/jcobban/Genealogy/wiki/Template::setFields)
* [$template->updateTag($elementid, $modifier)](https://github.com/jcobban/Genealogy/wiki/Template::updateTag)
* [$template->getDocument()](https://github.com/jcobban/Genealogy/wiki/Template::getDocument)
* [$template->compile()](https://github.com/jcobban/Genealogy/wiki/Template::compile)
* [$template->displayBegin()](https://github.com/jcobban/Genealogy/wiki/Template::displayBegin)
* [$template->displayEnd()](https://github.com/jcobban/Genealogy/wiki/Template::displayEnd)
* [$template->getRawTemplate()](https://github.com/jcobban/Genealogy/wiki/Template::getRawTemplate)
* [$template->getElementById($id)](https://github.com/jcobban/Genealogy/wiki/Template::getElementById)
* [$template[$id]](https://github.com/jcobban/Genealogy/wiki/Template::subscripting)
* [$template->switchCase($prefix, $value)](https://github.com/jcobban/Genealogy/wiki/Template::switchCase)
* [$template->ifThenElse($expression, $thenid, $elseid)](https://github.com/jcobban/Genealogy/wiki/Template::ifThenElse)
* [$template->debug](https://github.com/jcobban/Genealogy/wiki/Template::debug)

Next: [class FtTemplate](https://github.com/jcobban/Genealogy/wiki/class-FtTemplate)
