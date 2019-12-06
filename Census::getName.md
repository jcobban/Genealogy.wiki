# $census->getName()

Up: [class Census](https://github.com/jcobban/Genealogy/wiki/class-Census)

This method returns the descriptive name of the census from the current record.  This exists to extend [Record::getName](https://github.com/jcobban/Genealogy/wiki/Record::getName).  If there is no matching record in the database this returns `"$yyyy Census of $domainName"` where `$yyyy` and `$domainName` are defined by:
```php
$domain        = $census->getDomain();
if ($domain)
{
    $domain       = $census->getDomain();
    $domainName   = $domain->getName();

}
else
{
    $country       = new Country(array('cc' => substr($censusid, 0, 2));
    $domainName   = $country->getName();
}
$yyyy          = substr($censusid, 2);
```

Next: [$census->getCountry()](https://github.com/jcobban/Genealogy/wiki/Census::get)
