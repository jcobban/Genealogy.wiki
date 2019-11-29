# new CensusLineSet($parms)

Up: [class CensusLineSet](https://github.com/jcobban/Genealogy/wiki/class-CensusLineSet)

The constructor for an instance of CensusLineSet takes one parameter: 


| parameter | description |
| --------- | ----------- |
| $parms    | identifies the database records to be associated with this instance.  This is an associative array. |
| $fields   | a string that specifies the set of fields to be extracted. The default is '*' which specifies all of the fields in the table.  This must be specified if $parms includes `'censusid'=> 'CAALL'`. |

$parms may be:
* An associative array of `fieldname => value pairs` to define the subset of the records in the SQL table that are represented by this instance.  The parameter 'censusid' is mandatory.  It must be either the identifier of a specific census, the special code 'CAALL' which searches all of the Canadian censuses, or an instance of [class Census](https://github.com/jcobban/Genealogy/wiki/class-Census). The parameters 'offset', 'limit', 'groupby',and 'order' are reserved to set the OFFSET, LIMIT, GROUP BY and ORDER BY clauses. The parameter can also be an array of instances of the class CensusLine to be converted into a RecordSet. If this parameter is omitted, or null, the object contains every record in the table in the default order for the table.  However if the table contains a large number of records you will not be permitted to iterate over them if you have not taken the precaution of passing the 'offset' and 'limit' parameters.

The constructor adds error messages to `$record->msg` if it is unable to complete due to bad parameters.

Next: [$lineset->getDistrict()](https://github.com/jcobban/Genealogy/wiki/CensusLineSet::getDistrict)
