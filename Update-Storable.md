The Update service of the service group _xnwh.persistence.PersistenceService_ is a coded service which is used to perform an SQL update command on specific attributes of a Xyna [Storable](https://github.com/Xyna-Factory/xyna/wiki/Storable) instance. Dragging a Store Storable into a [Workflow](https://github.com/Xyna-Factory/xyna/wiki/Workflow) you can configure an existing instance of [Data Type](https://github.com/Xyna-Factory/xyna/wiki/Data-Type) xnwh.persistence.Storable that shall be updated during the Workflow's execution.

## Add an Update to the Workflow
To insert the Update service into a Workflow, enter the string "update" in the [Search Panel](https://github.com/Xyna-Factory/xyna/wiki/Search) on the right and drag the element named "PersistenceServices.Update" out of the search result area.

## Configure an Update
The Update service has three [Input Parameters](https://github.com/Xyna-Factory/xyna/wiki/Input-Parameter):
* _Storable_: Parameter for the Storable instance that shall be updated. You can configure the values of the instance inside of a [Mapping](https://github.com/Xyna-Factory/xyna/wiki/Mapping) or by [setting a constant](https://github.com/Xyna-Factory/xyna/wiki/Workflow#Set-Constants), for example.
* Selection mask:
    * Root type: [FQN](https://github.com/Xyna-Factory/xyna/wiki/Fully-Qualified-Name) of the Storable datatype known to the Xyna Factory.
    * Columns: This parameter is used to define the columns that shall be updated. Add one list element for each column you want to update and set its value to the variable name of the respective [Member Variable](https://github.com/Xyna-Factory/xyna/wiki/Member-Variable).
Syntax: For a top level Member Variable named _member_ use _%0%.member_; for attributes of complex members or lists use _%0%.complexMember.attribute_ or _%0%.list[].attribute_, respectively. (Beware: You have to give the index for every single list element, unless you want to overwrite the whole list with the value of _list[0]_, like this: _%0%.list["1"].attribute_. If you desire that all list elements are updated with their respective values (given by the passed Storable instance), you can achieve this, for instance, by building the _columns_ object within a foreach loop.)
* _Update parameter_: These parameters define how to deal with [historization](https://github.com/Xyna-Factory/xyna/wiki/Storable#Historization) and meta data at storage.
    * _Historize previous object_: Can take the values true or false and indicates whether an already existing version of the passed instance shall be historized (backed up). The existing instance will then be marked as obsolete (Current Version Flag = false) and the new instance will be marked as current (Current Version Flag = true). The default setting is false (i.e. Historize previous object = false would override an existing instance, that would no longer be available then).
Please note: Only takes effect for Data Types flagged as Use historization (cf. [Historization](https://github.com/Xyna-Factory/xyna/wiki/Storable#Historization)).
    * _Keep meta field data_: Can take the values true or false. This field specifies if meta data (e.g. Historization Time Stamp), which are normally assigned automatically, shall explicitly be overridden with own data. The default setting is false (for an example see [this section](https://github.com/Xyna-Factory/xyna/wiki/Store-Storable#Example-for-Keep-Meta-Field-Data) in the [Store](https://github.com/Xyna-Factory/xyna/wiki/Store-Storable) article).

## See Also
* [Store Storable](https://github.com/Xyna-Factory/xyna/wiki/Store-Storable)
* [Query Storable](https://github.com/Xyna-Factory/xyna/wiki/Query-Storable)
* [Delete Storable](https://github.com/Xyna-Factory/xyna/wiki/Delete-Storable)
* [Storable](https://github.com/Xyna-Factory/xyna/wiki/Storable)
* [Sevice](https://github.com/Xyna-Factory/xyna/wiki/Service)