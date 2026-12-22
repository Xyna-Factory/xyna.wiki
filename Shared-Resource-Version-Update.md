Shared Resources support coordinated access to resources between multiple factories. Every Shared Resource Type has a version. A factory can work with either one or two versions for any type. This page describes how to update from one version to the next.

### finding version information
Calling `./xynafactory.sh listsharedresourcetypes` lists available Shared Resource Types together with the versions that are currently supported. Unversioned means that only the initial version is supported and there is no second version to update to. Shared Resource Types with two supported versions show both and if compatibility mode is enabled.

### Compatibility mode
If a Shared Resource Type is configured to a Shared Resource Synchronizer and has compatibility mode active
* new instances of the shared resource will be created using the old version
* old versions read from the persistence will be stored in the old version
* new versions read form the persistence will be stored in the new version

You can switch compatibility mode by calling `./xynafactory.sh configuresharedresourcetype`. You do not need to specify the Shared Resource Synchronizer Instance if the resource is already configured.

### How to update to a new version
To safely update from one version of a Shared Resource Type to the next, follow these steps. You can change one factory at a time to keep the application available during the update.
* Roll out the new version where the previous current version becomes the old version. Set compatibility to true so Shared Resource Instances remain compatible between factories running the new version and factories still running the old version
* After all factories have been updated, switch compatibility mode off. New Resource Instances will be written in the new version and old version Instance will be updated when accessed
* Update Shared Resource Instances with the old format. To make sure all instances are updated, run `./xynafactory.sh migratesharedresourceversion` on one factory. This command can be run repeatedly. After all Shared Resource Instances are updated and factories only write the new version, the update is complete.

**Important:** Finish the first step on all factories before starting with the second step. Once you turn off compatibility mode on a factory, new version records will be written and those cannot be read by factories that do not have the new definition.
Don't omit the last step. Not leaving old entries behind is important for the next update.

**Tip:** When configuring Shared Resource Synchronizer Types, make use of the `compatibilityModeEnv` parameter. It allows you to change the compatibility mode while the factory is not running.