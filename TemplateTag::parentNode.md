# $tag->parentNode()

Up: [class TemplateTag](https://github.com/jcobban/Genealogy/wiki/class-TemplateTag)

This method returns the parent of the tag as an instance of TemplateTag.  Note that this is a method, not a property as it is in JavaScript.  The parentElement interface is not supported because in the Template Document Object Model (DOM) text and comments are only accessible as part of the text value returned by methods [outerHTML](https://github.com/jcobban/Genealogy/wiki/TemplateTag::outerHTML) and [innerHTML](https://github.com/jcobban/Genealogy/wiki/TemplateTag::innerHTML), not separate objects within the DOM.

Next: [$tag->getElementsByTagName($tagname)](https://github.com/jcobban/Genealogy/wiki/TemplateTag::getElementsByTagName)
