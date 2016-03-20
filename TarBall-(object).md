TarBall is a object contain one or more references to [Tar objects](Tar (object))

When making small archives, [concatenating TarBlobs](TarBlob) is simple and easy. But when the file count/size gets large the intermediate steps consume a lot of ram.

Lets say we have 100, 2MB image files as a set of File-blobs in memory.
BLOB00, BLOB01,...BLOB98,BLOB99  at 2MB each should be using about 200MB of memory. To make a tar archive, each file needs to be made into a TarBlob, and then they need to get concatenated into a single blob. This would result in three copies of each file existing in memory, along with two copies of each files tar header in memory. Until all references are closed and the GC catches up. That's 600.1MB used to simply get a 200MB archive file, and thats only if you did all 100 in single massive command. If you did it the easy way, one step at a time, sequentially (and the GC didn't keep up) you would have 5149 various copies of 2MB files and 5049 copies of the tar headers consuming a wopping >10GB of ram!

This is where **TarBall** comes in. [Tar objects](Tar (object)) are like a TarBlob, can [generate a TarBlob](Tar (object)#targeneratetarblob), but don't contain a copy of the filedata, only a reference.

With a TarBall you can build up the tar archive without consuming the memory of the intermediate steps. Then make a [TarBlob](TarBlob) as a simple single command. This has no intermediate blobs, so the Ram used is only 400.05MB (200 for the orginal bolbs, and 200.05 for the tarblob)