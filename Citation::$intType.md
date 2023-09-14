# Citation::$intType

Up: [class Citation](https://github.com/jcobban/Genealogy/wiki/class-Citation)

This private static array contains a translation from the value of the `'type'` field to a string description in English.  Its value is available to other classes through the method [Citation::getCitTypeText](https://github.com/jcobban/Genealogy/wiki/Citation::getCitTypeText), however it is recommended to use the I18N support:

```php
    $translate         = $template->getTranslate();
    $citText           = $translate['typeText'];
    $text              = $citText[$type];
    if (is_null($text))
        $text          = $t['invalid'] . " $type";
```

Next: [Citation::$recType](https://github.com/jcobban/Genealogy/wiki/Citation::$recType)