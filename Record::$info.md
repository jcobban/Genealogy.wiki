# static Record::$info

Up: [class Record](https://github.com/jcobban/Genealogy/wiki/class-Record)

This protected static attribute contains an associative array which is re-defined in each derived class to contain the description of the table as it is used by the class Record. The contents of this attribute for each derived class are returned by `$record->getInfo()` and the contents for any table can be obtained by `Record::getInformation($tableName)`.

Next: [static Record::$initRow](https://github.com/jcobban/Genealogy/wiki/Record::$initRow)

