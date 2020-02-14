Up: [Vital Statistics Implementation](https://github.com/jcobban/Genealogy/wiki/Vital-Statistics-Implementation)

[Source Code](https://github.com/jcobban/Genealogy/blob/master/Canada/CountiesEdit.php)

This script presents a list of the counties defined within a state or province for the purpose of administering vital statistics registration.

![Counties Edit Dialog](https://www.jamescobban.net/Images/CountiesEdit.png)

This page presents a list of all of the counties in a state or province
and permits adding, deleting, and modifying the descriptions of counties.

For each county there is a row in the table containing:
* A three-character mnemonic code used by other tables to identify a county.  This field is read-only except on a line for adding a new county.
* The full name of the county.
* The year the county came into existence as an administrative entity.  For Ontario this is almost always 1852.  Prior to that some counties existed on the map, but had no administrative organization.
* The year the county ceased to operate as an administrative entity.  For example Carleton county ceased to exist when it was subsumed into the City of Ottawa.
* A `Delete` button to delete the county. Note that clicking on this button marks the county for deletion and hides the row. You must click on the `Update Database` button to apply the changes.
* A `Townships` button to open the [dialog for editing the list of lower level administrative units within the county](https://github.com/jcobban/Genealogy/wiki/Vital-Statistics-TownshipsEdit.php), such as towns and townships.  
* A `Location` button to open a [dialog for creating or modifying](https://github.com/jcobban/Genealogy/wiki/FamilyTree-Location.php) the instance of [class Location](https://github.com/jcobban/Genealogy/wiki/class-Location) which described the county.

At the bottom of the page there are two buttons:

* The `Update Database` button applies the changes you have entered on this page into the database.  Note that pressing the Enter key while editing any input field also performs this function.  
* The `Add New County` button adds a new row at the bottom of the table, permitting you to add a county. 

Observe that the only way to change the three-character code identifying a county is to add a new county and then delete the old county.

Next: [CountriesEdit.js](https://github.com/jcobban/Genealogy/wiki/Vital-Statistics-CountriesEdit.js)


