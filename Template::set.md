# $template->set($marker, $value, $doSubs)

Up: [class Template](https://github.com/jcobban/Genealogy/wiki/class-Template)

This specifies the text that is to be substituted for the specified marker.   The case of the label in the insertion point must match the case of the parameter to method set.  For example $template->set('DATE', 'Sunday, 22 Oct 2017') replaces each occurrence of '$DATE' with 'Sunday, 22 Oct 2017' in the generated page but does not match '$date' or '$Date'.  It is recommended that the insertion points identified by method $template‑>set be all in upper case, while those identified by method $template‑>updateTag or $tag‑>update have identifiers with lower or mixed case.  There can be multiple occurrences of a particular marker within the template.   No warning is generated if a value provided by method set does not match any marker in the template, however a warning is generated if a marker is encountered in the template which does not correspond to a call to set and $template‑>debug is set to true.

This method has three parameters:

| parameter | description |
| --------- | ----------- |
| $marker | the name of the insertion point.  Note that this must match exactly as to case with the point defined in the template. |
| $value | a string containing the text to insert in place of the marker. |
| $doSubs | this is an optional parameter.  Normally the text $value is inserted unaltered.  However if you know that the text contains insertion points set this to true to request that those insertion points be resolved to previously defined values.  In particular if you obtain a portion of the template from an instance of TemplateTag, which is likely to contain insertions, request that the substitutions are done before the value is saved. |

For example:
```php
$text	= $tag->innerHTML();
$template->set('NAME', $text, true);
```
The substitutions are done at the time of the call, therefore ensure that all of the insertions used by the string are defined by calls to $template->set that precede this call.  This option also checks to see if any of the tag specific updates defined by $template‑>updateTag apply to the text $value, applies those changes as well, and removes the tag update so it is not applied to the main body of the template.  For example:
```php
$text	= $tag->innerHTML();
$template->updateTag('tagToDelete', null);
$template->set('NAME', $text, true);
```
will delete an element with id=”tagToDelete” from the text before assigning it to the substitution “NAME”.

Next: [$template->setFields($array)](https://github.com/jcobban/Genealogy/wiki/Template::setFields)