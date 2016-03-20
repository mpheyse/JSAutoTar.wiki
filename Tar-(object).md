
The Tar object is a wrapper of a single blob. Intended to be like-a-blob representing a tarred version of the blob  it wraps, but is mutable and memory efficient. While it is not a blob itself it can return either need blob parts or a complete blob that does represent a tarred version of the orginal.

**Properties**
* [name](#tarname)
* [date](#tardate) (optional)
* [blob](#tarblob)
* [size](#tarsize) (readonly)
* [type](#tartype) (readonly)
* unix.ownerID (optional)
* unix.groupID (optional)

**Methods**
* GenerateHeadBlob()
* GenerateTailPadBlob()
* GenerateTarBlob()

## Constructor
###Tar(blob, filename)
   creates a tar, linked to _blob_, with .name set to _filename_, and date set to Date.now()
###tar(blob, filename, date)
   creates a tar, linked to _blob_, with .name set to _filename_, and date set to _date_
###tar(file)
   creates a tar, linked to _file_, with .name set to _file_._name_, and date set to _file_._lastModifiedDate_


## Properties
###tar.name
[tar.name](#tarname) is the name of the file in the tar. This can contain a relative path using the UNIX directory slash '/'. Limit is 99 characters. 
* "file.txt"  
* "subdir/file.txt"

###tar.date
[tar.date](#tardate) is a date object repesenting the last modified date of the file.
###tar.blob
[tar.blob](#tarblob) is a reference to the file's blob or file object
###tar.size
[tar.size](#tarsize) is a computed property to emulate blob properties. The value is the size of the [tarblob](#tarblob)
[tar.type](#tartype) is a static value to emulate blob properties. Always returns "application/x-tar".
###tar.unix.ownerID
[tar.unix.ownerID](#tarunixownerID) is a optional positive integer representing the UID of the File on UNIX filesystem. _undifined_, _null_, or _invalid_ entries are all treated as _null_. Valid range is 0-65534 with 0=root and 65534=nobody, 









