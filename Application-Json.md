

The application "Json" contains tools to export and import XMOM objects from JSON strings.

# Example

Create the following XMOM datatype:

### test.csv.types.TreeElement
* Attribute leafValue: String
* Attribute children: List of test.csv.types.TreeElement


## Workflow

### Template
* Create a Document template section in the workflow which contains the following text:
```
{
    "children" : [
      {
          "leafValue" : "B1"
        },
      {
          "children" : [
            {
                "leafValue" : "C1"
              },
            {
                "leafValue" : "C2"
              }
          ],
          "leafValue" : "B2"
        }
    ],
    "leafValue" : "A1"
  }
```

### Mapping
* Output: test.csv.types.TreeElement (Empty object)

### Service Call
* xfmg.xfctrl.datamodel.json.JSONDatamodelServices.parseObjectFromJSON
  *  Drag-n-Drop the datatype "test.csv.types.TreeElement" onto the second input parameter and the output parameter.

### Service Call
* xfmg.xfctrl.datamodel.json.JSONDatamodelServices.writeJSON
  *  Drag-n-Drop the datatype "test.csv.types.TreeElement" onto the input parameter.


The parseObjectFromJSON service call will create an XMOM object of type test.csv.types.TreeElement with values and child elements filled corresponding to the JSON-String above.

The writeJSON service call with use that obejct as input to transform it back into a JSON string, recreating the original JSON document.

