TarBall is a object contain one or more references to [Tar objects](Tar (object)). Like Tar objects, TarBall is mutable and can emulate/create blob objects.

**Properties**
* [size](#tarballsize) (readonly)
* [type](#tarballtype) (readonly)
* [count](#tarballcount) (readonly)

**Methods**
* [GenerateTarBlob()](targeneratetarblob)
* [IsClosed()](#tarisclosed)
* [Slice()](#tarslice)
* [Add()](#tarballadd)

## Intro
When making small archives, [concatenating TarBlobs](TarBlob-(implied-object)) is simple and easy. But when the file count/size gets large the intermediate steps consume a lot of ram.


Lets say we have a hundred, 2MB image files as a set of File-blobs in memory.  
BLOB00, BLOB01,...BLOB98,BLOB99  at 2MB each should be using about 200MB of memory.  

To make a tar archive, each file needs to be made into a TarBlob, and then they need to get concatenated into a single blob. This would result in three copies of each file existing in memory, along with two copies of each file's tar header in memory. At least until all references are closed and the Garbage Collector (GC) catches up. That's 600.1MB used to simply get a 200MB archive file, and that's only if you did all 100 tarblobs in single massive command.  

If you did it the easy way, one step at a time, sequentially, (and the GC didn't keep up) you would have 5249 various copies of 2MB files and 5149 copies of the tar headers consuming a whopping 10.25GB of ram!


Tar ojbects can [generate a TarBlob](Tar (object)#targeneratetarblob) which the are simmular to, but don't contain a copy  only a reference.

This is where **TarBall** comes in. [Tar objects](Tar (object)) are like a TarBlob; can [generate a TarBlob](Tar (object)#targeneratetarblob) however they don't contain a copy of the filedata, only a reference.


With a TarBall you can build up the tar archive without consuming the memory of the intermediate steps. Then make a [TarBlob](TarBlob-(implied-object)) as a simple single command. This has no intermediate blobs, so the Ram used is only 400.05MB (200 for the original blobs, and 200.05 for the tarblob)


## Constructor
###TarBall()
   creates a tarball
###TarBall(blob, filename, date)
   creates a tarball, creates and adds tar(blob, filename, date)
###TarBall(file)
   creates a tarball, creates and adds tar(file)


## Properties
###tarball.size
[tarball.size](#tarballsize) is a computed property to emulate blob properties. The value is the size of the [TarBlob](TarBlob-(implied-object)) if [tarball.GenerateTarBlob()](#tarballgeneratetarblob) had been called instead.
###tarball.type
[tarball.type](#tarballtype) is a static value to emulate blob properties. Always returns "application/x-tar".
###tarball.count
[tarball.count](#tarballcount) is a computed property for the number of [Tar objects](Tar (object)) currently referenced. 


## Methods
###tarball.GenerateTarBlob()
[tarball.GenerateTarBlob()](#tarballgeneratetarblob) returns a new() [blob that contains a correct tar file](TarBlob) for all of the referenced tar objects. If [tarball.IsClosed()](#tarisclosed)='true' will return null.
###tarball.IsClosed()
[tarball.IsClosed()](#tarballisclosed) emulation of the blob method. Returns true if any [tar.blob.IsClosed()](Tar (object)#tarisclosed) returns true.
###tarball.Slice([start[, end[, contentType]]])
[tarball.Slice()](#tarballslice) emulation of the blob method. Returns null if [tarball.IsClosed()](#tarballisclosed). Consumes the minimal ram possible (size of the slice), but may use upto an extra copy of two files where the slice ends in the worst case. This is due to the fact that a temporary sub slice of those [tar.blob](Tar (object)#tarblob)s may need to be crated if tar.slice() starts or stops within an original blob's boundaries.
###tarball.Add(Tar)
[tarball.Add()](#tarballadd) adds a reference for _Tar_ to the archive. Check for [tar.name](Tar (object)#tarname) conflicts in existing [Tar objects](Tar (object)). Returns 'true' on success, 'false' on error.




