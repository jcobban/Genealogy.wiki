# $tag‑>replace($match, $replace)

Up: [class TemplateTag](https://github.com/jcobban/Genealogy/wiki/class-TemplateTag)

This method assists scripts to generate language specific warning and error messages based upon information in the template.

Parameters:
| parameter | contents |
| --------- | -------- |
| $match    | This identifies the token[s] in the template identified by `'$xxxxx'` whose values are to be replaced.  If there is only one substitution this is a string.  If there is more than one substitution this is an array of strings.  Each value is the complete string that is to be replaced.  For example if you intend to replace `'$value'` then this should be `'$value'`. |
| $replace  | This provides the value[s] to replace the tokens identified by `$match`.  If `$match` is an array then `$replace` must be an array with the same number of entries. |

For example:

```php
    $msg     .= $template[$id]->replace('$value',$value);
```
is equivalent to:
```php
    $text    = $template[$id]->innerHTML;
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
So you could customize an invalid CensusID message by:
```php
    $msg       .= $template['invalidCensusId']->replace('$value',$censusvalue);
```

Next: [TemplateTag::addChild($atag)](https://github.com/jcobban/Genealogy/wiki/TemplateTag::addChild)
