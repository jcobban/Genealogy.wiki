# new BirthSet($parms)

Up: [class BirthSet](https://github.com/jcobban/Genealogy/wiki/class-BirthSet)

The constructor for an instance of BirthSet takes one parameter: 

| parameter | description |
| --------- | ----------- |
| $parms    | identifies the database records to be associated with this instance.  This is an associative array. |

$parms may be:
* An associative array of `fieldname => value pairs` to define the subset of the	 records in the SQL table that are represented by this instance.  The	 parameters 'offset', 'limit', 'groupby',and 'order' are reserved to set the OFFSET, LIMIT, GROUP BY and ORDER BY clauses. The parameter can also be an array of instances of the class Birth to be converted into a RecordSet. If this parameter is omitted, or null, the object contains every record in the table in the default order for the table.  However if the table contains a large number of records you will not be permitted to iterate over them if you have not taken the precaution of passing the 'offset' and 'limit' parameters.

The constructor throws an exception or adds error messages to `$record->msg` if it is unable to complete due to bad parameters.

Next: [$birthSet->getSummary()](https://github.com/jcobban/Genealogy/wiki/BirthSet::getSummary)

