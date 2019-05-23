# $template->getDocument()

Up: [class Template](https://github.com/jcobban/Genealogy/wiki/class-Template)

This method is used to obtain the instance of [\Templating\TemplateTag]((https://github.com/jcobban/Genealogy/wiki/class-TemplateTag)) that is the top of the Document Object Model.  From there you can use methods of the `\Templating\TemplateTag` class to traverse the DOM and perform actions on the individual tags.  It is roughly equivalent to the Javascript document object. For example:
```php
$warn		.= $template‑>getDocument()‑>show();
```
Adds a description of the contents of the Document Object Model (DOM) to the diagnostic messages;

Next: [$template->compile()](https://github.com/jcobban/Genealogy/wiki/Template::compile)
