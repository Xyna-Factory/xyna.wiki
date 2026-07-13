
The "SSHFile" application provides tools for copying files by Scp from and to remote hosts. 

([Application SSH](Application-SSH) contains similar tools, but SSHFile offers extended functionality.)

## Service Group xact.ssh.file.SSHFileTransfer

Note: For how to handle Xyna-ManagedFiles, see [Application FileMgmt](Application-FileMgmt).

### SCP Document From Remote Host
Perform Scp to copy the content of a file on the remote host into a Document-variable (that means the file content is not copied to a file on localhost).

### SCP Document To Remote Host
Perform Scp to copy the content of a Document-variable into a file on the remote host.

### SCP File From Remote Host
Perform Scp to copy file from remote host to localhost.

### SCP File To Remote Host
Perform Scp to copy file from localhost to remote host.

### SCP From Remote Host
Perform Scp to copy file from remote host into a Xyna-ManagedFile on localhost.

Note: The parameter "location" gives the name of the internal subdirectory Xyna uses to store the ManagedFile. It can be set to empty string.

### SCP To Remote Host
Perform Scp to copy the content of a Xyna-ManagedFile on localhost into a file on remote host.


## Example Workflow
In this example, the workflow contains a hardcoded document text, which is copied as a file to a remote server, then copied back as a Xyna-ManagedFile, and the content of that managedFile is read into a document again.



### Template
* Create a Document template section in the workflow which contains the following text:
```
scp file content: success.
```

### Mapping
* Output: xact.ssh.file.SSHServerParameter* Attribute Mappings: 
  * user = ```<ssh-username on remote host>```
  * password = ```<ssh-password of remote host>```
  * host = ```<name or ip of remote host>```

### Mapping
* Output: base.File
* Attribute Mappings: 
  * path = ```<file path on remote host>```

### Service Call
* xact.ssh.file.SSHFileTransfer.scpDocumentToRemoteHost

### Mapping
* Output: base.Text
* Attribute Mappings: 
  * text = "tmp_scp_data"

### Service Call
* xact.ssh.file.SSHFileTransfer.scpFromRemoteHost

### Service Call
* xfmg.xfctrl.filemgmt.FileManagement.getFileInfo

### Service Call
* xfmg.xfctrl.filemgmt.FileManagement.retrieveAsDocument


If the workflow executes successfully, the output of retrieveAsDocument() should be a Document variable with the same content as the original Document, and the file on the external host should have been created (or overwritten).


