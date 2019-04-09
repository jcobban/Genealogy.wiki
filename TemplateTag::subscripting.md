# $tag[$id]

Up: [class TemplateTag](https://github.com/jcobban/Genealogy/wiki/class-TemplateTag)

The class TemplateTag implements the methods of the [interface ArrayAccess](https://www.php.net/manual/en/class.arrayaccess.php) so that subscripts are used to reference instances of [class TemplateTag](https://github.com/jcobban/Genealogy/wiki/class-TemplateTag) in the Document Object Model (DOM).

| parameter | description |
| --------- | ----------- |
| $id       | a string which is used to search the DOM for a match on the id attribute |

This returns null if there is no matching tag in the DOM.

Examples:
```php
    $tag   = $template['id'];
    $template['id']->update($instructions);
```
Note that at the present time there is no support for assigning a value to a subscript reference.

Next: [Object-Oriented Access to Database Records](https://github.com/jcobban/Genealogy/wiki/Object-Oriented-Access-to-Database-Records)
