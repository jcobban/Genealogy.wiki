# $record->postUpdate($output)

Up: [class Record](https://github.com/jcobban/Genealogy/wiki/class-Record)

Update the contents of the record based upon the contents of the `$_POST` variable.  Note that this does not update the the database until you call `$record->save`. 

| parameter | description |
| --------- | ----------- |
| $output   | If the value is `Record::XML` (which is `boolean true`) then a representation of the SQL command issued to update the database is printed on the output enclosed in an XML `<cmd>` tag. If the value is `Record::JSON` then a representation of the SQL command issued to update the database is printed on the output as a JSON object with attribute "cmd". If the value is a string then the representation of the SQL command issued to update the database is printed on the output enclosed in an XML `<$xml>` tag.  If the leading characters of the string contain spaces these are extracted and used as an indentation value before the tag and end-tag.  If there are any characters after a valid XML tag name these are extracted and presented only in the opening tag.  Otherwise no output is generated. |

Next: [$record->save($output)](https://github.com/jcobban/Genealogy/wiki/Record::save)
