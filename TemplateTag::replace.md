# $tag‑>replace($match, $replace)

Up: [class TemplateTag](https://github.com/jcobban/Genealogy/wiki/class-TemplateTag)

This method assists scripts to generate language specific warning and error messages based upon information in the template.  It exists to make the code clearer as well as slightly shorter.  The PHP function [str_replace](https://www.php.net/manual/en/function.str-replace.php) suffers because of non-intuitive parameter order.  In most PHP string functions the first parameter is the string, followed by the parameters to control the function.  But in `str_replace` the parameters come first followed by the string.  This would be addressed by object-oriented strings, for example `$string->replace('match','replace')`, but unlike almost every other modern language PHP does not support this.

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
