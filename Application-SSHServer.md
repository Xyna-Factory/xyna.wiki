
The "SSHServer" application provides functionality to use the Xyna Factory as a ssh server.

As an example, the workflows and trigger and filter instances shown below set up a very simple ssh server with a mocked shell command.

## Example Workflow: test.ssh_server.ReceivedInit

### Workflow Input:
* xact.ssh.server.SSHSession

### Mapping
* Output: xact.connection.Response
* Attribute Mappings: 
  * content = "Welcome to mocked ssh session ###"


### Mapping
* Output: xact.ssh.server.enums.NewlineCRLF


### Mapping
* Input: xact.ssh.server.SSHSession
* Input: xact.ssh.server.enums.NewlineCRLF
* Output: xact.ssh.server.SSHSessionCustomization
* Attribute Mappings:
  * identifier = SSHSession.localHost
  * newline = NewlineCRLF

### Workflow Output:
* xact.connection.Response
* xact.ssh.server.SSHSessionCustomization



## Example Workflow: test.ssh_server.ReceivedExec

### Workflow Input:
* xact.ssh.server.SSHSession
* xact.connection.Command

### Conditional Branching
* Condition: xact.connection.Command.content = ?

#### Condition value = "exit"

##### Mapping
* Output: xact.connection.Response

#### Condition value = "hello"

##### Mapping
* Output: xact.connection.Response
* Attribute Mappings:
  * content = "how-do-you-do ###"

#### Condition default

##### Mapping
* Output: xact.connection.Response
* Attribute Mappings:
  * content = "enter-command: ###"


### Workflow Output:
* xact.connection.Response



## Example Workflow: test.ssh_server.ReceivedClose

### Workflow Input:
* xact.ssh.server.SSHSession

Note: Besides the input parameter, this Workflow is left empty.


## Example Trigger and Filter Instances

To enable a ssh session, instances of SSHTrigger and SSHFilter need to be deployed. In the following example, the trigger and filter instances are deployed from the command line. Use the same workspace which contains the workflows above.

```
./xynafactory.sh deploytrigger -workspaceName <your-workspace> -triggerName SSHTrigger \
 -triggerInstanceName ssh_trigger_1 -startParameters port=2222 shell=true \
 ordertype_init=test.ssh_server.ReceivedInit ordertype_exec=test.ssh_server.ReceivedExec \
 ordertype_close=test.ssh_server.ReceivedClose

./xynafactory.sh deployfilter -workspaceName <your-workspace> -triggerInstanceName ssh_trigger_1 -filterName SSHFilter \
 -filterInstanceName ssh_filter_1
```

Note: The trigger instance given above enables to start a ssh session without credentials. If the ssh server is intended to run in a non-safe environment, it is possible to configure SSHTrigger to require one-time credentials. For that, it is necessary that the used workspace also references the ["SFTPServer" application](Application-SFTPServer); follow the link on how to create one-time credentials. The configuration requires the additional parameters ```auth=password otc=true``` for the trigger deployment:

```
./xynafactory.sh deploytrigger -workspaceName <your-workspace> -triggerName SSHTrigger -triggerInstanceName ssh_trigger_1 \
 -startParameters port=2222 shell=true  ordertype_init=test.ssh_server.ReceivedInit \
 ordertype_exec=test.ssh_server.ReceivedExec ordertype_close=test.ssh_server.ReceivedClose \
 auth=password otc=true
```


## Example session

With the setup described above, you can run a very simple ssh session. It understands just two commands, "hello" (which will be answered with "how-do-you-do") and "exit". The session log might look like is:

```
ssh -p 2222 myuser-1@localhost

Welcome to mocked ssh session ###
enter-command: ###
enter-command: ###hello
how-do-you-do ###exit
Connection to localhost closed.
```
