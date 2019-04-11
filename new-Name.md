# new Name($parms)

Up: [class Name](https://github.com/jcobban/Genealogy/wiki/class-Name)

The constructor for an instance of Name takes one parameter: 

| parameter | description |
| --------- | ----------- |
| $parms    | identifies the database record to be associated with this instance.  This is an associative array. |

$parms may be:
* An associative array containing all of the fields in a record as obtained by a database SELECT.
* `array('idnx' => integer)` specifies the unique numeric key of the record in the table that is to be used to initialize the new instance.  


The constructor adds error messages to `$record->msg` if it is unable to complete due to bad parameters.

Next: [$name->getName()](https://github.com/jcobban/Genealogy/wiki/Name::getName)
