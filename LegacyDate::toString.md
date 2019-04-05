# $date‑>toString($privlim, $needon, $tranTab)

Up: [class LegacyDate](https://github.com/jcobban/Genealogy/wiki/class-LegacyDate)

This returns an external human readable version of the date as a string.  If the year portion of the date is after the privacy limit year, then this method returns "Private".  

This method takes three parameters:

| parameter | description |
| --------- | ----------- |
| $privlim  |	the latest year that may be displayed.  Dates after this year are displayed as "Private". Defaults to no privacy limit. |
| $needon   |	if true then simple dates are prefixed by 'in' or 'on' as required by language convention. For example “in 1884” versus “on 12 December 1902”. Defaults to false. |
| $trantab  | 	language-specific translate table for text.  This is an associative array in which the key is an English word used in expressing dates and the value is the translation into another language. Defaults to no translation.  The recommended way for a script to construct this translation table is from the application-specific template.  |

The template should contain:
```html
<div id="tranTab">
    <span data-key=""></span>
    <span data-key="a[fem]">a</span>
    <span data-key="a[masc]">a</span>
    <span data-key="about">about</span>
    <span data-key="AD">AD</span>
    …
    <span data-key="eventText27000">[Pronoun] received LDS Initiatory [onDate] [Location].[Citations] [Notes]</span>

</div>
```
For examples see the Personxx.html templates.  This is loaded by:
```php
$tranTabTag	            = $template['tranTab'];
if ($tranTabTag)
{
    $tranTab		    = array();
    foreach($tranTabTag->childNodes() as $span)
    {
        $key		    = $span->attributes['data-key'];
        $tranTab[$key]	    = trim($span->innerHTML());
    }
}
```

Next: [class Record](https://github.com/jcobban/Genealogy/wiki/class-Record)
