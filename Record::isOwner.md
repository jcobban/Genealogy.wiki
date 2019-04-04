# $record->isOwner()

Up: [class Record](https://github.com/jcobban/Genealogy/wiki/class-Record)

This method returns true if the current user is authorized to see private information from the record or to update it, otherwise it returns false.
```php
	$person	                = new Person(array('idir' => $idir));
	if (!$person->isOwner())
	    $msg	.= "User not authorized to update individual $idir. ";
```

Next: [$record->addOwner()](https://github.com/jcobban/Genealogy/wiki/Record::addOwner)
