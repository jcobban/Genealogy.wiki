Up: [class Citation](https://github.com/jcobban/Genealogy/wiki/class-Citation)

This static array contains a translation from the value of the `'type'` field to a string description in English.  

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