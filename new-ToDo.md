# new ToDo($parms)

Up: [class ToDo](https://github.com/jcobban/Genealogy/wiki/class-ToDo)

The constructor for an instance of ToDo takes one parameter: 

| parameter | description |
| --------- | ----------- |
| $parms    | identifies the database record to be associated with this instance.  This is an associative array. |

$parms may be:
* An associative array containing all of the fields in a record as obtained by a database SELECT.
* `array('idtd' => integer)` specifies the unique numeric key of the record in the table that is to be used to initialize the new instance.  
* `array('todoname' => string)` specifies the unique name of the record in the table that is to be used to initialize the new instance.  


The constructor adds error messages to `$record->msg` if it is unable to complete due to bad parameters.

Next: [$todo->getName()](https://github.com/jcobban/Genealogy/wiki/ToDo::getName)
