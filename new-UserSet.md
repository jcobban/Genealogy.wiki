# new UserSet($parms)

Up: [class UserSet](https://github.com/jcobban/Genealogy/wiki/class-UserSet)

The constructor for an instance of UserSet takes one parameter: 


| parameter | description |
| --------- | ----------- |
| $parms    | identifies the database records to be associated with this instance.  This is an associative array. |

$parms may be:
* An associative array of `fieldname => value pairs` to define the subset of the records in the SQL table that are represented by this instance.  The parameters 'offset', 'limit', 'groupby',and 'order' are reserved to set the OFFSET, LIMIT, GROUP BY and ORDER BY clauses. The parameter can also be an array of instances of the class Census to be converted into a RecordSet. If this parameter is omitted, or null, the object contains every record in the table in the default order for the table.  However if the table contains a large number of records you will not be permitted to iterate over them if you have not taken the precaution of passing the 'offset' and 'limit' parameters.

The following examples show to ways to obtain a UserSet:
```php
// get all users
$set	 = new UserSet();                 
// get all users except the current user
$set     = new UserSet(array('username' => '!' . $userid);
// get all users whose name contains 'sam'
$set     = new UserSet(array('username' => 'sam');
// get all users whose name contains 'sam' but excluding the current user
$set     = new UserSet(array('username' => array('!' . $userid, 'sam'));
// get all users who are awaiting confirmation
$set     = new UserSet(array('auth' => 'pending');
// get all administrators
$set     = new UserSet(array('auth' => 'all');
```

The constructor adds error messages to `$record->msg` if it is unable to complete due to bad parameters.

Next: [Object-Oriented Access to Database Records](https://github.com/jcobban/Genealogy/wiki/Object-Oriented-Access-to-Database-Records)
