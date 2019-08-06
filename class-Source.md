
Up: [Object-Oriented Access to Database Records](https://github.com/jcobban/Genealogy/wiki/Object-Oriented-Access-to-Database-Records)

This class is derived from [Record](https://github.com/jcobban/Genealogy/wiki/class-Record) to implement the logical interface to a record in the Source table (`'Sources'` or `'tblSR'`).  Each entry in this table contains a description of a master source document.

## Fields
This record presents the following fields:

| field name             | description             | synonyms |
| ---------------------- | ----------------------- | --------- |
| 'idsr'                 | unique numeric identifier    | |
| 'srcname'              | name                         | 'name' |
| 'srctitle'             | title                        | 'title' |
| 'idst'                 | source type                  | 'type' |
| 'srcauthor'            | author                       | 'author' |
| 'srcpubl'              | publisher                    | 'publ', 'publisher' |
| 'srctext'              | text                         | 'text' |
| 'psrctext'             | print text?                  | 'printtext', 'printsourcetext' |
| 'fsrctext'             | footnote text?               | |
| 'srcnote'              | notes                        | 'note' |
| 'psrcnote'             | print notes?                 | 'printnote', 'printsourcenote' |
| 'fsrcnote'             | footnote notes               | |
| 'srccallnum'           | call number in repository    | 'callnum' |
| 'srctag'               | tagged?                      | 'tag' |
| 'srcexclude'           | exclude from reports         | 'exclude' |
| 'idar'                 | numeric identifier of repository | |
| 'idar2'                | numeric identifier of additional repository | |
| 'enteredsd'            | date entered yyyymmdd        | |
| 'enteredd'             | date entered internal encoding | |
| 'filingref'            | filing ref                   | |
| 'used'                 | used?                        | |
| 'published'            | published?                   | |
| 'verified'             | verified?                    | |
| 'srcmpub'              | mpub                         | 'mpub' |
| 'srcrollnum'           | roll number                  | 'rollnum' |
| 'templateid'           | templateid                   | |
| 'contents'             | contents                     | |
| 'usestandard'          | uses standard template       | |
| 'bibliography'         | include in bibliography      | |
| 'override'             | override                     | |
| 'overridefootnote'     | override footnote            | |
| 'overridesubsequent'   | override subsequent          | |
| 'overridebibliography' | override bibliography        | |


## Constants
This class defines the following constants which indicate the type of fact or event that the Citation
documents:

| constant                  | description           | value |
| ------------------------- | --------------------- | ----- |
| Source::ST_UNSPECIFIED    | unspecified           | 1 |
| Source::ST_BIBLE          | bible                 | 2 |
| Source::ST_BOOK           | book                  | 3 |
| Source::ST_CENSUS_TAX     | tax record            | 4 |
| Source::ST_CHURCH         | church record         | 5 |
| Source::ST_COURT          | court record          | 6 |
| Source::ST_INTERVIEW      | interview             | 7 |
| Source::ST_JOURNAL        | journal               | 8 |
| Source::ST_LAND           | land record           | 9 |
| Source::ST_LETTER         | letter                | 10 |
| Source::ST_MILITARY       | military              | 11 |
| Source::ST_NEWSPAPER      | newspaper             | 12 |
| Source::ST_PERIODICAL     | periodical            | 13 |
| Source::ST_PERSONAL       | personal communication | 14 |
| Source::ST_VITAL          | vital statistics      | 15 |
| Source::ST_WEB_SITE       | web-site              | 16 |
| Source::ST_MAX            | maximum value         | 16 |	


### Table of Contents
* [new Source($parms)](https://github.com/jcobban/Genealogy/wiki/new-Source)
* [$source->get($fieldname)](https://github.com/jcobban/Genealogy/wiki/Source::get)
* [$source->set($fieldname, $value)](https://github.com/jcobban/Genealogy/wiki/Source::set)


Next: [new Source($parms)](https://github.com/jcobban/Genealogy/wiki/new-Source)

