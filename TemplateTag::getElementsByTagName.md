# $tag->getElementsByTagName($tagname)

Up: [class TemplateTag](https://github.com/jcobban/Genealogy/wiki/class-TemplateTag)

This method searches the children of the current tag and returns an array of tags for which the tag name matches the parameter, ignoring case.  For example:
```php
$h1s	= $template->getDocument()->getElementsByTagName('h1');
```
returns an array containing all of the &lt;h1&gt; tags in the document.

Next: [Object-Oriented Access to Database Records](https://github.com/jcobban/Genealogy/wiki/Object-Oriented-Access-to-Database-Records)
