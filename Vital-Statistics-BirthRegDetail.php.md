Up: [Vital Statistics Implementation](https://github.com/jcobban/Genealogy/wiki/Vital-Statistics-Implementation)

[Source Code](https://github.com/jcobban/Genealogy/blob/master/Canada/BirthRegDetail.php)

This script is used to present a detailed view of the transcription of a single birth certificate or registration.

![Birth Registration Detail View](https://www.jamescobban.net/Images/BirthRegDetail.png)

### Navigation: 
There are four navigation buttons at the top of the page:

Clicking on "Previous" displays the registration with the next lower registration number within the current year. You may also use the keyboard shortcut Alt-P.

Clicking on "Next" displays the registration with the next higher registration number within the current year. You may also use the keyboard shortcut Alt-N.

Clicking on "Skip 5" displays the registration with registration number 5 higher than the current registration.

Clicking on "New Query" displays the Birth Registration Query dialog. You may also use the keyboard shortcut Alt-Q. 

### Identification: 
This row of the display identifies the specific registration by specifying the year of registration and the number assigned by the Ontario Registrar when the records were indexed. Not all birth registrations were assigned a registration number, so the second row of this section is used to identify the volume, page number, and item within the page from the original hard-copy registers.

### Registration: County: 
This is a selection listing all of the counties and districts in Ontario. For an existing record the county specified in that record is selected. For a new record the county specified in the existing record with the highest registration number less than the current record is selected. This is because registrations from a particular county, or district, always have contiguous registration numbers.

### Registration: Township: 
This is usually a selection list of all of the villages, towns, townships, and cities within the county that at some period had a clerk collecting registrations. If a county is not selected or if the township name is misspelled in the existing record then this is a text input field. For an existing record the township specified in that record is selected. For a new record the township specified in the existing record with the highest registration number less than the current record is selected. This is because registrations from a particular clerk generally have contiguous registration numbers. Clicking on this button performs the query. This may also be requested by pressing the Enter key while the input focus is in a text field.

### Given Name:
The given names of the the child.

### Surname:
The family name of the the child.

### Sex:
The sex of the child. This is a selection list.

### Parents Married
This indicates whether the child's parents were married, in other words whether the child is legitimate or not. This is a checkbox.

### Birth Place:
The place where the child was born. This defaults to the township.

### Birth Date:
The date of birth. It is recommended that, for consistency, this should be entered as day, month name or abbreviation, and year. Month abbreviations are expanded, as documented by the popup help balloon.

### Link:
If this registration has been cited in the family tree as documentation for a birth, then a hyperlink is provided to the family tree page for the child. Otherwise if possible a selection list of entries in the family tree that resemble this birth are displayed so you can choose one. Choosing an entry adds a citation to this birth registration onto the child's record in the family tree.

### Father:
The name of the Father of the child.

### Occupation:
The occupation of the father.

### Place of Work
The place of work or residence of the father.

### Mother:
The name of the Mother of the child.

### Occupation:
The occupation of the mother.

### Place of Work
The place of work or residence of the mother.

### Attendant
The name of the doctor or midwife who assisted with the birth.

### Marriage Place
In some registrations the place of marriage of the parents was required.

### Marriage Date
In some registrations the date of marriage of the parents was required.

### Informant: Name:
The name of the person who informed the township clerk of the birth.

### Residence:
The residence of the informant to the birth.

### Relation:
The relationship of the informant to the child.

### Remarks
This field is used to record any comments by the registrar or clerk. You may use this field to record your own comments by enclosing them in editorial square brackets.

### Image
This field is used to specify the uniform record location (URL) that displays the image of the original registration.

Clicking on Update commits the changes you have made to the database. The page also supports the keyboard short-cuts Ctrl-S and Alt-U.  If you have identified that this birth record belongs to an existing person in the family tree then the birth date from this record overrides the existing birth date, if it is not already a specific day, a citation to this registration is added to the person's birth event, and a citation is added to the person's name.

Clicking on Clear Form resets the values of some fields to their defaults. The page also supports the keyboard short-cut Alt-C.
 
Authorized contributors can modify the contents of this record


Next: [BirthRegQuery.js](https://github.com/jcobban/Genealogy/wiki/Vital-Statistics-BirthRegQuery.js)


