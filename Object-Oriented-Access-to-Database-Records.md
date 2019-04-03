# Object-Oriented Access to Database Records

Up: [PHP Programming Guide](https://github.com/jcobban/Genealogy/wiki/PHP-Programming-Guide)

The family tree database functionality uses the following tables:

| Table | Description | Class |
| ----- | ----------- | ----- |
| tblAR | Address/Repository List | [Address](https://github.com/jcobban/Genealogy/wiki/class-Address) |
| tblBP | Picture Location Path List | |
| tblBR | Picture/Video/Sound List | [Picture](https://github.com/jcobban/Genealogy/wiki/class-Picture) |
| tblCP | Child to Parent Relationship | |
| tblCR | Child Table, links children to parents | [Child](https://github.com/jcobban/Genealogy/wiki/class-Child) |
| tblCS | Child Statuses | Does not support i18n | 
| tblDM | Don't Merge List, Ids of two individuals | [DontMergeEntry](https://github.com/jcobban/Genealogy/wiki/class-DontMergeEntry) | 
| tblER | Events | [Event](https://github.com/jcobban/Genealogy/wiki/class-Event) | 
| tblET | Event Type Names | Does not support i18n | 
| tblHB | Bookmarks | | 
| tblHL | History List | | 
| tblHR | Database Specific Settings (Header) | [Header](https://github.com/jcobban/Genealogy/wiki/class-Header) | 
| tblIR | Individuals | [Person](https://github.com/jcobban/Genealogy/wiki/class-Person) | 
| tblLR | Locations | [Location](https://github.com/jcobban/Genealogy/wiki/class-Location) | 
| tblMR | Marriages | [Family](https://github.com/jcobban/Genealogy/wiki/class-Family) | 
| tblMS | Marriage Statuses | | 
| tblNR | Surnames | [Surname](https://github.com/jcobban/Genealogy/wiki/class-Surname) | 
| tblNX | Alternate Names | [Name](https://github.com/jcobban/Genealogy/wiki/class-Source) | 
| tblST | Source Types | Does not support i18n | 
| tblSX | Source Detail/Citations | [Citation](https://github.com/jcobban/Genealogy/wiki/class-Citation)| 
| tblTC | To Do Item Categories |  Does not support i18n | 
| tblTD | To Do / Correspondence List | [ToDo](https://github.com/jcobban/Genealogy/wiki/class-ToDo) | 
| tblTL | To Do Localities | | 
| tblTR | Temple Names | [Temple](https://github.com/jcobban/Genealogy/wiki/class-Temple) | 
| tblXI | Deleted Individual Identifier List | | 
| tblXM | Deleted Marriage Identifier List | | 

The design of these tables is ultimately derived from the tables maintained by the Legacy Family Tree© software package from Millenium.  The Microsoft Windows® version of that database is implemented using a Microsoft Access© (JET) file, a format which supports personal access by one user at a time and uses 16-bit little-endian characters, UCS-2LE which will be misinterpreted on a computer such as a Motorola microprocessor or an IBM System Z processor that uses big-endian integers.  A number of the smaller tables are loaded entirely into memory by the Legacy Family Tree software package for performance,which is not an option available to a web server.  In any eventthese tables do not support internationalization.  For the web server implementation this database structure is mapped to tables implemented on a MySQL server using UTF-8 text to support multiple languages with the addition of a number of additional indexes to improve performance with large tables and to avoid the need to load tables into memory. It is not supported on a web server to load tables into memory because the functionality may be spread across multiple independent processors for performance.  However the web-server caches frequently issued queries which achieves the same performance increase.

To these are added several tables for managing access by multiple users to a shared resource.

| Table | Description | Class |
| ----- | ----------- | ----- |
| Users | Users authorized to update the family tree database | User on page 107 |
| RecOwners | Track users who have the authority to update specific records in the database. | RecOwner |
| Blogs | Record blog entries applying to any table record | Blog |
| SqlLog | Log SQL updates to trace and permit backing out. | record->log |

Another group of tables are added to manage transcriptions of original sources:

| Table | Description | Class |
| ----- | ----------- | ----- |
| CemeteryData | Cemetery transcription data |  |
| Census1831 | 1831 Census of Lower Canada (Quebec) | CensusLine |
| Census1851 | 1851 Imperial Census transcription | CensusLine |
| Census1861 | 1861 Imperial Census transcription | CensusLine |
| Census1871 | 1871 Census of Canada transcription | CensusLine |
| Census1881 | 1881 Census of Canada transcription | CensusLine |
| Census1891  | 1891 Census of Canada transcription | CensusLine |
| Census1901 | 1901 Census of Canada transcription | CensusLine |
| Census1906 | 1906 Census of Canada Prairie Provinces transcription | CensusLine |
| Census1911 | 1911 Census of Canada transcription | CensusLine |
| Census1916 | 1916 Census of Canada Prairie Provinces transcription | CensusLine |
| Census1921 | 1921 Census of Canada transcription | CensusLine |
| Censuses | Information on censuses | Census |
| Concessions | Information on Concessions | Concession |
| Counties | Information on Counties for vital statistics | County |
| Countries | Information on Countries | Country |
| Languages | Information on Languages | Language |
| CountyMarriageReports            | County Marriage Reports | CountyMarriageReport |
| CountyMarriages  | County Marriage transcriptions| CountyMarriage |
| Deaths | Death registration transcriptions | Death |
| Districts | Information on Census Districts | District |
| SubDistricts | Census Sub-District information | SubDistrict |
| Pages | Census page information | Page |
| FieldComments | Field Comments | FieldComment |
| Domains | Information on sub-national administrative domains for vital statistics | Domain |
| Births | Transcription of Birth registrations | Birth |
| Marriages | Marriage transcriptions | Marriage |
| MarriageIndi | Information on participants in a marriage including the groom, bride, minister, and witnesses | Marriage |
| MethodistBaptisms      | Wesleyan Methodist Baptism transcriptions | MethodistBaptism |
| Ocfa | Ontario Cemetery Finding Aid copy | Ocfa |
| OcfaTownships | Townships found in OCFA | 
| Townships | Township information for vital statistics | Township |

Access to these tables by PHP web page generation scripts is normally through class definitions residing in a portion of the file system on the web server that is not accessible to client browsers.  The base class for all of these table implementations is [class Record](https://github.com/jcobban/Genealogy/wiki/class-Record).  

To represent sets of Records for the purpose of generating reports, updating multiple records, and deleting multiple records, the class RecordSet is defined, from which in a few cases it is necessary to define classes that extend the base functionality.  See [class RecordSet](https://github.com/jcobban/Genealogy/wiki/class-RecordSet).