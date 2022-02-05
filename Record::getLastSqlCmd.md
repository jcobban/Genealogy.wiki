# $record->getLastSqlCmd()

Up: [class Record](https://github.com/jcobban/Genealogy/wiki/class-Record)

This returns a string containing the last SQL INSERT or UPDATE command issued by this class instance. That string is initialized by [$record->save($xml)](https://github.com/jcobban/Genealogy/wiki/Record::save).  If the last save request did not require the database to be altered then this returns an empty string.
```php
$country       = new Record(array('code' => 'CA'), 'Countries');
$country->set('name', 'British North America');
$country->save(false);
print "<p>sql='" . $country->getLastSqlCmd() . "'</p>\n";
$country->save(false);
print "<p>sql='" . $country->getLastSqlCmd() . "'</p>\n";
```
This displays: 
```
sql='UPDATE Countries SET `name`='British North America' WHERE code='CA''
sql=''
```

Next: [$record->__toString()](https://github.com/jcobban/Genealogy/wiki/Record::__toString)
