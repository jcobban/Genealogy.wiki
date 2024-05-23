# $person->getFamilies()

Up: [class Person](https://github.com/jcobban/Genealogy/wiki/class-Person)

This factory method is used to obtain a [`RecordSet`](https://github.com/jcobban/Genealogy/wiki/class-RecordSet) of all of the instances of `Family` in which this instance of `Person` is a spouse.

This returns an empty `RecordSet` if this `Person` is not a spouse in any `Family`.  Otherwise it returns a `RecordSet` containing instances of [class Family](https://github.com/jcobban/Genealogy/wiki/class-Event) which are identified either by the numeric `'IDMR'` value identifying the corresponding record in table `tblMR` (or `Families`).

For example:

```
$families                  = $person->getFamilies();
$numFamilies	           = count($families);
foreach($families as $idmr => $family)
{
    ...
}
```
Next: [$person->getParents()](https://github.com/jcobban/Genealogy/wiki/Person::getParents)