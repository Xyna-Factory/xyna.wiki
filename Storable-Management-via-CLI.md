[[CLI]] commands corresponding to the [[Storable]] management operations: 

### Show the mapping of XMOM Storables
This includes the corresponding ODS storable with it's extensions:
```bash
 ./xynafactory.sh listxmomodsnames [-applicationName <arg>] [-c] [-fqDatatypeName <arg>] [-v] [-versionName <arg>] [-workspaceName <arg>]
```
 
### Redefine the ODS storable name
This includes the corresponding XMOM Storable or its extensions:
```bash
./xynafactory.sh setxmomodsname [-applicationName <arg>] -fqDatatypeName <arg> [-fqPath <arg>] [-odsName <arg>] [-path <arg>] [-versionName <arg>] [-workspaceName <arg>]
```
There are two major scenarios, where ODS mappings are changed:
* change of the table name in the underlying database: Use `-fqDatatypeName` and `-path` option and provide the table name for `-odsName` option
* change of the column name in the underlying database: Use without `-path` option and provide the column name for `-odsName` option

**Hint**: Looking into `storage/defaultHISTORY/xmomodsmapping.xml` can give a good blueprint on how the option arguments will look like

### Evaluate SELECT/DESCRIBE statements on warehouse tables
```bash
./xynafactory.sh sql [-ConnectionType <arg>] -Statement <arg>
```

<!-- [[Category:Managing & Configuration]] -->
