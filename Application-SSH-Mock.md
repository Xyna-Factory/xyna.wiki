

The "SSHMock" application provides functionality to use the Xyna Factory as a ssh server and simulate the behaviour of shell commands. It is especially intended to create mocks for devices like routers which have to be accessed and configured via ssh. 

This application is based on the [SSHServer application](Application-SSHServer).

The following examples provide a very simple ssh server with mocked shell commands "hello", "get-status", and "exit".

## Example Datatype: test.ssh_mock.service.SimpleMockedDevice
* BaseType: xact.ssh.mock.MockedDevice
* Overriden Services:
  * createBehavior: Reference to test.ssh_mock.wfs.CreateBehavior
  * disconnect: Reference to test.ssh_mock.wfs.Disconnect
  * specialRequest: Reference to test.ssh_mock.wfs.SpecialRequest
  * unknownCommand: Reference to test.ssh_mock.wfs.UnknownCommand


## Example Workflow: test.ssh_mock.wfs.CreateBehavior

### Workflow Input:
* test.ssh_mock.service.SimpleMockedDevice
* xact.ssh.server.SSHSession


### Template
* Create a Document template section in the workflow which contains the following text:
```
QM:
A:Welcome to simple mocked device.
P:Enter command: ### 

Q:hello
A:how-do-you-do

Q:exit
X:do-exit

QP:get-status\s+(\w+)
X:status
```
* Note: For an explanation of the syntax see below (QA syntax).

### Mapping
* Output: xact.ssh.server.enums.NewlineCRLF

### Mapping
* Input: xact.ssh.server.SSHSession
* Input: xact.ssh.server.enums.NewlineCRLF
* Output: xact.ssh.server.SSHSessionCustomization
* Attribute Mappings:
  * identifier = SSHSession.localHost
  * newline = NewlineCRLF
  * errorPrefix = "Error: "

### Workflow Output:
* xact.templates.Document
* xact.ssh.server.SSHSessionCustomization


## Example Workflow: test.ssh_mock.wfs.Disconnect

### Workflow Input:
* xact.ssh.mock.MockedDevice
* xact.ssh.server.SSHSession

### Mapping
* Output: xact.ssh.mock.SessionStoreParameter

### Workflow Output:
* xact.ssh.mock.SessionStoreParameter



## Example Workflow: test.ssh_mock.wfs.SpecialRequest

### Workflow Input:
* test.ssh_mock.service.SimpleMockedDevice
* xact.ssh.server.SSHSession
* xact.connection.Command
* xact.ssh.mock.result.ExecutionResult

### Conditional Branching
* Condition: ExecutionResult.type = ?

#### Condition value = "do-exit"

##### Mapping
* Output: xact.ssh.mock.result.ExitResult

#### Condition value = "status"

##### Mapping
* Input: xact.connection.Command
* Input: xact.ssh.mock.result.ExecutionResult
* Output: xact.ssh.mock.result.ResponseResult
* Attribute Mappings:
  * response = concat("status ", ExecutionResult.parameter["0"] , " ok")
  * prompt = "### "

#### Condition default

##### Mapping
* Output: xact.ssh.mock.result.UnknownRequestResult

### Workflow Output:
* xact.ssh.mock.result.Result


## Example Workflow: test.ssh_mock.wfs.UnknownCommand

### Workflow Input:
* test.ssh_mock.service.SimpleMockedDevice
* xact.ssh.server.SSHSession
* xact.connection.Command

### Conditional Choice:
* Condition: (xact.connection.Command.content = null) OR (length(xact.connection.Command.content) < "1")

#### Case true

##### Mapping
* Output: xact.ssh.mock.result.ResponseResult
* Attribute Mappings:
  * response = ""
  * prompt = "### "

#### Case false

##### Mapping
* Output: 

##### Mapping
* Output: xact.ssh.mock.result.UnknownRequestResult

### Workflow Output:
* xact.ssh.mock.result.Result


## Example Workflow: test.ssh_mock.wfs.SimpleReceivedInit

### Workflow Input:
* xact.ssh.server.SSHSession

### Mapping
* Output: test.ssh_mock.service.SimpleMockedDevice

### Workflow Call:
* xact.ssh.mock.wfs.SSHMockInit


### Workflow Output:
* xact.connection.Response
* xact.ssh.server.SSHSessionCustomization


## Example Trigger and Filter Instances

To enable a ssh session, instances of SSHTrigger and SSHFilter need to be deployed. In the following example, the trigger and filter instances are deployed from the command line. Use the same workspace which contains the workflows above.

```
./xynafactory.sh deploytrigger -workspaceName <your-workspace> -triggerName SSHTrigger -triggerInstanceName ssh_trigger_1 \
 -startParameters port=2222 shell=true ordertype_init=test.ssh_mock.wfs.SimpleReceivedInit \
 ordertype_exec=xact.ssh.mock.wfs.SSHMockExec ordertype_close=xact.ssh.mock.wfs.SSHMockClose

./xynafactory.sh deployfilter -workspaceName <your-workspace> -triggerInstanceName ssh_trigger_1 \
 -filterName SSHFilter -filterInstanceName ssh_filter_1
```

## Example Session

With the datatype, workflows, trigger and filter deployed as shown above, an example session might look like this:

```
ssh -p 2222 myuser-1@localhost
Welcome to simple mocked device.
Enter command: ### hello
how-do-you-do
Enter command: ###
###
### hello
how-do-you-do
Enter command: ### do-stuff
Error:  Unknown command " do-stuff"
###
### get-status device_1
status device_1 ok
### get-status device_2
status device_2 ok
###
### exit
Connection to localhost closed.
```

## QA Syntax
As seen in the example above, to describe the mocked shell commands, the SSHMock application uses a text document with a special configuration language.

Each line starts with a line-type token, followed by a colon (':'). The rest of the line can remain empty or contain arbitrary text, called line-content below.

Consecutive lines form a group which each could be described as a question-answer sequence, or a shell-command with its output.

Each group starts with a question line-type (either Q, QM, or QP) and includes all following line-types until it stops before the next question line-type.

Each given input string incoming via ssh (the "command") tries to match a group by matching its question line-type. If the group is matched, the following lines are processed.

Among the possible line-type tokens are the following:

* QM: Question with message of the day. If followed by a line with line-type A, the line-content of that will set the "message of the day" displayed at the start of a session. If followed by a line with line-type P, that line will set the shell prompt. Line-content here should stay empty.

* Q: Question. If followed by a line with line-type A, it describes a question-answer behaviour, like a shell command with hardcoded constant output. The question matches if the line-content exactly equals the ssh input string. After that the line-content of the line with line-type A is displayed.

* QP: Question pattern. The line-content defines a regular expression (in Java-Pattern syntax). The question matches if the pattern is matched by the ssh-input. If the pattern defines groups, the matched group strings will be made accessible for processing to a following line with line-type X (see below).

* P: Prompt. Used to set the shell prompt in a group starting with QM (see above).

* A: Answer. See QM and Q above.

* X: Execution. The line-content is interpreted as an operation-name which needs to be defined in the SpecialRequest-method of the xact.ssh.mock.MockedDevice-subtype (see example above). The result datatype provided in that method describes the behaviour and output of the matched group.
