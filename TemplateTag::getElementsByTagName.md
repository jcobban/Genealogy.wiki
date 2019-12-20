# $tag->getElementsByTagName($tagname)

Up: [class TemplateTag](https://github.com/jcobban/Genealogy/wiki/class-TemplateTag)

This method searches the children of the current tag and returns an array of instances of `class TemplateTag` for which the tag name matches the parameter, ignoring case.  For example:
```php
$h1s	= $template->getDocument()->getElementsByTagName('h1');
```
returns an array containing all of the `<h1>` tags in the document.

Next: [$tag[$key]](https://github.com/jcobban/Genealogy/wiki/TemplateTag::subscripting)
