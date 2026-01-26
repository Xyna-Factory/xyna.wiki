
The application "CSV" contains tools to export and import XMOM objects into CSV strings.

# Example

Create a XMOM datatype "test.csv.CsvLineObject", with three String attributes "Attribute1", "Attribute2", "Attribute3".

## Workflow

### Template:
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
** Header = "paths"
** Separator = ","

### Mapping
* Output: test.csv.CsvLineObject (Empty object)

### Service Call
* xfmg.xfctrl.datamodel.csv.CSVDatamodelServices.readCSVDocument
* Drag-n-Drop the datatype "test.csv.CsvLineObject" on the input parameter "Row Type Template"

### Service Call
* xfmg.xfctrl.datamodel.csv.CSVDatamodelServices.writeCSVDocument


The readCSVDocument service call will create a XMOM list with three objects of type test.csv.CsvLineObject, each for one line in the CSV document, with the attribute values taken from the CSV line.

The writeCSVDocument service call will recreate the original CSV document from the XMOM list.

