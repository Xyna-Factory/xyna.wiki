
The "FileMgmt" application provides tools for writing and reading temporary files whose locations are managed by the Xyna Factory.

## xfmg.xfctrl.filemgmt.FileManagement

### storeDocument
Writes the content of the document parameter in a subdir of the /tmp-directory. the name of the subdir is supplied by the scope-parameter. The parameter filename will only be kept as an internal refrence by xyna, the actual filename will be a generated number. However, the actual filename can be retrieved with the "Get File Info" service.

### retrieveAsDocument
Reads the text content of the file back into a document object.


## xfmg.xfctrl.filemgmt.ManagedFile

### createTemporaryFile
Creates a file with generated id in the /tmp directory.

### writeFromDocument
Writes the text of the document object into the file.

### appendDocument
Appends the text of the document at the end of the file.
(Value for parameter charset.charsetName for example "UTF8".)

### readIntoDocument
Loads the text content of the file back into a document object.

