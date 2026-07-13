
The "SSHFile" application provides tools for copying files by Scp from and to remote hosts. ([Application SSH](Application-SSH) contains similar tools, but SSHFile offers extended functionality.)

## Service Group xact.ssh.file.SSHFileTransfer

Note: For Handling of Xyna-ManagedFiles, see [Application FileMgmt](Application-FileMgmt).

### SCP Document From Remote Host
Perform Scp to copy the content of a file on the remote host into a Document-variable (that means the file content is not copied to a file on localhost).

### SCP Document To Remote Host
Perform Scp to copy the content of a Document-variable into a file on the remote host.

### SCP File From Remote Host
Perform Scp to copy file from remote host to localhost.

### SCP File To Remote Host
Perform Scp to copy file from localhost to remote host.

### SCP From Remote Host
Perform Scp to copy file from remote host into a Xyna-managedFile on localhost.

### SCP To Remote Host
Perform Scp to copy the content of a Xyna-managedFile on localhost into a file on remote host.

## Example Workflow
In this example, the workflow contains a hardcoded document text, which is copied as a file to a remote server, then copied back as a Xyna-managedFile, and the content of that managedFile is read into a document again.

