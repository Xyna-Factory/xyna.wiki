A _Data Type_ is an [[XMOM Object]] that declares properties and actions for a specific kind of data. Data Types are attached to [[Parameters|Parameter]], which describe the signature (input and output) of some [[Modeling Blocks]] like [[Services|Service]], [[Mappings|Mapping]] or [[Conditional Branchings|Conditional Branching]]. In detail a Data Type consists of the following elements:
* _Base Type_: The Base Type is another Data Type from which the given Data Type inherits the implementation. It is an optional element.
* _Member Variables_: [[Member Variables|Member Variable]] define the properties of a Data Type. They can be either a simple type, like a string or a number, or a complex type, which is another Data Type.
* _Instance Services_: [[Instance Services|Instance Service]] define the actions of a Data Type. These Services can be used as regular [[Modeling Blocks]] inside the [[Xyna Process Modeller]] or with [[Formula Modeling]]. The distinctive feature of this kind of Service is the awareness of a certain instance of the corresponding Data Type. Therefore the first input [[Parameter]] in the Services's signature is always dedicated to this instance. In another words: Instance Services operates in the context of a certain Data Type instance.


There are following special types of Data Types:
* _[[Exception Type]]_: An Exception Type is a special Data Type for [[Error Handling purposes|Error Handling]]. It describes a specific kind of fault and is used to define, what kind of exceptions might happen during processing a Service or to [[throw|Throw]] or [[catch|Catch]] such an exception.
* _[[Storable]]_: A Storable is a Data Type with Base Type _xnwh.persistence.Storable_. Its instances represent an existing fragment of data in some sort of data store, like a database. There exist simple operations to [[store|Store Storable]], [[query|Query Storable]] and [[delete|Delete Storable]] those virtual objects in the real data store. By defining a Storable-based Data Type the corresponding data store will be configured automatically and accordingly to work with data fragments that are equivalent to the structure of Member Variables of the Storable.

Like other XMOM Objects Data Types can be modeled inside the Xyna Process Modeller. This modeling is described below. Beside regular Data Types Exception Types and Storables offers more modeling possibilities, which are not described here. Therefore please review the detailed description of [[how to model a Storable|Storable#Creating a Storable]] or [[Exception Type]].

## Create a Data Type
Once created, Data Types can usually come into action and be re-utilized in a variety of processes. To provide the necessary [[Modeling Blocks]] for modeling the processes, it is essential to be able to create new Data Types in a simple way.
With the Xyna Process Modeller, new Data Types, which are immediately available for further modeling, can be created directly. For this purpose, proceed as follows:

### Create an Empty Data Type
A Data Type can either be created by the _New Document_ symbol ![New Document](images/Toolbar_Icon_New.svg) in the left [[icon bar|Data Type Icon Bar]]  or by [[conversion of a Prototype Data Type|Prototype Data Type#Convert into a Data Type]].

### Name the Data Type
Specify the _Label_ (_Name_ is generated automatically and is used to identify the Data Type in its [[Function Group]]) and _Path_ (oriented by the structure [[Department.Section.FunctionGroup]]). The label should be given in an user-friendly and functional way. 
<br />Please note: As per convention, Data Type Labels should begin with a capital letter.

### Classification as Abstract
If needed, classify the Data Type as _abstract_ (in the sense of implementation, independent of the abstractness of Prototype Data Types which are used for Rapid Prototyping).

### Add a Documentation
Add a _Documentation_ to the Data Type to describe its purpose.

### Add a Base Type
If needed, add a _Base Type_. If the newly created Data Type shall inherit the implementation from an already existing Data Type, the Base Type can be added via drag & drop. Alternatively, a drop-down menu opens by clicking into the _Base Type_ field, via which the required Base Type can be selected. In the considered example, a Data Type _Dunning State_ without Base Type would be created first, followed by two new Data Types _Dunning Is Active_ and _Dunning Is Not Active_ to which the type _Dunning State_ is assigned as Base Type.

===Add Member Variables===
If needed, add [[Member Variables|Member Variable]]. New member variables can either be added via drag & drop (for complex, i.e. already existing modeled Data Types) or via the _plus_ symbol next to _Variables_. By selecting the Member Variable, a detail window is opened in which the particular Member Variable can be edited by adjusting _Label_, _Type_, _Documentation_ and whether it is a list or not. The label should be given in an user-friendly and functional way. To remove a Member Variable, select it and press <kbd>Del</kbd>.

Please note: The order of Member Variables can be changed by dragging an item to the desired position.


### Instance Services
A datatype can define _Instance Services_, a subcategory of [[Services|Service]] that takes an instance of the datatype as first argument. See [[Instance Service]] for details.

### Save and Deploy
Save and deploy the Data Type via the _Deployment_ symbol ![deploy](images/Toolbar_Icon_Deploy.svg) in the left icon bar (<kbd>Ctrl+Shift+D</kbd>). From now on, this Data Type is part of the [[XMOM]], so it can be found inside the [[Factory Navigation]], it can be [[searched|Search]] for and so on. As for Data Types, there is no differentiation between saving and deployment. Created Data Types are immediately available and can be integrated into executable processes.

## Edit a Data Type
You can open Data Types from nearly wherever they are displayed or even used as Parameters, e.g. from inside of a Workflow, out of the Factory Navigation or the Search area of the Xyna Process Modeller. To open and edit a Data Type, open its [[context menu|Context Menu]] (double or right click on it) and select _Open in new Tab_. 

## Move or Rename a Data Type
A Data Type can be renamed from inside the Factory Navigation by using the Data Type's context menu and choosing _Move/Rename_. The following dialog will guide through this process.

With this action, all references to the moved object will be adjusted. After the action has finished, a report will show information on the modifications done.

## Remove a Data Type
To remove a Data Type, you have to open its context menu (double or right click) inside of the Factory Navigation and Search area and select _Delete from XMOM_.


## See Also
* [[Data Type Icon Bar]]
* [[Exception Type]]
* [[Eclipse]]
* [[https://en.wikipedia.org/wiki/Integrated_development_environment Wikipedia:Integrated development environment]]
