# Record::slog($cmd, $parms, $key, $before, $after)

Up: [class Record](https://github.com/jcobban/Genealogy/wiki/class-Record)

This static method adds a record to table SqlLog which records information about a change made to the database.  These records contain a before and after image of the record they can be used either to apply changes to another copy of the system, or to back-out changes.  For changes made to a single record the method [$record->log](https://github.com/jcobban/Genealogy/wiki/Record::log) should be used, but this method can be used to record changes that apply to multiple records, such as those made by $recordSet->update or $recordSet->delete.

| parameter | description |
| --------- | ----------- |
| $cmd      | The SQL command issued to update the database as passed to either PDO::prepare or PDO::query. |
| $parms    | This contains an array of substitution values as passed to PDO::execute. It is null if PDO::query is used |
| $key      | Where the record has a unique integer key this reflects the key value.  The methods $recordSet->update and $recordSet->delete put the count of the number of records changed in this field. |
| $before   | a string containing a JSON representation of the record contents before applying the change. |
| $after    | a string containing a JSON representation of the record contents after applying the command. |


Next: [Record::getRealFieldName($fldname)](https://github.com/jcobban/Genealogy/wiki/Record::getRealFieldName)