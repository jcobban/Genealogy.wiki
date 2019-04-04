# $record->dump($label)

Up: [class Record](https://github.com/jcobban/Genealogy/wiki/class-Record)

This method checks the global $debug flag and if it is true it outputs the current contents of the $record->row object as an HTML table, with the supplied $label as identifying text.  This table contains one row for each field defined in the table, with the field names enclosed in back-quotes, for example ``name``.  If the field name is part of the unique identification of the record it is italicized, for example _name_.  If there are any extra fields defined by method set or assignment to a field using subscripts these are identified by names enclosed in apostrophes, for example `'class'`.

Next: [$record->postData()](https://github.com/jcobban/Genealogy/wiki/Record::postData)
