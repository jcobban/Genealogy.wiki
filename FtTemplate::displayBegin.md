#$template->displayBegin()

Up: [class FtTemplate](https://github.com/jcobban/Genealogy/wiki/class-FtTemplate)

This method is called after the raw template files have been assembled but before any of the update logic is performed.  The sample version for the Family Tree web-site defines a set of common substitution values based upon the environment and copies the contents of a &lt;div id='breadcrumbs'&gt; from the template into the hidden division in the &lt;header&gt; section, which is displayed when the user clicks on the menu button.  Specifically this routine sets the value of the global substitution ‘BREADCRUMBS'  which insertion point appears in the header of the master page template.
```php
$crumbTag	        = $template['breadcrumbs'];
$breadcrumbs	        = $crumbTag->innerHTML();
$this->set('BREADCRUMBS',	$breadcrumbs, true);
$crumbTag->update(null);	// delete the template tag
```
This has the effect of extracting the contents of the tag with id=”breadcrumbs”, substituting any global substitutions, and applying any specific tag updates, defined by calls to $template‑>updateTag, that match tags within the contents, and ensuring that any such tag updates are not applied again when the template is generated.  In particular this permits the page script to control which breadcrumb entries are displayed based upon input parameters to the script.  For example the script BlogPost.php does the following:
```php
if ($parentblogid == 0)
    $template['parentBlog']‑>update(null);
else
    $template['parentBlog']‑>update(array('parentblogid' => $parentblogid));
```
to manipulate a tag that looks like the following which is within the tag with id=”breadcrumbs”:
```html
<span id="parentBlog">
  <a href="BlogPost.php?table=Blogs&blogid=$parentblogid">
		Blog $parentblogid
  </a>:
</span>
```
To support script specific CSS the common page templates define a link tag with id=”otherStylesheets” in the <head> section which looks like:
```html
<link rel='stylesheet' type='text/css' href='$filename.css' id="otherStylesheets">
```
This permits the script to add additional style-sheets by, for example:
```php
$template['otherStylesheets']‑>update(array('filename'   => '/Account'));
```
If the value assigned to ‘otherStylesheets' is an array of arrays then multiple application-specific stylesheets can be defined.  Note that the file type is not included in the value of the substitution ‘filename'.  If no value is assigned for ‘otherStylesheets' by the script then the tag ‘otherStylesheets' is deleted from the header.

Next: [$template->displayEnd()](https://github.com/jcobban/Genealogy/wiki/FtTemplate::displayEnd)
