The examples below use the public SNMP server "demo.pysnmp.com".

## Configuration
The examples have been tested on an ubuntu docker container with packages snmp and snmpd installed, and 172.18.0.3 as the ip of eth0.

NOTE: Before Xyna 10.8.0.0, it may be necessary to add a permission like this to the Xyna Factory's server.policy file:

    permission java.net.SocketPermission "*:161", "accept, listen, connect, resolve";


## Example workflow: SNMP Get

### Mapping
* Output: xact.snmp.OID
* Attribute Mappings:
  * oID = "1.3.6.1.2.1.1.1.0"

### Mapping
* Output: xact.snmp.SNMPConnectionDataV2c
* Attribute Mappings:
  * host.hostname = "demo.pysnmp.com"
  * port.Value = "161"
  * Community = "public"

### Mapping
* Input: xact.snmp.OID
* Output: List of xact.snmp.VarBinding
* Attribute Mappings:
  * [0].OID = OID

### Service Call
* xact.snmp.commands.SNMPService.get


## Example workflow: SNMP Walk

### Mapping
* Output: xact.snmp.OID
* Attribute Mappings:
  * oID = "1.3.6.1.2.1.1"

### Mapping
* Output: xact.snmp.SNMPConnectionDataV2c
* Attribute Mappings:
  * host.hostname = "demo.pysnmp.com"
  * port.Value = "161"
  * Community = "public"

### Service Call
xact.snmp.commands.SNMPService.SNMPWalk


## Handling SNMP Trap

### Triggers and Filters

* Create a instance of the trigger "SNMP" from the application "SNMP" with the start parameters:
eth0,5998

* Create a new instance of filter "SNMPTrapFilter" on that trigger instance you just created on port 5998.



### Example Workflow: test.snmp.HandleSnmpTrapImpl

The workflow gets the following signature:
* Input parameter: base.IPv4
* Input parameter: xact.snmp.OID
* Input parameter: List of xact.snmp.VarBinding

The rest of the workflow can be left empty for the sake of this example.

### Ordertype "xact.snmp.HandleTrap"
The SNMPTrapFilter, on receiving an incoming snmp trap, will try to start an order of ordertype "xact.snmp.HandleTrap". That ordertype does not exist yet, it needs to be created manually, and can be mapped to any Xyna workflow with the correct signature of input parameters. 

We will use the workflow we just created above:

In the Xyna Factory Manager, open the tap "Order Types", and create a new ordertype  with "Name" = "xact.snmp.HandleTrap", and "Execution Destination" = "test.snmp.HandleSnmpTrapImpl".

### CLI example

Execute the following CLI command:

    snmptrap -v2c -c public 172.18.0.3:5998 '' 1.3.6.1.4.1.8072.2.3.0.1 1.3.6.1.4.1.8072.2.3.2.1 i 123456

You should see in the Xyna Process Monitor that an order of type "xact.snmp.HandleTrap" (mapped to "test.snmp.HandleSnmpTrapImpl") was started and received the input parameters from your CLI command.

