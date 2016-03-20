
The tar object is a wrapper of a single blob. Intended to be like-a-blob representing a tarred version of the blob  it wraps, but is mutable and memory efficient. While it is not a blob itself it can return either need blob parts or a complete blob that does represent a tarred version of the orginal.

**Properties**
* name
* date (optional)
* blob
* size
* type
* unix.ownerID (optional)
* unix.groupID (optional)

**Methods**
* GenerateHeadBlob()
* GenerateTailPadBlob()
* GenerateTarBlob()


## Properties
#tar.name
tar.name is the name of the file in the tar. This can contain a relative path using the UNIX directory slash '/'. Limit is 99 characters. 
* "file.txt"  
* "subdir/file.txt"








