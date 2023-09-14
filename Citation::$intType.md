# Citation::$intType

Up: [class Citation](https://github.com/jcobban/Genealogy/wiki/class-Citation)

This private static array contains a translation from the value of the `'type'` field to a string description in English.  It's value is available to other classes through the method [Citation::getCitTypeText](https://github.com/jcobban/Genealogy/wiki/Citation::getCitTypeText), however it is recommended to use the I18N support.

```php
    $citText           = Citation::$intType;
    if (array_key_exists($type, $citText))
        $text          = $citText[$type];
    else
        $text          = "Invalid $type";
```
This is superseded by a translate table in the internationalization support:

```php
    $translate         = $template->getTranslate();
    $t                 = $translate['tranTab'];
    $citText           = $translate['typeText'];
    $text              = $citText[$type];
    if (is_null($text))
        $text          = $t['invalid'] . " $type";
```

Next: [Citation::$recType](https://github.com/jcobban/Genealogy/wiki/Citation::$recType)