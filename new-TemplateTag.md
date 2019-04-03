# $tag	= new TemplateTag($template, $start, $inTemplate)

Up: [class TemplateTag](https://github.com/jcobban/Genealogy/wiki/class-TemplateTag)

This creates an instance of TemplateTag.  It takes the following parameters:

| parameter | description |
| --------- | ----------- |
| $template | containing instance of Template |
| $start    | starting offset in $template->page.  This is currently assumed to be the offset of a less-than sign. |
| $inTemplate | true if parsing inside an HTML5  &lt;template&gt; tag, which implies that tags with id attributes are not to be added to the table used to implement $template->getElementById. |

Next: [$tag->printTag()](https://github.com/jcobban/Genealogy/wiki/TemplateTag::printTag)
