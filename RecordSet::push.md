# $recordSet->push($index, $record)

Up: [class RecordSet](https://github.com/jcobban/Genealogy/wiki/class-RecordSet)

Add a new index and record to the front of the `RecordSet`.

To add `$record` to the back of the `RecordSet` use `$recordSet[$index] = $record` where `$index` does not already exist.  A special case is that `$recordSet[] = $record` adds `$record` to the back of the `RecordSet` and assigns a new index.
```php
    $recordSet->push($index, $record);
```

Next: [$recordSet->insert($record)](https://github.com/jcobban/Genealogy/wiki/RecordSet::insert)
