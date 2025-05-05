# !!! WORK IN PROGRESS !!!

Plugins can be used to add features to the Xyna Modeller. It’s possible to either use the ones provided with Xyna or create own plugins.

A plugin can add a new section to the Factory Manager or introduce custom functionality to the Process Modeller.

## Using an existing plugin

Plugins are distributed as part of an [[Application]]. To install a plugin, it’s sufficient to import the corresponding Application and restart the GUI in the browser.

The following screenshot shows the plugin for OAS Imports in the Factory Manager:

<img width="1042" alt="OAS Import" src="https://github.com/user-attachments/assets/cc6c45f2-c3fb-4f90-bd3d-dd7518918916" />

## Implementing a new plugin

Creating a plugin involves two main steps:
1. Registering the plugin
2. Implementing the GUI

### Registering the plugin
New plugins must be registered in Xyna via the `PluginManagement` class in the `ZetaFramework` application. A recommended way to implement a plugin is by creating a new [[Workspace]] with `ZetaFramework` as a dependency (see [[Workspace Management|Workspace Management in the Factory Manager]] for details) and registering the plugin in the code of a new [[Service Group]] within that Workspace. This way, the Service Group can also contain further Services to be used in the implementation of the plugin. Alternatively, it's also be possible to register a plugin via the implementation of a [[Filter]] instead of a Service Group.

New plugins must be registered via the `PluginManagement` class in the ZetaFramework application. A recommended approach is:
1. Creating a new Workspace that depends on `ZetaFramework` (see [[Workspace Management|Workspace Management in the Factory Manager]] for details)
2. In that Workspace, adding a new Service Group (or, alternatively, a Filter)
3. Registering/unregistering the plugin in the Service Group
4. Making sure the deployment order is correct

It’s best practice to register the plugin in `onDeployment()` and unregister it in `onUndeployment()`, ensuring the plugin is available during the lifetime of the Service Group (or Filter).

The following example shows how to add a Plugin that creates a new section for the Factory Manager.

```java
[…]
import xmcp.forms.plugin.Plugin;
[…]

public class DataTypeRoleServicesServiceOperationImpl implements ExtendedDeploymentTask {
  […]

  public void onDeployment() throws XynaException {
    […]
    xmcp.forms.plugin.Plugin plugin = createPlugin();
    xmcp.forms.plugin.PluginManagement.registerPlugin(plugin);
    […]
  }

  public void onUndeployment() throws XynaException {
    […]
    xmcp.forms.plugin.Plugin plugin = createPlugin();
    xmcp.forms.plugin.PluginManagement.unregisterPlugin(plugin);
    […]
  }

  private Plugin createPlugin() {
    String entryName = "Role Usage Violations";

    RuntimeContext rtc = getOwnRtc();
    Plugin.Builder plugin = new Plugin.Builder();
    plugin.navigationEntryLabel(entryName);
    plugin.navigationEntryName(entryName);
    plugin.definitionWorkflowFQN("xmcp.dtroles.fman.GetViolationsDefinition");
    plugin.pluginRTC(rtc);
    plugin.path("manager");

    return plugin.instance();
  }

  private RuntimeContext getOwnRtc() {
    ClassLoaderBase clb = (ClassLoaderBase) getClass().getClassLoader();
    Long revision = clb.getRevision();

    return RuntimeContextService.getRuntimeContextFromRevision(new IntegerNumber(revision));
  }

  […]
}
```

The members of `Plugin` have the following meaning:
* `navigationEntryLabel` Label of the entry in the GUI
* `navigationEntryName` Name of the entry
* `definitionWorkflowFQN` The FQN of the Workflow that is used via [Workflow-defined UI](https://github.com/Xyna-Factory/xyna-zeta/wiki/Workflow%E2%80%90defined-UI) to define the GUI for the plugin
* `pluginRTC` The [[Runtime Context]] from which `definitionWorkflowFQN` is to be executed
* `path` Defines the path in Xyna where the plugin is to be shown. For details, see the following section.

This will make a plugin available in Xyna after you restart the GUI.

#### Plugin Path

The member `path`, specified in the `Plugin.Builder` object, defines where a plugin is to be shown. It can be on of the following:
* `manager` The plugin is shown as a new section in the Factory Manager

* Plugins for sections of the Process Modeller:
  * `modeller/datatype` A new tab is shown when editing a Data Type in the Process Modeller
    * `modeller/datatype/documentation` Shown in the the documentation area of a Data Type
    * `modeller/datatype/methods` Member methods section
      * `modeller/datatype/methods/documentation` Documentation area of the methods
      * `modeller/datatype/methods/implementation` Implementaiton area of the methods
    * `modeller/datatype/members` Member variables section
      * `modeller/datatype/members/documentation` Documentation area of the member variables

  * `modeller/exception` New tab in Exception Types
    * `modeller/exception/documentation` Documentation area of a Execption Type
    * `modeller/exception/members` Member variables section
      * `modeller/exception/members/documentation` Documentation area of the member variables

  * `modeller/servicegroup` New tab in Service Groups
    * `modeller/servicegroup/documentation` Documentation area of a Service Group
    * `modeller/servicegroup/methods` Methods section
      * `modeller/servicegroup/methods/documentation` Documentation area of the methods
      * `modeller/servicegroup/methods/implementation` Implementaiton area of the methods
  * `modeller/workflow` Plugin for Workflows
    * `modeller/workflow/mapping` Plugin for Mappings in Workflows

#### Ensuring availability of Plugin Management
To make sure the Plugin Management is deployed at the time the Service Group (or Filter) with the plugin is deployed, an `AdditionalDependency` meta tag has to be added to the XML:

```xml
<DataType xmlns="http://www.gip.com/xyna/xdev/xfractmod" Version="1.8" TypeName="DataTypeRoleServices" TypePath="xmcp" Label="Data Type Role Services" IsAbstract="false">
  […]
  <Service Label="ConstraintMgmt" TypeName="ConstraintMgmt">
    <Meta>
      <AdditionalDependencies>
        <Datatype>xmcp.forms.plugin.PluginManagement</Datatype>
      </AdditionalDependencies>
    </Meta>
    […]
  </Service>
</DataType>

```

### Implementing the GUI
The GUI components of a plugin are to be implemented via [Workflow-defined UI](https://github.com/Xyna-Factory/xyna-zeta/wiki/Workflow%E2%80%90defined-UI). The Workflow being called is defined in the registration of the plugin (for details, see above):

```java
private Plugin createPlugin() {
  […]
  Plugin.Builder plugin = new Plugin.Builder();
  plugin.definitionWorkflowFQN("xmcp.dtroles.pmod.GetRoleDefinition");
  plugin.path("modeller/datatype");
  […]

  return plugin.instance();
}
```

The corresponding Workflow could look something like this:

<img width="1920" alt="WF to define Plugin for Data Type Modeller" src="https://github.com/user-attachments/assets/f5cb5d48-d85f-40ad-b05e-a401aa0ce2d3" />

This would give you a new section for Data Types in which you can set whether it is used for the backend or the frontend:

<img width="769" alt="DT Modeller Plugin" src="https://github.com/user-attachments/assets/43de972e-c2c5-42c2-8fca-8c3bf105233b" />