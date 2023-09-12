# new Domain($parms)

Up: [class Domain](https://github.com/jcobban/Genealogy/wiki/class-Domain)

The constructor for an instance of Domain takes one parameter: 

| parameter | description |
| --------- | ----------- |
| $parms    | identifies the database record to be associated with this instance.  This is an associative array. |

In this array the alternate field names may be used 

$parms may be:
* An associative array containing all of the fields in a record as obtained by a database SELECT.
* `array('domain' => string, 'language' => string)` specifies the unique keys of the record in the table that is to be used to select and initialize the new instance.  If 'domain' is omitted the default is 'CA-ON' for Ontario, Canada.  The `'language'` parameter may either be a [ISO 639-1](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) two character language code or an instance of [class Language](https://github.com/jcobban/Genealogy/wiki/class-Language). If 'language' is omitted the default is 'en' for English, so if both parameters are omitted or if the constructor is called with no parameters this creates the English entry for Ontario, Canada.
* The domain may be identified by separate country code and state/province identifiers, for example: `array('cc' => 'US', 'state' => 'AK', 'lang' => 'en')`.  The country code value may either be a two-character string or an instance of [class Country](https://github.com/jcobban/Genealogy/wiki/class-Country).  The `'language'` parameter may either be an [ISO 639-1](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) two character language code or an instance of [class Language](https://github.com/jcobban/Genealogy/wiki/class-Language). The language parameter defaults to English.

If there is no matching record in the database `$domain->isExisting()` returns false and `$domain['name']` and `$domain->getName()` return "Domain: $domaincode".

The constructor adds error messages to `$record->msg` if it is unable to complete due to bad parameters.

For example:
```php
    $domain                = new Domain();
    print $domain->getName();
    $domain                = new Domain(array('domain' => 'CANB'));
    print $domain->getName();
    $domain                = new Domain(array('domain' => 'CANB', 'lang' => 'fr');
    print $domain->getName();
    $domain                = new Domain(array('domain' => 'XXXX'));
    print $domain->getName() . ', ' . $domain->getErrors();
    $domain                = new Domain(array('domain' => '1234'));
    print $domain->getName() . ', ' . $domain->getErrors();
```
will display:
```
Ontario
New Brunswick
Nouveau Brunswick
Domain: XXXX,
Domain: 1234, Invalid domain=1234
```
In the last example '1234' is not a syntactically valid domain identifier because it contains characters other than letters of the Roman alphabet.

Next: [$domain->getName()](https://github.com/jcobban/Genealogy/wiki/Domain::getName)
