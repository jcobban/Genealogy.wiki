# $record->selected

Up: [class Record](https://github.com/jcobban/Genealogy/wiki/class-Record)

This public attribute is a `boolean` which controls the value returned from requesting the value of the simulated field `'selected'` which is typically used in expansions of `<option>` tags within a `<select>`.  If this attribute is true then `$record->get('selected')` and `$record['selected']` return `'selected="selected"'` otherwise it returns an empty string.

For example:
```PHP
$sources                         = new RecordSet('Sources');
$sources[$idsr]->selected        = true;
$template['option$idsr']->update($sources);
```
where the template contains:
```HTML
<select id='IDSR'>
    <option id='option$idsr' value='$idsr'>$srcname</option>
</select>
```
Expands to a `<select>` with one `<option>` for each record in the table 'Sources' with the `<option>` matching `$idsr` selected.

Next: [$record->row](https://github.com/jcobban/Genealogy/wiki/Record::row)
