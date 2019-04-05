# foreach($record as $fieldname => $value)

Up: [class Record](https://github.com/jcobban/Genealogy/wiki/class-Record)

This class supports iterating over the contents of the contents of the object using foreach.  This is primarily useful for debugging code and to support passing an instance of Record to method [$template->setFields](ttps://github.com/jcobban/Genealogy/wiki/Template::setFields).  It is recommended to use `$record->dump('label')` which generates an HTML table to the trace if debugging is enabled.  Note that this iteration includes both the fields from the database record as well as temporary fields added by `$record→set` or `$record[$fieldName]` on the left hand side of an assignment.

Next: [$record[$name]](https://github.com/jcobban/Genealogy/wiki/Record::subscripting)
