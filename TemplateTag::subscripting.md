# $tag[$key]

Up: [class TemplateTag](https://github.com/jcobban/Genealogy/wiki/class-TemplateTag)

The class TemplateTag implements the methods of the [interface ArrayAccess](https://www.php.net/manual/en/class.arrayaccess.php) so that subscripts are used to reference string values which correspond either to values of the attribute 'data-key' or to the position of a child tag under the current tag.

| parameter | description |
| --------- | ----------- |
| $key      | a string which is used to search the children of this tag for a match on either the data-key attribute or the position under this tag |

For example the shared translate template 'TranTabfr.html', which contains translations to French, contains the following tables, among others:

```html
    <div id="LMonths">
      <span></span>
      <span>Janvier</span>
      <span>Fevrier</span>
      <span>Mars</span>
      <span>Avril</span>
      <span>Mai</span>
      <span>Juin</span>
      <span>Juillet</span>
      <span>Août</span>
      <span>Septembre</span>
      <span>Octobre</span>
      <span>Novembre</span>
      <span>Decembre</span>
    </div>
    <!-- general I18N translate table -->
    <div id="tranTab" class="hidden">
      <span data-key=""></span>
      <span data-key="a[fem]">a</span>
      <span data-key="a[masc]">a</span>
      <span data-key="about">environ</span>
      <span data-key="AD">ap. J.-C.</span>
      <span data-key="adopted">adopté</span>
 ...
      <span data-key='eventText27000'>[Pronoun] a reçu l'Initiatory LDS [onDate] [Location].[Citations] [Notes]</span>
    </div>
```
Given that `$template` is an instance of `class FtTemplate` which includes internationalization support:
```php
    $translate          = $template->getTranslate();
    $lmonths            = $translate['LMonths']; // get a translation table
    $april              = $lmonths[4];           // is 'Avril'
    $tranTab            = $translate['tranTab']; // get a translation table
    $after              = $tranTab['after'];     // is 'apres'
    $tranTab['never']   = 'jamais';              // you may update the table locally
```

Next: [Object-Oriented Access to Database Records](https://github.com/jcobban/Genealogy/wiki/Object-Oriented-Access-to-Database-Records)
