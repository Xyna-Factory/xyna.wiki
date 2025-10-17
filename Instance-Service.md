An _Instance Service_ can be seen as an action of a [[Data Type]]. For that reason, Instance Services can only be [[defined|Data Type#Add Instance Services]] as a part of a specific Data Type. Like any other [[Service]] an Instance Service can be used as [[Modeling Block|Modeling Blocks]] inside of [[Workflows|Workflow]].

Instance Services can be realized as a [[Coded Service]] or as a [[Workflow]]. If realized as a Coded Service the modeling of the Instance Service leads to the [[modeling of a Coded Service|Coded Service#Create a Coded Service]]. If realized as Workflow, the Instance Service simply references an existing Workflow with a matching signature.

If the Instance Service shall not or later (in an inheriting Data Type) be realized, it can be declared as _abstract_. If the Data Type's Base Type already defines Instance Services, there is the possibility to override inherited Instance Services. This leads to [[Dynamic Polymorphism]].

## Create an Instance Service
Add an [[Instance Services|Instance Service]] via the _plus_ symbol next to _services_. To remove an Instance Service, select it and press <kbd>Del</kbd>. Instance Services can be used for [[Workflow modeling|Modeling]], the same way as other Services.
<br />
The signature of Instance Services can be modeled analogously to other Services. First, select the instance service from the list. The type of implementation of Instance Services can be configured in four different ways, which are explained in the following:
* _Abstract_: Such an Instance Service is not executable. If a Datatype has at least one abstract service, it has to be abstract as well.
* Instance Services as _Java Coded Service_: This means that the Instance Service is implemented in [[Java]]. Analogous to Coded Services, the implementation can either be realized as Code Snippet or via an external Java project. The creation of an external Java project is described [[below|Instance Service#Download a Java Template]].
* Instance Services as _Python Coded Service_: Provide a Python implementation for the service. Besides providing the code snippet directly, it is possible to download a template and upload python code files that can be referenced. See the [[Python Code Snippets]] page for more details.
* Instance Services as _Reference_ to a Workflow: Instance Services can also be realized via modeled Workflows. However, only Workflows with the proper signature can be utilized. Take care that the Data Type containing the Instance Service always appears as first Input Parameter of the Workflow to be referenced .<br />If you select _Reference_, a drop-down menu, from which you can select the to be utilized Workflow, is activated by clicking inside of the input field.

Please note: In case of inheritance (i.e. the Base Type already defines Instance Services), there is the possibility to override transmitted Instance Services. By clicking on the inherited Instance Service, an input mask opens in which you have to select "override". After that, the usual mask for entering the implementation type opens (see above). Alternatively, the service can be dragged into the _overridden services_ list.

### Download a Java Template
In order to implement the modeled Instance Services of a Data Type, a [[Java Template]] can be generated and downloaded using the _Download Template_ symbol ![Download Template](images/Toolbar_Icon_InsertTemplate.svg) in the left icon bar. The created zip file in this process (wait for the _Download was successful_ message, the process might take up to a minute) contains a Java Project ready to be edited and implemented in an external [https://en.wikipedia.org/wiki/Integrated_development_environment Integrated development environment (IDE)] e.g. [[Eclipse]] ([[Import Java Template into Eclipse|Eclipse#Import Java Template]]).

Please note: To generate the Java project via [[CLI]], execute the command <code>buildserviceprojectjava</code> for the concerned Data Type.

## Move or Rename an Instance Service
An Instance Service can be renamed from inside the [[Factory Navigation]] by using the Service's [[Context Menu|context menu]] and choosing _Move/Rename_. The following dialog will guide through this process.

With this action, all references to the moved object will be adjusted.

## Remove an Instance Service
To remove an Instance Service, you have to open its Data Type and remove it from there.


## See Also
* [[How to create a Data Type|Data Type#Create a Data Type]]
* [[Define an Instance Service|Data Type#Add Instance Services]]
* [[Data Type]]
* [[Service]]