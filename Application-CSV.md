
The application "CSV" contains tools to export and import XMOM objects into CSV strings.

# Example 1

Create a XMOM datatype "test.csv.CsvLineObject", with three String attributes "Attribute1", "Attribute2", "Attribute3".

## Workflow

### Template
* Create a Document template section in the workflow which contains the following text:
```
attribute1,attribute2,attribute3
a1,a2,a3
b1,b2,b3
c1,c2,c3
```

### Mapping
* Output: xfmg.xfctrl.datamodel.csv.parameter.CSVParameter
* Attribute Mappings:
  * Header = "paths"
  * Separator = ","

### Mapping
* Output: test.csv.CsvLineObject (Empty object)

### Service Call
* xfmg.xfctrl.datamodel.csv.CSVDatamodelServices.readCSVDocument
  * Drag-n-Drop the datatype "test.csv.CsvLineObject" on the input parameter "Row Type Template"

### Service Call
* xfmg.xfctrl.datamodel.csv.CSVDatamodelServices.writeCSVDocument


The readCSVDocument service call will create a XMOM list with three objects of type test.csv.CsvLineObject, each for one line in the CSV document, with the attribute values taken from the CSV line.

The writeCSVDocument service call will recreate the original CSV document from the XMOM list.



# Example 2

Create the following XMOM datatypes:

### test.csv.types.TreeLevel3
* Attribute leafValueC1: String
* Attribute leafValueC2: String

### test.csv.types.TreeLevel2
* Attribute leafValueB1: String
* Attribute leafValueB2: String
* Attribute children: test.csv.types.TreeLevel3

### test.csv.types.TreeLevel1
* Attribute leafValueA1: String
* Attribute leafValueA2: String
* Attribute children: test.csv.types.TreeLevel2


## Workflow

### Document template section:
```
meta,leafValueA1,leafValueA2,children[.leafValueB1,children[.leafValueB2,children[.children[.leafValueC1,children[.children[.leafValueC2
root=test.csv.types.TreeElement,a1,a2,,,,
children[0]=test.csv.types.TreeLevel2,,,b1,b2,,
children[0].children[0]=test.csv.types.TreeLevel3,,,,,c1,c2
children[0].children[1]=test.csv.types.TreeLevel3,,,,,c3,c4
root=test.csv.types.TreeElement,a3,a4,,,,
children[0]=test.csv.types.TreeLevel2,,,b3,b4,,
children[0].children[0]=test.csv.types.TreeLevel3,,,,,c5,c6
children[1]=test.csv.types.TreeLevel2,,,b5,b6,,
children[1].children[0]=test.csv.types.TreeLevel3,,,,,c7,c8
```


### Mapping
* Output: xfmg.xfctrl.datamodel.csv.parameter.CSVParameter
* Attribute Mappings:
  * Header = "paths"
  * Separator = ","

### Mapping
* Output: test.csv.types.TreeLevel1 (Empty object)

### Service Call
* xfmg.xfctrl.datamodel.csv.CSVDatamodelServices.readCSVDocument
  * Drag-n-Drop the datatype "test.csv.types.TreeLevel1" on the input parameter Rowtypetemplate
