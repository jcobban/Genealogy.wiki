# new PageSet($parms)

Up: [class CensusSet](https://github.com/jcobban/Genealogy/wiki/class-CensusSet)

The constructor for an instance of CensusSet takes one parameter: 


| parameter | description |
| --------- | ----------- |
| $parms    | identifies the database records to be associated with this instance.  This is an associative array. |

$parms may be:
* An associative array of `fieldname => value pairs` to define the subset of the	 records in the SQL table that are represented by this instance.  The	 parameters 'offset', 'limit', 'groupby',and 'order' are reserved to set the OFFSET, LIMIT, GROUP BY and ORDER BY clauses. The parameter can also be an array of instances of the class Census to be converted into a RecordSet. If this parameter is omitted, or null, the object contains every record in the table in the default order for the table.  However if the table contains a large number of records you will not be permitted to iterate over them if you have not taken the precaution of passing the 'offset' and 'limit' parameters.

Examples:
```php
$set	 = new PageSet(array('census'	=> 'CA1891',
			     'distid'	=> 89,	
		             'sdid'	=> 'A',	
			     'div'	=> '1',	
			     'sched'	=> '1'));
$pageset = new PageSet(array('sdid' => $subdistrict));  // where $subdistrict instance of SubDistrict
```

The constructor adds error messages to `$record->msg` if it is unable to complete due to bad parameters.

Next: [class Participant](https://github.com/jcobban/Genealogy/wiki/class-Participant)
