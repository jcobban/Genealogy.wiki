# new LegacyDate($value)

Up: [class LegacyDate](https://github.com/jcobban/Genealogy/wiki/class-LegacyDate)

The constructor for an instance of LegacyDate has one parameter: 

| parameter | description |
| --------- | ----------- |
| $value    | is a string value.  If the first character of the string is a space then the entire value is interpreted as an external human readable date, for which a broad range of formats are supported.  Otherwise it is interpreted as an internal date value. |

Examples:
```php
$date       = new LegacyDate(' 6 June 1944'); // external starts with space
$date       = new LegacyDate(' March 15th 44 BC');
$date       = new LegacyDate(' Ides March DCCXI AUC');
$date       = new LegacyDate(' February 22nd, 1732 OS');
$date       = new LegacyDate(' 18 Brumaire VII'); // French Republican Calendar
$date	    = new LegacyDate($record->get($dateFldName)); // create from internal representation
```

Next: [$date->getDate()](https://github.com/jcobban/Genealogy/wiki/LegacyDate::getDate)