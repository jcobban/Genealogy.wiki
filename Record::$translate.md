# static Record::$translate

Up: [class Record](https://github.com/jcobban/Genealogy/wiki/class-Record)

This protected static attribute contains an associative array which is defined in each derived class to contain a translation from field name synonyms to actual field names.  In the base class Record it is an empty array.   It is used by static method [Record::getRealFieldName](https://github.com/jcobban/Genealogy/wiki/Record::$translate) to translate supplied field names into real field names.

Next: [static Record::$defaultOrder](https://github.com/jcobban/Genealogy/wiki/Record::$defaultOrder)
