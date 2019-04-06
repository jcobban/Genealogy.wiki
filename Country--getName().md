# $country->getName($lang)

Up: [class Country](https://github.com/jcobban/Genealogy/wiki/class-Country)

The getName method takes one parameter: 

| parameter | description |
| --------- | ----------- |:%
| $lang     | The 2-character ISO language code. The default is 'en' |

For example:
```php
$country        = new Country(array('code' => 'US'));
print $country->getName();     // prints "United States of America"
print $country->getName('fr');     // prints "États Unies de l'Ameriquee"
print $country->getName('es');     // prints "Estados Unidos del America"
print $country->getName('de');     // prints "Vereinigte Staaten von Amerika "


The constructor throws an exception or adds error messages to `$record->msg` if it is unable to complete due to bad parameters.

Next: [$country->getName()](https://github.com/jcobban/Genealogy/wiki/Death::getName)

Next: [class Next](https://github.com/jcobban/Genealogy/wiki/class-Next)
