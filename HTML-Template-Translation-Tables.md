Up: [Home](https://github.com/jcobban/Genealogy/wiki/)

Support for Internationalization requires the ability to translate words and phrases into the language of the client.  Translation tables which are common to the entire application are contained in templates named "Trantab_ll_.html" where "_ll_" is an [IETF BCP 47 language tag](https://en.wikipedia.org/wiki/IETF_language_tag).  For example the template "Trantabde.html" contains common translations for German.  Translation tables which are specific to a page are contained within the templates for that page. 

Each of these translation tables is available to application code as if it was an array.

Simple tables, which are indexed numerically, are used for functions such as translating a numeric month number into the name in the target language.  For example:
```
    <div id="LMonths">
      <span></span>         <!--  0 -->
      <span>Januar</span>   <!--  1 -->
      <span>Februar</span>
      <span>Marz</span>
      <span>April</span>
      <span>Mai</span>
      <span>Juni</span>
      <span>Juli</span>
      <span>August</span>
      <span>September</span>
      <span>Oktober</span>
      <span>November</span>
      <span>Dezember</span>
    </div> <!-- id="LMonths" -->
```

Can be used as follows:

```
    $lmonths        = $trantab['LMonths'];
    $july           = $lmonths[7];
```

Next: [Help Page Guide](https://github.com/jcobban/Genealogy/wiki/Help-Page-Guide)