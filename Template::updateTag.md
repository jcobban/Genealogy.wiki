# $template->updateTag($elementid, $modifier)

Up: [class Template](https://github.com/jcobban/Genealogy/wiki/class-Template)

This method implements a much more powerful substitution facility which exploits the Document Object Model (DOM) of the HTML or XML document represented by the included files.  

This method has two parameters:

| parameter  | description |
| ---------  | ----------- |
| $elementid | a string which identifies an element in the Document Object Model (DOM) of the template by its 'id' attribute. |
| $modifier  | an object which describes how the identified element is to be modified. |

This method is exactly equivalent to:
```php
$template‑>getElementById($elementid)‑>update($modifier);
```
or its more compact equivalent:
```php
$template[$elementid]‑>update($modifier);
```
These alternatives are clearer about what the program is doing and are therefore recommended.  See the documentation for [$template‑>getElementById($elementid)](https://github.com/jcobban/Genealogy/wiki/Template::getElementById) and [$tag->update($instructions)](https://github.com/jcobban/Genealogy/wiki/TemplateTag::update) to understand what this method does.

Next: [$template->getDocument()](https://github.com/jcobban/Genealogy/wiki/Template::getDocument)
