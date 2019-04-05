# new RecordSet($tableName, $parameters, $fields)

Up: [class RecordSet](https://github.com/jcobban/Genealogy/wiki/class-RecordSet)

This constructor creates a new instance of RecordSet.   The parameters for this constructor are:

|  parameter  | description |
| ----------- | ----------- |
| $tableName  | A string containing the name of the table containing the records that are to be manipulated by this instance.  This is one of:  an internal SQL table name or one of the synonyms defined in class Record, or a comma-separated list of table names which are to be searched in a UNION, or  a table name followed by a JOIN expression in which all of the table names may be either internal names or synonyms. |
| $parameters | An associative array of fieldname => value pairs to define the subset of the	 records in the table that are represented by this instance.  The parameters 'offset', 'limit', 'groupby',and 'order' are reserved to set the OFFSET, LIMIT, GROUP BY and ORDER BY clauses.  Use '`offset`', '`limit`', '`groupby`', and '`order`' to reference fields with those names just as you would in an SQL statement. The parameter can also be an array of instances of the class implied by $tableName to be converted into a RecordSet, including an empty array, in which case the array is converted to a RecordSet. If this parameter is omitted, or null, the object contains every record in the table in the default order for the table.  However if the table contains a large number of records you will not be permitted to iterate over them if you have not taken the precaution of passing the 'offset' and 'limit' parameters. |
| $fields   | If a UNION of tables is specified then all of the tables would have to implement the exact same set of fields with at least compatible data types.  If this is not the case then this parameter is used to specify the real names of the fields that are to be included in the set.  This field is also used with a JOIN of tables as otherwise the response would contain all of the fields in all of the tables. |

If an unrecoverable problem occurs in this constructor, the constructor throws an Exception but the only situations where this would happen indicate a logic error in the application, for example a failure to establish a connection to the database server or a bug in creating the SQL statement.  Most errors are reported by adding text onto the warnings report displayed by calling the global function showtrace(), or including the insertion point $TRACE in a template, and ignoring the invalid parameter.

Examples:
```php
$smiths	        = new RecordSet('Names', array('surname' => 'Smith'));
$domains	= new RecordSet('Domains');	// all Domains
$entries	= new RecordSet('tblDM ' .
		    'JOIN tblIR AS 'Left' ON IdirLeft='Left'.Idir '.
		    'JOIN tblIR AS 'Right' ON IdirRight='Right'.Idir',
			    $parms);
$entries	= new RecordSet('Census1851,Census1861,Census1871,' . 					 'Census1881,Census1891,Census1901,' .
					 'Census1906,Census1911,Census1916,' .
					 'Census1921',
				      $parms,
		'District, SubDistrict, Division, Page, Line,' .
		'Surname, GivenNames, Age, BYear, D_Name, SD_Name,' .
		'BPlace, Occupation, IDIR, Sex ');
$list		= new RecordSet('Sources',
 				array('idst'	=> 14));
$information	= $list->getInformation();
print_r($information);
print "Query='" . $information['query'] . "'";
print "Size of list " . $list->count();
foreach($list as $key => $record)
{		// iterate over set
     ...	parms
}		// iterate over set
$count	= $list->update(array('idst'	=> 15));
$count	= $list->delete();
$empty	= new RecordSet('Sources', array());// empty set
$whole	= new RecordSet('Sources');		// whole table	
$conv	= new RecordSet('Sources',		// from array
 			array(17 => new Source(array('idsr' => 17)),	
			      18 => new Source(array('idsr' => 18)),	
 			      19 => new Source(array('idsr' => 19)));
$conv[20]	= new Source(array('idsr' => 20));	// add to set
unset($conv[18]);					// remove from set
// observe use of external synonyms for table names
$children	= new RecordSet('Children' .
	' INNER JOIN Persons ON Children.IDIR=Persons.IDIR',
				array('idmr' 	=> $idmr,
					 'order'	=> 'tblIR.BirthSD');			
```

Next: [$recordset->getInformation()](https://github.com/jcobban/Genealogy/wiki/RecordSet::getInformation)
