# $template‑>fmtMessage($id, $matches, $replace)

Up: [class FtTemplate](https://github.com/jcobban/Genealogy/wiki/class-FtTemplate)

This method assists scripts to generate language specific warning and error messages based upon information in the template.

Parameters:
| parameter | contents |
| --------- | -------- |
| $id       | this identifies an element in the Template which contains the text or HTML which is to be used as the basis for the message.  This may be a `<template>` or a `<div>` or `<span>` whose style hides it from presentation. |
| $matches  | This identifies the token[s] in the template identified by `$id` whose values are to be replaced.  If there is only one substitution this is a string.  If there is more than one substitution this is an array of strings.  Each value is the complete string that is to be replaced.  For example if you intend to replace `'$value'` then this should be `'$value'`. |
| $replace  | This provides the value[s] to replace the tokens identified by `$matches`.  If `$matches` is an array then `$values` must be an array with the same number of entries. ]

For example:

```php
    $msg     = $template->fmtMessage('id','$value',$value);
```
is equivalent to:
```php
    $text    = $template->getElementById($id)->innerHTML();
    $msg     .= str_replace('$value',
                            $value,
                            $text);
```
An example of message templates is:
```html
  <div class="hidden" id="templates">
      <span id="CensusMissing">
          Census identifier not specified. 
      </span>
      <span id="invalidCensusId">
          Invalid value of CensusID='$value'. 
      </span>
``` 

Next: [FtTemplate::validateLang($value)](https://github.com/jcobban/Genealogy/wiki/FtTemplate::validateLang)
