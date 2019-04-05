# new Birth($parms)

Up: [class Birth](https://github.com/jcobban/Genealogy/wiki/class-Birth)

The constructor for an instance of Birth takes one parameter: 

| parameter | description |
| --------- | ----------- |
| $parms    | identifies the database record to be associated with this instance.  This is an associative array. |

$parms may be:
* An associative array containing all of the fields in a record as obtained by a database SELECT.

The constructor throws an exception or adds error messages to `$record->msg` if it is unable to complete due to bad parameters.

Next: [class BirthSet](https://github.com/jcobban/Genealogy/wiki/class-BirthSet)


