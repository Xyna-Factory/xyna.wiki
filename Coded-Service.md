[[images/ModelingBlock_CodedService.png|thumbnail|right|312px|<strong>Figure 1: </strong> Coded Service]]
[[images/Modeling_CodedService.png|thumbnail|right|312px|<strong>Figure 2: </strong> Modeling a Coded Service]]

A _Coded Service_ is an [[XMOM Object]] and can be used as a [[Modeling Block|Modeling Blocks]] of a [[Workflow]]. It is part of a [[Service Group]] and is a [[Java]] implementation of a [[Service]] in contrast to a realization as a [[Workflow]].

### Distinguish from an Instance Service
Both the Coded Service and the [[Instance Service]] can be implemented as Java code, while the Instance Service can also be implemented as a Workflow or abstract and is part of and works on a [[Data Type]]. If implemented as Java code the Instance Service can be modeled the same way as the Coded Service. In the text below only Coded Services are mentioned, but most of the points can be adopted to Java-based Intance Services.

## Create a Coded Service
In order to model new Coded Services in [[Xyna Process Modeller]] (cf. fig. 2), the following steps have to be executed:

### Create an Empty Coded Service
In order to create a Coded Service, one must first create a new Service Group or open an existing one.
Inside the Service Group Modeller, a new Coded Service is created by clicking the plus Icon next to Services.

### Name the Service
In the header region of the new Coded Service, you can set the ''Label'' of the service. The label should be given as an user-friendly and functional name.

### Add Input and Output Parameters
Arbitrary [[Parameters|Parameter]] can be assigned to the Service by dragging them into the _Input Parameter_ or _Output Parameter_ box. If you need a Parameter to be a list, open its [[context menu|Context Menu]] (double or right click on it) and select _Convert into list_ (_Convert into single_, respectively).

### Add Throws Parameter
Existing modeled Exception Types can be assigned to the Service by dragging them into the _Throws Parameter_ box. By doing so the modeling user expresses that this kind of _Exception_ might occur during [[execution|Execution]] of this Coded Service. This provides an opportunity for [[Error Handling]] if this Coded Service is used as Modeling Block inside a Workflow. Therefore these exceptions can be [[catched|Catch]] and handled by an separate process.

### Specify a Code Snippet
The Code Snippet specifies the behavior of the Service during runtime.

Usually the implementation of the Service Group should be used. To generate a corresponding Code Snippet, click on _Template Call_. This generates a fitting Code Snippet automatically, e.g.
<code>xprv.XCtx.SubscriberProvisioningImpl.confirmSubscriber(subscriberID);</code>

Please note: For minimalistic Services or for testing and demonstration purposes, a short snippet of Java code may be entered, which is executed during process execution. However the Code Snippet is not designed for implementing complex functionality in the Service. A complete implementation of the Service outside of the Code Snippet is recommended, e.g. by using an external [https://en.wikipedia.org/wiki/Integrated_development_environment Integrated development environment (IDE)] e.g. [[Eclipse]] ([[Import Java Template into Eclipse|Eclipse#Import Java Template]]).

### Make the Service Abortable
The check mark at _Is abortable_ marks a Coded Service as abortable. This means that the downloaded Java Template for implementing the Service includes a method to define the behavior of the Service when aborted during runtime.

### Deploy the Service
To store the Coded Service and to make changes taking effect, deploy the Service using the _Deployment_ symbol ![deploy](images/Toolbar_Icon_Deploy.svg|24px) in the left icon bar. The Deployment can only be executed successfully, if the library used in the Code Snippet of the Service was uploaded to the Service Group.

Please note: Deploying a single Coded Service actually deploys the whole Service Group, the Coded Service is defined in.

## Edit a Coded Service
You can open Coded Services from nearly wherever they are displayed, e.g. from inside of a Workflow, out of the [[Factory Navigation]] or the [[Search area|Search]] of the Xyna Process Modeller. To open and edit a Coded Service, open its context menu (double or right click on it) and select _Open in new Tab_.

Services with multiple output values return a _Container_ Object. Use _XynaObjectList_ for list entries.

Example: To create a List of _Text_ Objects: 
<code>XynaObjectList listOfText = new XynaObjectList(Text.class);</code>

## Move or Rename a Coded Service
A Coded Service can be renamed from inside the Factory Navigation by using the Service's context menu and choosing _Move/Rename_. The following dialog will guide through this process.

With this action, all references to the moved object will be adjusted.

## Remove a Coded Service
To remove a Coded Service, you have to open its service group and press the ![Delete](images/Button_Delete.svg|24px) icon next to it.


## See Also
* [[Service Group]]
* [[Instance Service]]
* [[Eclipse]]
* [[https://en.wikipedia.org/wiki/Integrated_development_environment Wikipedia:Integrated development environment]]
