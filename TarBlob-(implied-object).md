A TarBlob object is a Blob object containing Tar data. TarBlob isn't formally defined, as there is no need to, since the default definition for blob works fine. However there are convenient characteristics of a blob containing tar data, such that it can be thought of as a child object.

##Creating a TarBlob
There are many ways to make a TarBlob. The simplest is to use the [tar.GenerateTarBlob()](Tar (object)#targeneratetarblob) function of a [Tar object](Tar (object)). A TarBlob is made up from three parts; a header, file data, and tail pad. So a call of 'new blob([tar.GenerateHeadBlob()](Tar (object)#targenerateheadblob),[tar.blob](Tar (object)#tarblob),[tar.GenerateTailPadBlob()](Tar (object)#targeneratetialpadblob)) creates the same thing.

##Extending a TarBlob
Tar is a linear file format, with no overall archive header. This means that concatenating two TarBlobs together, results in a new TarBlob. So a call of 'new blob(_TarBlobA_, _TarBlobB_)' gives a TarBlob (which is a blob) that is a valid tarball containing files A and B.

