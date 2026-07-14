
The "SFTPServer" application provides functionality to use the Xyna Factory as a sftp server.

This application is based on the [SSHServer application](Application-SSHServer).

In the example below, a very simple sftp server is created which returns, regardless of the file path requested, the content of a text document hardcoded in the workfow.

## Example Workflow: test.sftp.ReceivedSFTPRequest

### Workflow Input
* xact.sftp.Path
* xact.sftp.Username
* xact.sftp.SourceIP

### Mapping
* Output: base.date.RelativeDate
* Attribute Mappings: 
  * duration = "60s"

### Mapping
* Input: base.date.RelativeDate
* Output: xact.sftp.Timed
* Attribute Mappings: 
  * timeout = RelativeDate

### Mapping
* Input: xact.sftp.Timed
* Output: xact.sftp.Content
* Attribute Mappings: 
  * content = "My Workflow generated content"
  * type = "String"
  * cacheParameter = Timed

### Workflow Output:
* xact.sftp.Content


This workflow configures caching with timeout of 60 seconds. That means, if you repeat a sftp command to download the same file within 60 seconds, the content will come from cache and the workflow will not be executed again.


## Example Trigger and Filter Instances

To enable sftp, instances of SSHTrigger and SFTPFilter need to be deployed. In the following example, the trigger and filter instances are deployed from the command line. Use the same workspace which contains the workflow above.

```
./xynafactory.sh deploytrigger -workspaceName <your-workspace> -triggerName SSHTrigger \
 -triggerInstanceName ssh_trigger_1 -startParameters port=2222 scp=true \
 sftp=true fileAccess=true fileRoot='/tmp' auth=password otc=true


./xynafactory.sh deployfilter -workspaceName <your-workspace> -triggerInstanceName ssh_trigger_1 \
 -filterName SFTPFilter -filterInstanceName sftp_filter_1 \
 -configurationParameter ordertype='test.sftp.ReceivedSFTPRequest'
```

### One Time Credentials
In the example above, the SSHTrigger is configured to use one time credentials. That means, to allow for each new sftp command to be executed, a new username-password-pair must be created. This can be done on the command line like this:
```
 ./xynafactory.sh addonetimecredentials -username <one-time-username> -password <one-time-password> \
 -cliapplication SFTPServer -cliversion <application-version-of-SFTPServer>
```
If your sftp server is intended to run in a safe environment, you can just omit the ```auth=password otc=true``` options in the deploytrigger-command above; executing an sftp-command will not require a password then.

## Execution Example
If you deployed trigger and filter on port 2222 as in the example above, you can download the workflow generated content (in the example above, the string "My Workflow generated content") like this into a file "scp-result-1.txt" in the current directory. (To do that, the sftp command must be installed on your system; Xyna provides here only the server side, not the client side.)
```
sftp -P 2222 <one-time-username>@localhost:/tmp/scp-result-1.txt .
```
