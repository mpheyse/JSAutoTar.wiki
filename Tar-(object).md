
The Tar object is a wrapper for a single blob. Intended to be a blob-like representation of a tarred version of the blob  it wraps, but is mutable and memory efficient. While it is not a blob itself it can return either the needed blob parts or a complete blob that is a tarred version of the original.

**Properties**
* [name](#tarname)
* [date](#tardate) (optional)
* [blob](#tarblob)
* [size](#tarsize) (readonly)
* [type](#tartype) (readonly)
* [unix.mode](#tarunixmode) (optional)
* [unix.ownerID](#tarunixownerpid) (optional)
* [unix.groupID](#tarunixgroupid) (optional)

**Methods**
* [GenerateHeadBlob()](targenerateheadblob)
* [GenerateTailPadBlob()](targeneratetialpadblob)
* [GenerateTarBlob()](targeneratetarblob)
* [IsClosed()](#tarisclosed)
* [Slice()](#tarslice)

## Constructor
###tar(blob, filename)
   creates a tar, linked to _blob_, with .name set to _filename_, and .date set to Date.now()
###tar(blob, filename, date)
   creates a tar, linked to _blob_, with .name set to _filename_, and .date set to _date_
###tar(file)
   creates a tar, linked to _file_, with .name set to _file_._name_, and .date set to _file_._lastModifiedDate_


## Properties
###tar.name
[tar.name](#tarname) is the name of the file in the tar. This can contain a relative path using the UNIX directory slash '/'. Limit is 99 characters, and will be right-truncated (to retain the file extension) to 99 characters if necessary.
* "file.txt"  
* "subdir/file.txt"

###tar.date
[tar.date](#tardate) is a date object representing the last modified date of the file. Defaults to the time when the tar object was created.
###tar.blob
[tar.blob](#tarblob) is a reference to the file's blob or file object
###tar.size
[tar.size](#tarsize) is a computed property to emulate the blob property. The value is the size of the [tarblob](#tarblob).
###tar.type
[tar.type](#tartype) is a static value to emulate blob property. Always returns "application/x-tar".
###tar.unix.mode
[tar.unix.mode](#tarunixmode) is an optional [numerical string](https://en.wikipedia.org/wiki/File_system_permissions#Numeric_notation) representing the File Permisions on UNIX filesystem. It's format is the same number string that the [chmod command](https://en.wikipedia.org/wiki/Chmod) uses. It does support stickbits and set OID/GID. _undefined_, _null_, or _invalid_ entries are all treated as _null_. Valid range is 0-7777, however the remaining three undocumented octal characters have been seen in use, and will be allowed (xxx7777). Defaults to undefined
###tar.unix.ownerID
[tar.unix.ownerID](#tarunixownerid) is an optional positive integer representing the UID of the File on UNIX filesystem. _undefined_, _null_, or _invalid_ entries are all treated as _null_. Valid range is 0-65534 with pre-defined 0=root and 65534=nobody. Tar files have the option to leave UID undefined. Defaults to undefined.
###tar.unix.groupID
[tar.unix.groupID](#tarunixgroupid) is an optional positive integer representing the GID of the File on UNIX filesystem. _undefined_, _null_, or _invalid_ entries are all treated as _null_. Valid range is 0-65534 with pre-defined 0=wheel/root. Tar files have the option to leave GID undefined. Defaults to undefined


## Methods

###tar.GenerateHeadBlob()
[tar.GenerateHeadBlob()](targenerateheadblob) returns a new() blob that contains a correct 512Byte tar header for the object's blob. [tar.name](#tarname) must be set and [tar.blob](#tarblob).IsClosed()='false', or GenerateHeadBlob() will return null. 
###tar.GenerateTailPadBlob()
[tar.GenerateTailPadBlob()](targeneratetialpadblob) returns a new() blob of a size between 0 to 511Bytes, such that the TailPad.size() + tar.blob.size() is divisible by 512bytes. [tar.blob](#tarblob) must be set and [tar.IsClosed()](#tarisclosed)='false', or GenerateTailPadBlob() will return _null_. 
###tar.GenerateTarBlob()
[tar.GenerateTarBlob()](targeneratetarblob) returns a new() [blob that contains a correct tar file](TarBlob) for the object's blob. [tar.IsClosed()](#tarisclosed)='false', or GenerateTarBlob() will return _null_.
###tar.IsClosed()
[tar.IsClosed()](#tarisclosed) is an emulation of the blob method. Returns [tar.blob](#tarblob).IsClosed() or 'true' if [tar.blob](#tarblob) is unset.
###tar.Slice([start[, end[, contentType]]])
[tar.Slice()](#tarslice) is an emulation of the blob method. Returns _null_ if [tar.blob](#tarblob).IsClosed(). Consumes the minimal amount of ram possible, but may use up to 2 times the slice size in some cases. This is due to the fact that a temporary sub slice of [tar.blob](#tarblob) may need to be created if tar.slice() crosses just one of the original blob's boundaries.





