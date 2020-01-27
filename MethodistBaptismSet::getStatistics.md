# $baptismSet->getStatistics()

Up: [class MethodistBaptismSet](https://github.com/jcobban/Genealogy/wiki/class-MethodistBaptismSet)

This method has no parameters.  The set of baptisms that it reports statistics for is specified by the constructor. 

Examples:
```php
$baptisms	= new MethodistBaptismSet(array('pattern' => $pattern);
$result         = $baptisms->getStatistics();
```
Returns an array each row of which is an associative array containing the following fields for each District in the set:

| key | value |
| --- | ----- |
| district | district name |
| count	   | number of transcribed baptisms in the district |
| linkcount | number baptisms linked to the family tree |
	
Next: [$baptismSet->getStatistics()](https://github.com/jcobban/Genealogy/wiki/MethodistBaptismSet::getStatistics)


