
# Create Mock Device Type
For the example below to work, you first need a datatype that implements the abstract parent type "xact.connection.DeviceType".

Create a new datatype with label (for this example) "Mock Device Type", path "test.device", and base type "xact.connection.DeviceType".

Override all methods; those with output value boolean need to just return true, the other method with output values just return the matching input parameter.


# Example Workflow: Open Telnet Connection

### Mapping
* Output: xact.telnet.TelnetConnectionParameter
* Attribute Mappings:
  * host := \<ip address you want to connect to>
  * port := \<port you want to connect to>

### Mapping
* Input: xact.telnet.TelnetConnectionParameter
* Output: xact.telnet.TelnetConnection
* Attribute Mappings:
  * connection parameter := input TelnetConnectionParameter

### Service Call
* xact.telnet.TelnetConnection -> Connect
* (To close the connection in case of errors, override the compensation with a service call to xact.telnet.TelnetConnection -> Disconnect)

### Mapping
* Output: list of xact.connection.ConnectionTypeSpecificExtension

### Mapping
* Input: list of xact.connection.ConnectionTypeSpecificExtension
* Output: test.device.MockDeviceType
* Attribute Mappings:
  * connection type specific extension := input list ConnectionTypeSpecificExtension

### Mapping
* Output: xact.telnet.TelnetSendParameter

### Mapping
* Output: xact.templates.PlainText

### Service Call
* xact.telnet.TelnetConnection -> Read login result

### Service Call
* xact.telnet.TelnetConnection -> Disconnect

