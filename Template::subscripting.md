# $template[$id]

Up: [class Template](https://github.com/jcobban/Genealogy/wiki/class-Template)

The class Template implements the methods of the [interface ArrayAccess](https://www.php.net/manual/en/class.arrayaccess.php) so that subscripts are used to reference instances of [class TemplateTag](https://github.com/jcobban/Genealogy/wiki/class-TemplateTag) in the Document Object Model (DOM).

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

Next: [$record->$template->switchCase($prefix, $value)](https://github.com/jcobban/Genealogy/wiki/Record::switchCase)
