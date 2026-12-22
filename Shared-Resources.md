# Shared Resources

_Shared Resources_ in Xyna Factory enable synchronization of distributed state, such as unique IDs, vetos and capacities, across multiple factory instances.

## Concepts

- **SharedResourceDefinition**: Defines the kind of shared resource (e.g., ID, Veto, Capacity).
- **SharedResourceSynchronizer**: Handles synchronization logic for a resource type.
- **SharedResourceManagement**: API for managing shared resources, loading and configuring synchronizers to resource types.

## Dynamically Loaded Synchronizers

Synchronizers are implemented as plugins loaded at factory startup from the _sharedresourcesynchronizers_ folder. Each synchronizer type is located in its own subfolder with a jar containing the implementation and a manifest specifying the factory class that instantiates the synchronizer.

The jar must start with the name of the subfolder.
The manifest entry `Xyna-SharedResourceSynchronizer-Factory-FQN` specifies the fully qualified name of the factory class instantiating the synchronizer.

**Example:**

A synchronizer for SQL-based synchronization might be located in `sharedresourcesynchronizers/sqlsharedresourcesynchronizer/sqlsharedresourcesynchronizer-1.0.0.jar` with a manifest entry:
```
Xyna-SharedResourceSynchronizer-Factory-FQN: com.gip.xyna.xnwh.sharedresources.synchronizers.sqlsharedresourcesynchronizer.SqlSharedResourceSynchronizerFactory
```

**List available synchronizer types**

To list loaded synchronizer types and their configuration parameters, run the following CLI command:
```
./xynafactory.sh listsharedresourcesynchronizertypes
```


**Instantiate a synchronizer**

To instantiate a synchronizer run the following CLI command
```
./xynafactory.sh instantiatesharedresourcesynchronizer -startOption [Start, Stop, NextStart] -instanceName [instanceName] -synchronizerType [synchronizerType] -configuration [key=value]
```

**Options:**
- `startOption`: Whether to start the synchronizer immediately (`Start`), not start it (`Stop`), or start it with the next factory start (`NextStart`). Default is `Stop`.
- `synchronizerType`: The type of synchronizer to instantiate, as listed by `listsharedresourcesynchronizertypes`.
- `instanceName`: A unique name for the synchronizer instance.
- `configuration`: Optional key=value pairs for synchronizer configuration parameters, specific to the synchronizer type.

**Example:** 
```
./xynafactory.sh instantiatesharedresourcesynchronizer -startOption Start -instanceName sqlsynchronizer -synchronizerType SQLSharedResourceSynchronizer -configuration tablename=testtable url=jdbc:mariadb://localhost:3306/xyna username=xyna password=example connections=3
```

**List synchronizer instances**

To show all instantiated synchronizer instances run the following CLI command:
```
./xynafactory.sh listsharedresourcesynchronizerinstances
``` 

**Configure a shared resource type to use the synchronizer**

To configure a shared resource type to use a synchronizer instance, run the following CLI command:
```
./xynafactory.sh configuresharedresourcetype -resourceType [resourceType] -synchronizerInstance [instanceName]
```
**Options:**
- `resourceType`: The name of the shared resource type to configure (e.g., `xyna.idgeneration`, `xyna.veto`).
- `instanceName`: The name of the synchronizer instance to use for this resource type.

*Requires a factory restart to take effect.* 

**Delete a configuration**

To delete the synchronizer configuration for a shared resource type, run the following CLI command:
```
./xynafactory.sh configuresharedresourcetype -d -resourceType [resourceType]
```

**Options:**
- `resourceType`: The name of the shared resource type to delete the configuration for.

**List configured shared resource types**

To list all shared resource types and their configured synchronizer instance (if any), run the following CLI command:
```
./xynafactory.sh listsharedresourcetypes
```

## Synchronizing IDs

ID generation can be configured to use shared resources to allocate unique blocks of IDs per realm. The synchronizer ensures no overlap across distributed factory instances.

```
./xynafactory.sh configuresharedresourcetype xyna.idgeneration sqlsynchronizer
```

## Synchronizing Vetos

[[Vetos|Veto]] can be configured to use a synchronizer to ensure consistent veto management across distributed factory instances. 

```
./xynafactory.sh configuresharedresourcetype xyna.veto sqlsynchronizer
```

## Synchronizing Capacities

[[Capacities|Capacity]] can be configured to use a synchronizer to ensure consistent capacity management across distributed factory instances.

```
./xynafactory.sh configuresharedresourcetype xyna.capacity sqlsynchronizer
```

## Synchronizing Cronlikeorders

[[CronLikeOrders|Cron-like-Order]] can be configured to use a synchronizer to ensure only one factory instance tries to start a cronLikeOrder.
The cronlikeorder table is still used, so it has to be configured to the same physical table for all participating factories.

```
./xynafactory.sh configuresharedresourcetype xyna.cronlikeorder sqlsynchronizer
```

## Synchronizing Orderbackup

The orderinstancebackup can be configured to use a synchronizer to ensure orders that were suspended due to a factory shutdown are resumed.
The orderbackup table is still used, so it has to be configured to the same physical table for all participating factories.

```
./xynafactory.sh configuresharedresourcetype xyna.orderbackup sqlsynchronizer
```

## See also
[[Shared Resource Version Update|Shared-Resource-Version-Update]]