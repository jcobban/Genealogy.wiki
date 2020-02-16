
Up: [Object-Oriented Access to Database Records](https://github.com/jcobban/Genealogy/wiki/Object-Oriented-Access-to-Database-Records)

This class is derived from [Record](https://github.com/jcobban/Genealogy/wiki/class-Record) to implement the logical interface to a record in the Source table (`'Sources'` or `'tblSR'`).  Each entry in this table contains a description of a master source document.

## Fields
This record presents the following fields:

| field name             | description             | synonyms |
| ---------------------- | ----------------------- | --------- |
| 'idsr'                 | unique numeric identifier, internal use only    | |
| 'srcname'              | unique name                  | 'name' |
| 'srctitle'             | title shown in citations     | 'title' |
| 'idst'                 | source type, see constants below | 'type' |
| 'srcauthor'            | author                       | 'author' |
| 'srcpubl'              | publisher                    | 'publ', 'publisher' |
| 'srctext'              | text                         | 'text' |
| 'psrctext'             | include text in reports      | 'printtext', 'printsourcetext' |
| 'fsrctext'             | print text first time only   | |
| 'srcnote'              | comments                     | 'note', 'notes', 'comments' |
| 'psrcnote'             | include notes in reports?    | 'printnote', 'printsourcenote' |
| 'fsrcnote'             | print notes first time only  | |
| 'srccallnum'           | call number in repository    | 'callnum' |
| 'srctag'               | tagged?                      | 'tag' |
| 'srcexclude'           | exclude from reports         | 'exclude' |
| 'idar'                 | numeric identifier of repository | |
| 'idar2'                | numeric identifier of additional repository | |
| 'enteredsd'            | date entered yyyymmdd        | |
| 'enteredd'             | date entered internal encoding | |
| 'filingref'            | user filing number           | |
| 'used'                 | does any citation reference  | |
| 'published'            | published?                   | |
| 'verified'             | verified?                    | |
| 'srcmpub'              | mpub used by Clooz           | 'mpub' |
| 'srcrollnum'           | roll number used by Clooz    | 'rollnum' |
| 'templateid'           | id to source template record | |
| 'contents'             | [field name]|field contents|[field name]|field contents ...    For example: [Master Source List Name]|Bible Record|[Bible ID]|Berdan Bible|[Media Type]|Original                     | |
| 'usestandard'          | uses standard template       | |
| 'bibliography'         | include in bibliography      | |
| 'override'             | Combine all three user override formats separated by \/\/      For example: Footnote override\/\/Subsequent Override\/\/Bibliograph Override | |
| 'overridefootnote'     | use the override paragraph for footnotes            | |
| 'overridesubsequent'   | use the override paragraph for subsequent          | |
| 'overridebibliography' | use the override paragraph for bibliography        | |


## Constants
This class defines the following constants which indicate the type of Source document:

| constant                  | description            | value |
| ------------------------- | ---------------------- | ----- |
| Source::ST_UNSPECIFIED    | unspecified            |  1 |
| Source::ST_BIBLE          | bible                  |  2 |
| Source::ST_BOOK           | book                   |  3 |
| Source::ST_CENSUS_TAX     | tax record             |  4 |
| Source::ST_CHURCH         | church record          |  5 |
| Source::ST_COURT          | court record           |  6 |
| Source::ST_INTERVIEW      | interview              |  7 |
| Source::ST_JOURNAL        | journal                |  8 |
| Source::ST_LAND           | land record            |  9 |
| Source::ST_LETTER         | letter                 | 10 |
| Source::ST_MILITARY       | military               | 11 |
| Source::ST_NEWSPAPER      | newspaper              | 12 |
| Source::ST_PERIODICAL     | periodical             | 13 |
| Source::ST_PERSONAL       | personal communication | 14 |
| Source::ST_VITAL          | vital statistics       | 15 |
| Source::ST_WEB_SITE       | web-site               | 16 |
| Source::ST_MAX            | maximum value          | 16 |	


### Table of Contents
* [new Source($parms)](https://github.com/jcobban/Genealogy/wiki/new-Source)
* [$source->getName()](https://github.com/jcobban/Genealogy/wiki/Source::getName)
* [$source->get($fieldname)](https://github.com/jcobban/Genealogy/wiki/Source::get)
* [$source->set($fieldname, $value)](https://github.com/jcobban/Genealogy/wiki/Source::set)


Next: [new Source($parms)](https://github.com/jcobban/Genealogy/wiki/new-Source)

