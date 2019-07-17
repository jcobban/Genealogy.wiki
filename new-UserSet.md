# new UserSet($parms)

Up: [class UserSet](https://github.com/jcobban/Genealogy/wiki/class-UserSet)

The constructor for an instance of UserSet takes one parameter: 


| parameter | description |
| --------- | ----------- |
| $parms    | identifies the database records to be associated with this instance.  This is an associative array. |

$parms is an associative array of `fieldname => value pairs` to define the subset of the records in the SQL table that are represented by this instance.  The parameters 'offset', 'limit', 'groupby',and 'order' are reserved to set the OFFSET, LIMIT, GROUP BY and ORDER BY clauses. The parameter can also be an array of instances of the class User to be converted into a RecordSet. If this parameter is omitted, or null, the object contains every record in the table in the default order for the table.  However if the table contains a large number of records you will not be permitted to iterate over them if you have not taken the precaution of passing the 'offset' and 'limit' parameters.

The fieldnames which may be specified in this associative array are as follows:

| fieldname | description |
| --------- | ----------- |
| username  | Specifies a pattern which is matched against the table of Users.  This may either be a string or an array of strings.  If an array of strings is specified then Users who match any of the patterns are included.  If the pattern starts with a caret (^) and ends with a dollar sign ($) then the pattern matches the unique username between those marks.  Otherwise the pattern matches any user whose username contains the pattern.  However if a pattern starts with an exclamation mark (!) then the unique User matching the remainder of the value is excluded from the result. |
| auth      | specifies a capability.  Only those Users who have that capability are included.  Specifically the 'pending' capability matches only those Users who have not confirmed their e-mail addresses.  Note that administrators have all capabilities except 'pending'. For example `'auth' => 'edit'` will return all Users who either have the specific authority 'edit' or are administrators. |
| email     | specifies a string which is matched against the e-mail addresses of Users. All Users whose e-mail address contains that string are included in the set.  |
| options   | specifies a number, currently limited to decimal notation, which is used as a bit-wise mask to select Users to include.  See the description of `options` in [class User](https://github.com/jcobban/Genealogy/wiki/class-User).  |
| table     | specifies the name of an SQL table.  This may either be an external table name, such as "Persons", or an internal table name, such as "tblIR". |
| recordid  | specifies a number in decimal notation, which identifies a specific record in the table identified by the parameter `table`.  Only Users who are authorized to update and access the private information in the specified record are included in the result set. |
| offset    | set the OFFSET clause    |
| limit     | set the LIMIT clause     |
| groupby   | set the GROUP BY clause  |
| order     | set the ORDER BY clause  |

The following examples show ways to obtain a UserSet:
```php
// get all users
$set	 = new UserSet();                 
// get all users except the current user
$set     = new UserSet(array('username' => '!' . $userid));
// get all users whose name contains 'sam'
$set     = new UserSet(array('username' => 'sam'));
// get all users whose name contains 'sam' but excluding the current user
$set     = new UserSet(array('username' => array('!' . $userid, 'sam')));
// get all users who are awaiting confirmation
$set     = new UserSet(array('auth' => 'pending'));
// get all users who can edit the database
$set     = new UserSet(array('auth' => 'edit'));
// get all Users who accept e-mails
$set     = new UserSet(array('options' => 1));
// get all administrators
$set     = new UserSet(array('auth' => 'all'));
// get all users who can update a specific record
$set     = new UserSet(array('table' => 'Persons', 'recordid' => 12345));
```

The constructor adds error messages to `$userset->msg` if it is unable to complete due to bad parameters.

Next: [Object-Oriented Access to Database Records](https://github.com/jcobban/Genealogy/wiki/Object-Oriented-Access-to-Database-Records)
