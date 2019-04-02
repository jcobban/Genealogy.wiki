# HTML Template Guide
Each script uses one or more context specific templates which define the contents of the <main> tag within the body of the page:
* The text content of the &lt;h1&gt; tag is used to set the contents of the &lt;title&gt; tag in the &lt;head&gt; section.
* The contents of the site tree hierarchy in the page is copied from the  &lt;div id="breadcrumbs" class="hidden"&gt; tag into the division which is displayed when the user clicks on the menu button.
* Any link to a help page that is in the &lt;h1&gt; tag is  copied to the division which is displayed when the user clicks on the menu button.
* The presentation of the layout is contained within a &lt;div class="body"&gt; which permits customizing the appearance through CSS.
* The insertion point $TRACE is replaced by any non-fatal warning diagnostic messages.  The PHP script can generate output that appears here by appending HTML, for example a paragraph tag, to the global $warn.  The warning text is displayed in class “warning” which defaults to dark yellow text.
* The insertion point $MSG is replaced by the contents of the $msg global variable embedded in a paragraph with class “message” which displays the text in red.
* For each &lt;input name=”inputname”&gt; there should be a &lt;div class="balloon" id="Helpinputname"&gt; which contains the popup which is displayed if the user holds the mouse over the input field. Note that this applies to all form input elements, including button, textarea, and select.
