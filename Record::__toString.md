# $record->__toString()

Up: [class Record](https://github.com/jcobban/Genealogy/wiki/class-Record)

This "magic method" is implemented so that an instance of Record can be used anywhere that a string is permited.
```php
print $record;
``` 
This method returns the value of [$record->getName()](https://github.com/jcobban/Genealogy/wiki/Record::getName).

Next: [$record->isExisting()](https://github.com/jcobban/Genealogy/wiki/Record::isExisting)
