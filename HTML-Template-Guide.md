
Up: [Home](https://github.com/jcobban/Genealogy/wiki/)

Each script uses one or more context specific templates which define the contents of the <main> tag within the body of the page.  A template is a file using HTML5 syntax. Aside from the "page" and "dialog" templates, which define the common portions of a page and therefore are a complete HTML document, including the DOCTYPE comment, the `<html>` tag, the `<head>` tag, and the `<body>` tag, most templates only contain the portion of the document that is inserted into the `<main>` tag.  When the application specific template is inserted into the base page tag:
* The text content of the `<h1>` tag is used to set the contents of the `<title>` tag in the `<head>` section.
* The contents of the site tree hierarchy in the page are copied from the  `<div id="breadcrumbs" class="hidden">` tag into the division which is displayed when the user clicks on the menu button.  This is usually the first HTML text in an application specific template and looks like:
```html
<div id="breadcrumbs" class="hidden">
    <a href="/genealogy.php?lang=$LANG">
	Genealogy
    </a>:
    <a href="/Canada/CountriesEdit.php?lang=$LANG">
	List of Supported Countries
    </a>:
    <a href="/genCountry.php?cc=CA&amp;lang=$LANG">
	Canada
    </a>:
</div>	
```
* Any link to a help page that is in the `<h1>` tag is  copied to the division which is displayed when the user clicks on the menu button. The name of the Help page is typically the name of the page followed by the ISO language code and the file-type `.html`.  This supports context specific help text.  A typical `<h1>` tag contains the page title and the help link as follows:
```html
  <h1>Ontario
    <span class="right">
	<a href="/Ontario/genOntarioHelpen.html" target="help">? Help
	</a>
    </span>
  </h1>
```
* The presentation of the layout is contained within a `<div class="body">` which permits customizing the appearance through CSS.
* The insertion point $TRACE is replaced by any non-fatal warning diagnostic messages.  The PHP script can generate output that appears here by appending HTML, for example a paragraph tag, to the global $warn.  The warning text is displayed in class “warning” which defaults to dark yellow text.
* The insertion point $MSG is replaced by the contents of the $msg global variable embedded in a paragraph with class “message” which displays the text in red.
* For each named form element there should be a `<div class="balloon" id="Helpinputname">` which contains the popup which is displayed if the user holds the mouse over the input field or touches the element on a touch-sensitive device. Note that this applies to all form input elements, including buttons, textareas, radio buttons, check boxes, and selects.  For example:
```html
    <button type="button" name="Delete" id="Delete">
        Delete
    </button>
```
requires that the following division be defined:
```html
    <div class='balloon' id='HelpDelete'>
        Click on this button to delete the specific
        sub-district from this district.
    </div>
```
Templates for tabular displays are designed to present a common user interface to deal with the case where there are more lines to display than will fit in the browser view-port.  Pages which wish to take advantage of the common support for paging through such tables identify the HTML `<table>` which is to be paged through by the identifier `id="dataTable"`.  Such scripts typically accept parameters LIMIT= and OFFSET= to identify the portion of the table to display.  The `<table>` is preceded by a block of HTML like:
```html
`      <div class="center" id="topBrowse">
        <span class="left" id="topPrev">
      	  <a href="$NPURI$NPAND$NPPREV">&lt;---</a>
        </span>
        <span class="right" id="topNext">
      	  <a href="$NPURI$NPAND$NPNEXT">---&gt;</a>
        </span>
      	  displaying rows $FIRSTOFFSET to $LASTOFFSET of $TOTALROWS
        <div style="clear: both;"></div>
      </div> <!-- end of top page scroll -->
```

A similar block of HTML can be placed after the table display distinguished by ids starting with "bot".

The common dynamic functionality manipulates this header and trailer code in several ways:
1. The displayed width of the divisions "topBrowse" and "botBrowse" is adjusted to match the minimum of the width of the table "dataTable" and the width of the view-port.
1. If the table is wider than the view-port when the user scrolls the view-port left and right these divisions are also shifted so that the entire width is visible.
1. If the span "topPrev" is displayed, that is the display is not at the beginning of the table, then the key PgUp follows the link in the contained `<a>` link.
1. If the span "topNext" is displayed, that is the display is not at the beginning of the table, then the key PgDn follows the link in the contained `<a>` link.

The templates for the [sample site](https://www.jamescobban.net/genealogy.php) are kept in the folder [/templates](https://www.jamescobban.net/templates/).  This is where the [class FtTemplate](https://github.com/jcobban/Genealogy/wiki/class-FtTemplate) looks for them, although the base [class Template](https://github.com/jcobban/Genealogy/wiki/class-Template) doesn't care.  If you look at that directory the display of the contents is adjusted so that a script is used to open the template which on the left side displays how the template looks when using the main CSS file for the site but with the substitution points left in their raw form.  The special $MSG and $TRACE substitutions are displayed with the type highlighting specified by the CSS.  The right side of the display contains the raw HTML,XML, or JSON of the template.

![Viewing a Template](https://www.jamescobban.net/Images/ViewTemplate.png)

Next: [Help Page Guide](https://github.com/jcobban/Genealogy/wiki/Help-Page-Guide)