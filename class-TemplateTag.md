# class TemplateTag

Up: [PHP Programming Guide](https://github.com/jcobban/Genealogy/wiki/PHP-Programming-Guide)

The class TemplateTag represents a single HTML or XML tag in a template.  Note that $template‑>getDocument() returns an instance of TemplateTag which contains the entire Document Object Model of the template.  That is it is equivalent to the JavaScript document variable.

This class provides access to the following attributes of the tag:

| attribute | description |
| --------- | ----------- |
| tagName | the tag name |
| id | id attribute value.  This attribute is always defined but is an empty string if the id attribute is not specified on the tag. |
| template | the containing instance of class Template |
| attributes | associative array of attributes on the tag.  Loop through them using foreach($tag‑>attributes as $name => $value), check for existence by either isset($tag‑>attributes[$name]) or array_key_exists($name, $tag‑>attributes) and access value by $tag‑>attributes[$name]. |

These are all public because they are accessed by the class Template.
