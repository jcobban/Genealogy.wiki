# $subdistrict->getPages()

Up: [class SubDistrict](https://github.com/jcobban/Genealogy/wiki/class-SubDistrict)

This factory method is used to obtain a [`RecordSet`](https://github.com/jcobban/Genealogy/wiki/class-RecordSet) of all of the instances of [`class Page`](https://github.com/jcobban/Genealogy/wiki/class-Page) associated with this instance of `SubDistrict`. 

```
$pages                     = $subdistrict->getPages();
foreach($pages as $pagenum => $page)
{
    ...
}
```
Next: [$subdistrict->getStatistics()](https://github.com/jcobban/Genealogy/wiki/SubDistrict::getStatistics)