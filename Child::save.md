#$child->save($xml)

Up: [class Child](https://github.com/jcobban/Genealogy/wiki/class-Child)

This method updates the record contents in the database server.  If previously detected errors have been accumulated in `$this‑>msg` this method suppresses the update, generates a warning that includes the text of the messages to explain why the record was not updated, and returns 0.  If `$child‑>isExisting()` is false this inserts a new record into the table.  The value of the primary key is not passed in the INSERT if it is an auto-increment field, whose value will be determined by the database server.  If `$record->isExisting()` is true  the existing database record  is updated.  If the record was inserted or there were updates that needed to be applied to the database this method returns 1, otherwise it returns 0.  This method extends the base implementation by suppressing the update if the IDIR field has not been initialized.

| parameter | description |
| --------- | ----------- |
| $xml      | If the value is `boolean true` then a representation of the SQL command issued to update the database is printed on the output enclosed in an XML `<cmd>` tag.  If the value is a string then the representation of the SQL command issued to update the database is printed on the output enclosed in an XML `<$xml>` tag.  For example if the text is to be displayed as part of a web page then you may set this parameter to ‘p'. Otherwise no output is generated. |

Next: [$child->getPerson()](https://github.com/jcobban/Genealogy/wiki/Child::getPerson)

