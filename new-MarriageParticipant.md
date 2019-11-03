# new MarriageParticipant($parms)

Up: [class MarriageParticipant](https://github.com/jcobban/Genealogy/wiki/class-MarriageParticipant)

The constructor for an instance of `MarriageParticipant` takes one parameter: 

| parameter | description |
| --------- | ----------- |
| $parms    | identifies the database record to be associated with this instance.  This is an associative array. |

$parms may be:
* An associative array containing all of the fields in a record as obtained by a database SELECT.
* `array('m_regdomain' => $domain, 'm_regyear' => $year, 'm_regnum' => $number, 'm_role' => $letter)` specifies the unique identification of the record in the table that is to be used to initialize the new instance.  
* `array('m_regdomain' => $domain, 'm_regyear' => $year, 'm_originalvolume' => $volume, 'm_originalpage' => $page, 'm_originalitem' => $item, 'm_role' => $letter)` specifies the unique identification of the record in terms of its location in the original hard-copy registry that is to be used to initialize the new instance.  

Note that `$domain` may be either the unique character string identifier of an instance of [`class Domain`](https://github.com/jcobban/Genealogy/wiki/class-Domain) or else  an instance of [`class Domain`](https://github.com/jcobban/Genealogy/wiki/class-Domain)

The constructor adds error messages to `$record->msg` if it is unable to complete due to bad parameters.

Next: [$marriageParticipant->set($fieldname, $value)](https://github.com/jcobban/Genealogy/wiki/MarriageParticipant::set)
