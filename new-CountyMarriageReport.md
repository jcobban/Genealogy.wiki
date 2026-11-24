# new CountyMarriageReport($parms)

Up: [class CountyMarriageReport](https://github.com/jcobban/Genealogy/wiki/class-CountyMarriageReport)

The constructor for an instance of CountyMarriageReport takes one parameter: 

| parameter | description |
| --------- | ----------- |
| $parms    | identifies the database record to be associated with this instance.  This is an associative array. |

$parms may be:
* An associative array containing all of the fields in a record as obtained by a database SELECT.
* `array('domain' => $domain, 'volume' => $volume, 'reportno' => $reportno)` specifies the unique identification of the record in the table that is to be used to initialize the new instance or the identification of a new record to be created. 

Note that `$domain` may be either the unique character string identifier of an instance of [`class Domain`](https://github.com/jcobban/Genealogy/wiki/class-Domain) or else an instance of [`class Domain`](https://github.com/jcobban/Genealogy/wiki/class-Domain)

The constructor adds error messages to `$record->msg` if it is unable to complete due to bad parameters.

```php
    $report              = new CountyMarriageReport(array('domain' => 'CACW', 'volume' => 36, 'reportno' => 109));

```

Next: [$countyMarriageReport->getName()](https://github.com/jcobban/Genealogy/wiki/CountyMarriageReport::getName)
