A TarBlob object is a Blob object containing Tar data. TarBlob isn't formally defined as there isn't a need to, the default definition for blob works fine. However there are convenient characteristics of a blob containing tar data, such that, it can be thought of as a child object.

##Creating a TarBlob
There are many ways to make a TarBlob. The simplest is to use [tar.GenerateTarBlob()](Tar (object)#targeneratetarblob) function of a [Tar object](tarobject). A TarBlob is made up from three parts; A header, File Data, Tail Padd. So a call of 'new blob([tar.GenerateHeadBlob()](tarobject#targenerateheadblob),[tar.blob](tarobject#tarblob),[tar.GenerateTailPadBlob()](tarobject#targeneratetialpadblob)) creates the same thing.

##Extending a TarBlob
Tar is a linear file format, with no overal archive header. So concatenating two TarBlobs together, results in a new TarBlob. So a call of 'new blob(_TarBlobA_, _TarBlobB_)' gives a TarBlob (which is a blob) that is a valid tarball containing files A and B.

