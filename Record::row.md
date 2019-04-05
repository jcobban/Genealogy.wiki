# $record->row

Up: [class Record](https://github.com/jcobban/Genealogy/wiki/class-Record)

This protected member is an associative array containing all of the fields of the database record identified by the field name all in lower case.   Read access to elements in this array from outside is provided by the Record::get method for which subscript access is a synonym. Write access to this array is provided by the Record::set method for which subscript access on the left-hand-side of an assignment is a synonym. This field is protected so it can only be accessed directly by derived classes.  Derived classes may define methods that permit controlled retrieval or modification of elements of this array. 

Next: [$record->changed](https://github.com/jcobban/Genealogy/wiki/Record::changedrow)
