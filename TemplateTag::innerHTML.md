# $tag->innerHTML()	

Up: [class TemplateTag](https://github.com/jcobban/Genealogy/wiki/class-TemplateTag)

Returns a string containing only the text between the opening and closing tags.  Note the capitalization of the method name which matches the equivalent attribute in JavaScript.

```PHP
    $inner          = $tag->innerHTML();        // the contents within the opening and closing tags
    $inner          = $tag->innerHTML;          // equivalent
    $tag->innerHTML("<b>something else</b>)";   // replaces the contents
    $tag->innerHTML = "<b>something else</b>";  // equivalent
```

Next: [$tag->addChild($atag)](https://github.com/jcobban/Genealogy/wiki/TemplateTag::addChild)
