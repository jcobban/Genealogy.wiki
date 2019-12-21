# new LegacyDate($value)

Up: [class LegacyDate](https://github.com/jcobban/Genealogy/wiki/class-LegacyDate)

The constructor for an instance of `LegacyDate` has one parameter: 

| parameter | description |
| --------- | ----------- |
| $value    | is a string value.  If the value is not a single character special type flag, or it is less than the 18 characters required to represent an internal date or the value contains a space or a slash (/) then the entire value is interpreted as an external human readable date, for which a broad range of formats are supported.  Otherwise it is interpreted as an internal date value.  If you are uncertain prepend a space so it will be interpreted as an external date.  |

Examples:
```php
$date       = new LegacyDate('6 June 1944');   // external contains a space
$date       = new LegacyDate('1951');          // external less than 18 characters
$date       = new LegacyDate('1951/02/01');    // external less than 18 characters
$date       = new LegacyDate('001505191220061918'); // internal "from 15 May 1912 to 20 Jun 1918"
$date       = new LegacyDate(':00000186600000000\  estimated   as   1866'); // internal
$date       = new LegacyDate('March 15th 44 BC');
$date       = new LegacyDate('Ides March DCCXI AUC');
$date       = new LegacyDate('February 22nd, 1732 OS');
$date       = new LegacyDate('18 Brumaire VII'); // French Republican Calendar
$date	    = new LegacyDate($record->get($dateFldName)); // create from internal representation
```

Next: [$date->getDate()](https://github.com/jcobban/Genealogy/wiki/LegacyDate::getDate)