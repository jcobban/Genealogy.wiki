# $countyMarriage->getName($options)

Up: [class CountyMarriage](https://github.com/jcobban/Genealogy/wiki/class-CountyMarriage)

This method returns the descriptive name of the `CountyMarriage`.  This exists to extend [Record::getName](https://github.com/jcobban/Genealogy/wiki/Record::getName).

If a parameter is specified it is ignored.

The return value is a string containing the contents of the `'m_regdomain','m_volume','m_reportno','m_itemno','m_role'` fields.

For example:
```php
    $marriage           = new CountyMarriage(array('regdomain' => 'CAON',
                                                   'volume' => 36,
                                                   'reportno' => 109,
                                                   'itemno' => 3,
                                                   'role' => 'G')));
    print $marriage->getName() . "\n";
```
when used with the sample application database displays:

```
: 'm_regdomain'=CAON,'m_volume'=36,'m_reportno'=109,'m_itemno'=3,'m_role'=G
```

Next: [$CountyMarriage->get($fieldname)](https://github.com/jcobban/Genealogy/wiki/CountyMarriage::get)
