# $record->delete($xml)

Up: [class Record](https://github.com/jcobban/Genealogy/wiki/class-Record)

This method deletes the database record associated with this instance of Record if necessary.  If the record was deleted this returns 1.  If the record did not need to be deleted this returns 0.

| parameter | description |
| --------- | ----------- |
| $xml      | If this is `boolean true` then the SQL command issued to perform the delete is output contained in a &lt;cmd&gt; tag.  If the value is a string then the SQL command issued to perform the delete is output contained in a tag &lt;$xml&gt;. For example if the output is expected to be embedded in an HTML page use `$record->delete('p');` so the command is enclosed in an HTML paragraph tag.|

Next: [$record->toXml($top, $print, $options)](https://github.com/jcobban/Genealogy/wiki/Record::toXml)
