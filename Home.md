# What is Autotar?
Autotar is an option of some FTP servers to On-The-Fly create an archive of a folder, by simply mangling the folder name.  I.E. all the contents of `ftp://ftp.someserver.net/pub/images/` could be download as a single file, by requesting the non-existent file `ftp://ftp.someserver.net/pub/images.tar`  The user would get a images.tar containing every file and directories that exists the the servers images directory.

# What is tar?
tar (short for Tarball) is a simple, old, well supported compression-less archive format. For more info see [Wikipedia "Tar (computing)"](https://en.wikipedia.org/wiki/Tar_%28computing%29). 

# Why JSAutotar?
I've observed other projects using JSZip with compression=0 (compression-less) to bundle a bunch files (blobs) into a downloadable file (blob). The problem is that JSZip, when not being used for file compression, has been observed to consume O(5n) memory. Autotar is designed to normally use only O(2n) memory, which becomes important when the archives get larger. 

# JSAutotar stated goals are:


*    Be a memory efficient (order 2n) replacement for JSZip.compression=0 archives  
*    Implement a Javascript class for generating tar files  
*    Attempt destructive-append (removal of original file) to get the memory usage down to just O(n+largest_single_file)  
