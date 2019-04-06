# $recordSet->getSurnameChk($value)

Up: [class RecordSet](https://github.com/jcobban/Genealogy/wiki/class-RecordSet)

This is a shared utility method which generates the complicated expression for performing a loose comparison of a surname.  Among other tests: if the record for the specified surname in the Surnames table has a regular expression specified, then this regular expression is used, otherwise the SQL SOUNDEX function is used for the loose comparison.  

This method can only be called for an object which contains fields named 'Surname' and 'SoundsLike', that is for the [Persons](https://github.com/jcobban/Genealogy/wiki/RecordSet::class-PersonSet), [Surnames](https://github.com/jcobban/Genealogy/wiki/RecordSet::class-SurnameSet), and [Names](https://github.com/jcobban/Genealogy/wiki/RecordSet::class-NameSet) tables.  It can be called from the getWhere method of a class-specific extension of RecordSet.

The parameters for this method are:

| parameter | description |
| --------- | ----------- |
| $value    | The string value used for the comparison. | 

Next: [$recordset->rewind()](https://github.com/jcobban/Genealogy/wiki/RecordSet::rewind)
