TarBall is a object contain one or more references to [Tar objects](Tar (object)). Like Tar objects, TarlBall is mutable, emulates and can create blob objects.

**Properties**
* [name](#tarname)
* [date](#tardate) (optional)
* [blob](#tarblob)
* [size](#tarsize) (readonly)
* [type](#tartype) (readonly)
* [unix.ownerID](#tarunixownerpid) (optional)
* [unix.groupID](#tarunixgroupid) (optional)

**Methods**
* [GenerateHeadBlob()](targenerateheadblob)
* [GenerateTailPadBlob()](targeneratetialpadblob)
* [GenerateTarBlob()](targeneratetarblob)
* [IsClosed()](#tarisclosed)
* [Slice()](#tarslice)

## Intro
When making small archives, [concatenating TarBlobs](TarBlob) is simple and easy. But when the file count/size gets large the intermediate steps consume a lot of ram.


Lets say we have 100, 2MB image files as a set of File-blobs in memory.  
BLOB00, BLOB01,...BLOB98,BLOB99  at 2MB each should be using about 200MB of memory.  

To make a tar archive, each file needs to be made into a TarBlob, and then they need to get concatenated into a single blob. This would result in three copies of each file existing in memory, along with two copies of each files tar header in memory. Until all references are closed and the GC catches up. That's 600.1MB used to simply get a 200MB archive file, and thats only if you did all 100 in single massive command.  

If you did it the easy way, one step at a time, sequentially (and the GC didn't keep up) you would have 5249 various copies of 2MB files and 5149 copies of the tar headers consuming a wopping 10.25GB of ram!


This is where **TarBall** comes in. [Tar objects](Tar (object)) are like a TarBlob, can [generate a TarBlob](Tar (object)#targeneratetarblob), but don't contain a copy of the filedata, only a reference.


With a TarBall you can build up the tar archive without consuming the memory of the intermediate steps. Then make a [TarBlob](TarBlob) as a simple single command. This has no intermediate blobs, so the Ram used is only 400.05MB (200 for the original blobs, and 200.05 for the tarblob)


## Constructor
###TarBall()
   creates a tarball
###TarBall(blob, filename, date)
   creates a tarball, creates and adds tar(blob, filename, date)
###TarBall(file)
   creates a tarball, creates and adds tar(file)


## Properties
###tar.size
[tar.size](#tarsize) is a computed property to emulate blob properties. The value is the size of the [TarBlob](TarBlob-(implied-object)) if [tarball.GenerateTarBlob()](#tarballgeneratetarblob) had been called instead.

[tar.type](#tartype) is a static value to emulate blob properties. Always returns "application/x-tar".
###tar.unix.ownerID
[tar.unix.ownerID](#tarunixownerid) is a optional positive integer representing the UID of the File on UNIX filesystem. _undifined_, _null_, or _invalid_ entries are all treated as _null_. Valid range is 0-65534 with pre defined 0=root and 65534=nobody. Tar files have the option to leave UID undefined. Defaults to Undefined
###tar.unix.groupID
[tar.unix.groupID](#tarunixgroupid) is a optional positive integer representing the GID of the File on UNIX filesystem. _undifined_, _null_, or _invalid_ entries are all treated as _null_. Valid range is 0-65534 with pre defined 0=wheel/root. Tar files have the option to leave GID undefined. Defaults to Undefined

## Methods

###tar.GenerateHeadBlob()
[tar.GenerateHeadBlob()](targenerateheadblob) returns a new() blob that contains a correct 512Byte tar header for the object's blob. [tar.name](#tarname) must be set and [tar.blob](#tarblob).IsClosed()='false', or GenerateHeadBlob() will return null. 
###tar.GenerateTailPadBlob()
[tar.GenerateTailPadBlob()](targeneratetialpadblob) returns a new() blob that contains a pad the correct size to make it + the objects blob be divisible by 512bytes. [tar.blob](#tarblob) must be set and [tar.IsClosed()](#tarisclosed)='false', or GenerateTailPadBlob() will return null.
###tar.GenerateTarBlob()
[tar.GenerateTarBlob()](targeneratetarblob) returns a new() [blob that contains a correct tar file](TarBlob) for the object's blob. [tar.IsClosed()](#tarisclosed)='false', or GenerateTarBlob() will return null.
###tar.IsClosed()
[tar.IsClosed()](#tarisclosed) emulation of the blob method. Returns null if [tar.blob](#tarblob).IsClosed() or 'true' if [tar.blob](#tarblob) is unset.
###tar.Slice([start[, end[, contentType]]])
[tar.Slice()](#tarslice) emulation of the blob method. Returns null if (#tarblob).IsClosed(). Consumes the minimal ram possible, but may use up to 2 times slice size in some cases. This is due to the fact that a temporary sub slice of [tar.blob](#tarblob) may need to be crated if tar.slice() crosses just one the original blob's boundaries.





