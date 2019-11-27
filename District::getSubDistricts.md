# $district->getSubDistricts()

Up: [class District](https://github.com/jcobban/Genealogy/wiki/class-District)

This factory method is used to obtain a [`RecordSet`](https://github.com/jcobban/Genealogy/wiki/class-RecordSet) of all of the instances of [`SubDistrict`](https://github.com/jcobban/Genealogy/wiki/class-SubDistrict) that are defined under this District.

This returns a `RecordSet` containing instances of [class SubDistrict](https://github.com/jcobban/Genealogy/wiki/class-SubDistrict) which are defined under this instance of District.  That is they have the same census identifier and district identifier as this District.  

```
$subDistricts              = $district->getSubDistricts();
foreach($subDistricts as $subDistrict)
{
    ...
}
```
Next: [$district->getPrevStatistics()](https://github.com/jcobban/Genealogy/wiki/District::getStatistics)