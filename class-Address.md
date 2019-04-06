# class Address
Up: [Object-Oriented Access to Database Records](https://github.com/jcobban/Genealogy/wiki/Object-Oriented-Access-to-Database-Records)

[Source Code](https://github.com/jcobban/Genealogy/blob/master/includes/Genealogy/Address.inc)

This class is derived from [Record](https://github.com/jcobban/Genealogy/wiki/class-Record) to implement the logical interface to a record in the Address/Repository List table (tblAR or Addresses).  Each entry in this table contains a hierarchically structured address with information about an entity, for example a repository of archival documents.

## Fields
This record presents the following fields:
* 'idar' with synonym 'id'
* 'kind' with default Address::REPOSITORY
* 'style'
* 'addrname' with synonym 'name'
* 'addrsort' with synonym 'sort'
* 'address1'
* 'address2'
* 'city'
* 'state'
* 'zipcode'
* 'country'
* 'phone1'
* 'phone2'
* 'email'
* 'homepage'
* 'addrnotes'
* 'latitude'
* 'longitude'
* 'private'

## Constants
This class defines the following constants which indicate the purpose to which the record is put:

| constant  | description |
| --------- | ----------- |
| Address::MAILING: | the record represents a mailing address. |
| Address::EVENT: | the record represents the structured address of an event, used as an alternative to the unstructured Location record. |
| Address::REPOSITORY: | the record represents the address of an institution that holds original source documents. |
| Address::MAXKIND: | this constant is the highest value of kind currently defined. |

### Table of Contents
* [new Address($parms)](https://github.com/jcobban/Genealogy/wiki/new-Address)
* [$address->getName()](https://github.com/jcobban/Genealogy/wiki/Address-getName)
* [$address->get($fieldname)](https://github.com/jcobban/Genealogy/wiki/Address-get)
* [$address->set($fieldname, $value)](https://github.com/jcobban/Genealogy/wiki/Address-set)
* [$address->toString()](https://github.com/jcobban/Genealogy/wiki/Address-toString)
* [$address->_toString()](https://github.com/jcobban/Genealogy/wiki/Address-_toString)
* [$address->mergeAddresses($from)](https://github.com/jcobban/Genealogy/wiki/Address-mergeAddresses)

Next: [new Address($parms)](https://github.com/jcobban/Genealogy/wiki/new-Address)
