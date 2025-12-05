
# Create Mock Device Type
For the example below to work, you first need a datatype that implements the abstract parent type "xact.connection.DeviceType".

Create a new datatype with label (for this example) "Mock Device Type", path "test.device", and base type "xact.connection.DeviceType".

Override all methods; those with output value boolean need to just return true, the other methods with output values just return the matching input parameter.


# Example Workflow: Copy File to Remote Host with SCP

### Mapping
* Output: base.Host
* Attribute Mappings:
  * hostname := \<IP address you want to connect to>

### Mapping
* Output: base.Credentials
* Attribute Mappings:
  * username := \<username>
  * password := \<password>

### Mapping
* Output: base.File
* Attribute Mappings:
  * path := \<path of the file you want to copy by scp>

### Mapping
* Output: base.File
* Attribute Mappings:
  * path := \<destination path for the file on the remote host>

### Service Call
* xact.ssh.SSHFileTransfer -> SCP To Remote Host
* (Make sure to check that parameters source file and target file are connected to the correct mappings.)


# Example Workflow: Execute Shell Command on Remote Host with SSH

### Mapping
* Output: xact.ssh.No
* Output: xact.ssh.Password

### Mapping
* Input: xact.ssh.No
* Input: xact.ssh.Password
* Output: xact.ssh.SSHConnectionParameter
* Attribute Mappings:
  * host := \<Ip address or hostname you want to connect to>
  * username := \<username>
  * password := \<password>
  * host key checking := input No
  * Attribute Mappings:uthentication modes[0] := input Password
  * session connection timeout in milliseconds := 5000
  * key algorithms := \<if necessary, add key algorithms here. In the test were added: ssh-ed25519, ecdsa-sha2-nistp384, ecdsa-sha2-nistp256, ssh-rsa-cert-v01@openssh.com >

### Mapping
* Input: xact.ssh.SSHConnectionParameter
* Output: xact.ssh.SSHShellConnection
* Attribute Mappings:
  * connection parameter := input SSHConnectionParameter

### Service Call
* xact.ssh.SSHConnection -> Connect
* To close the connection in case of errors, override the compensation area with xact.ssh.SSHConnection -> Disconnect

### Mapping
* Output: xact.connection.Command
* Attribute Mappings:
  * content := \<the shell command you want to execute on the remote host, for example: 'echo "test ssh 1" > /tmp/test_ssh_1.out'

### Mapping
* Output: xact.ssh.SSHSendParameter
* Output: xact.templates.PlainText
* Output: test.device.MockDeviceType


### Service Call
* xact.ssh.SSHConnection -> Send and Receive


### Service Call
* xact.ssh.SSHConnection -> Disconnect
