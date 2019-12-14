# $marriageSet->getSummary()

Up: [class MarriageSet](https://github.com/jcobban/Genealogy/wiki/class-MarriageSet)

Get year by year statistics for marriage registrations.
This returns an array with one record per year.each row of which is an array containing the following values:	

| index | contents |
| ----- | -------- |
| 0	| year of registrations |
| 1	| number of marriage registrations transcribed |
| 2	| number of marriage registrations linked to tree |

Example:
```php
  $marriages	    = new MarriageSet(array('domain' => 'CAON'));
  $result	    = $marriages->getSummary();
```	 
Next: [$marriageset->getStatistics()](https://github.com/jcobban/Genealogy/wiki/MarriageSet::getStatistics)

