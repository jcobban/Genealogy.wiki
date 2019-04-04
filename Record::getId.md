# $record->getId()

Up: [class Record](https://github.com/jcobban/Genealogy/wiki/class-Record)

This method returns the value of the unique identifier of the record within its table, if it has one.  This method returns null if the table in question does not have a unique identifier field, or if the record does not have an assigned unique identifier value yet, for example the record has not yet been inserted into the database and consequently the unique identifier is not yet assigned by the SQL server.  The reason for returning null is added to the global $warn variable so it will be displayed by global function showTrace().

Next: [$record->getName($options)](https://github.com/jcobban/Genealogy/wiki/Record::getName)
