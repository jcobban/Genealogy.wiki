# $recordset->getLastSqlCmd()

Up: [class RecordSet](https://github.com/jcobban/Genealogy/wiki/class-RecordSet)

This returns a string containing the last SQL QUERY, UPDATE, and DELETE command issued by this class instance. That string is initialized by [$record->save($xml)](https://github.com/jcobban/Genealogy/wiki/Record::save).
```php
$country       = new Record(array('code' => 'CA'), 'Countries');
$country->set('name', 'British North America');
$country->save(false);
print "<p>sql='" . $country->getLastSqlCmd() . "'</p>\n";
```
This displays `sql='UPDATE Countries SET `name`='British North America' WHERE code='CA''`.

Next: [$record->__toString()](https://github.com/jcobban/Genealogy/wiki/Record::__toString)
