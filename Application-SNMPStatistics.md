
The application "SNMPStatistics" is used to get statistics information of a running Xyna Factory via SNMP protocol.

## Initial configuration

* Enable the trigger instance "SNMP" (on port 5999) from the application "SNMPStatistics".

* Enable the filter instance "SNMPStatisticsFilter" of the filter "snmpstat" from the application "SNMPStatistics".


## Usage
This example was tested on an ubuntu docker container with packages snmp and snmpd installed, and 172.18.0.3 as the ip of eth0. 

You can get the statistics information for the Xyna Factory on the CLI like this:
 
    snmpwalk -v2c -c public 172.18.0.3:5999 1.3.6.1.4.1.28747.1.11.4.2


### Possible OIDs
* "1.3.6.1.4.1.28747.1.11.4.2": Information about the Java VM that Xyna is running on.
* "1.3.6.1.4.1.28747.1.11.4.3": Information from Xyna order archive.
* "1.3.6.1.4.1.28747.1.11.4.4": Generic information about the running Xyna Factory 
* "1.3.6.1.4.1.28747.1.11.4.5": Information about Xyna Factory nodes (if present).

