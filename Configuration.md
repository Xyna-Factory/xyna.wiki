This page explains how xyna can be configured. After an overview of what configuration is
available where, mechanisms to configure xyna in a container environment are described.

## General
There are two major kinds of configuration:
* Configuration passed as command line arguments to the java process
* Storables

The first kind of configuration can be found in /etc/opt/xyna/environment/black_edition_001.properties.
It contains properties to set heap and stack sizes and allows to pass additional configuration to the java process.

Storables are the abstraction used by xyna for persistent data. They are configured to persistencelayer instances
using the registertabel cli-command. You can print the current table configuration with the listtableconfig cli-command.
There are four different connection types. Every storable can use a different persistencelayer instance for each type.
The most commonly used connection types are DEFAULT and HISTORY. Xyna provides XML-persistencelayer instances for both
connection types. xml_0 handles the DEFAULT connection type and writes files in storage/defaultDEFAULT, while xml_4 is used
for the HISTORY connection type and write to storage/defaultHISTORY. Filenames correspond to the tablename.
You can define additional XML persistencelayer instances and configure them to use difference directories.

## Container
In a container environment, you can mount XML files directly to the location where xyna expects them. Use additional XML
persistencelayer instances to differentiate between files that are provided from outside the container and files baked in to
the image. 

The xynabase image provides additional support for selected tables to provide configuration more granually. Instead of mounting
the entire xml file, you can specify environment variables and mount files containing only the configuration you want to set.
The environment variables follow a pattern: One variable points to the xml file to modify (e.g. IPADDRESS_XMLFILEPATH) and the second
points to a directory containing the values to set (e.g. IPADDRESS_MOUNTDIRECTORY). Files in the mount directory follow the format of
<identifier>.<key> and contain only the value to set. For instance, config for the localhost ip would result in the following files:
* localhost.id
* localhost.ip
* localhost.documentation

with the content of `localhost`, `127.0.0.1` and `example`, respectively.

The following tables are supported:
```
table: internetaddress
identifier: id
environment variables: IPADDRESS_XMLFILEPATH, IPADDRESS_MOUNTDIRECTORY
keys: id, ip, documentation
You can modify and add entries.
```
```
table: factorynode
identifier: name
environment variables: FACTORYNODE_XMLFILEPATH, FACTORYNODE_MOUNTDIRECTORY
keys: name, description, instanceId, remoteAccessType, remoteAccessSpecificParams
You can modify and add entries.
```

```
table: pooldefinition
identifier: poolname
environment variables: POOLDEFINITION_XMLFILEPATH, POOLDEFINITION_MOUNTDIRECTORY
keys: type, size, user, password, retries, params, validationinterval, connectstring
You can modify entries. The password will be encrypted.
```

```
table: triggerinstance
identifier: <revision>_<triggerinstancename>
environment variables: TRIGGERINSTANCE_XMLFILEPATH, TRIGGERINSTANCE_MOUNTDIRECTORY
keys: startparameter, state
You can modify entries.
```

```
table: userarchive
identifier: username
environment variables: USERARCHIVE_XMLFILEPATH, USERARCHIVE_MOUNTDIRECTORY
keys:  role, password, creationData, locked, domains, failedLogins, passwordChangeDate, passwordChangeReason
You can modify or create entries.

If passwords are set, the following additional system properties and files may be used to configure password generation behavior:
environment variable XYNAPROPERTIES_MOUNTDIRECTORY has to be specified
the following files need to exist in $XYNAPROPERTIES_MOUNTDIRECTORY and contain valid values:
* xyna.xfmg.xopctrl.usermanagement.login.hashalgorithm.propertyvalue
* xyna.xfmg.xopctrl.usermanagement.login.rounds.propertyvalue
* xyna.xfmg.xopctrl.usermanagement.login.staticsalt.propertyvalue
* xyna.xfmg.xopctrl.usermanagement.persistence.hashalgorithm.propertyvalue
* xyna.xfmg.xopctrl.usermanagement.persistence.rounds.propertyvalue
* xyna.xfmg.xopctrl.usermanagement.persistence.salt.length.propertyvalue
```
```
table: xynaproperties
identifier: propertyname
environment variables: XYNAPROPERTIES_XMLFILEPATH, XYNAPROPERTIES_MOUNTDIRECTORY
keys: propertyvalue
You can modify and create entries.
```