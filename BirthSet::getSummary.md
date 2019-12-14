# $birthSet->getSummary()

Up: [class BirthSet](https://github.com/jcobban/Genealogy/wiki/class-MarriageSet)

Get year by year statistics for birth registrations.
This returns an array with one record per year.each row of which is an array containing the following values:	

| index | contents |
| ----- | -------- |
| 0	| year of registrations |
| 1	| number of birth registrations transcribed |
| 2	| number of birth registrations linked to tree |

Example:
```php
  $births	    = new BirthSet(array('domain' => 'CAON'));
  $result	    = $births->getSummary();
```	 
Next: [$birthset->getStatistics()](https://github.com/jcobban/Genealogy/wiki/BirthSet::getStatistics)


