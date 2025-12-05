
# Create Xyna Properties
For the example below to work, you first need to define several Xyna Properties.

In the Factory Manager, open the submenu "Xyna Properties" and add the following Xyna Properties (if they are not present yet):
* Key = velocity.parser.pool.size, Value = 5
* Key = xact.acs.velocity.aliases, Value = ""


# Create a new TemplateInputData-datatype
You need to create a new datatype that has as base type "xact.templates.TemplateInputData". 

Label and path you can choose freely, in this example we use "Template Input Data Impl 1" and "test.velocity".

Add a variable with name "var1" to the datatype. (You could choose any other name, but remember that this variable will be mapped to the variables in the velocity template, [see below], so you would need to replace "$var1" there with your actual variable name from the datatype).


# Example Workflow: Evaluate Apache Velocity Template

### Mapping
* Output: test.velocity.TemplateInputDataImpl1
* Attribute Mappings:
  * var1 := "Is ok!"

### Mapping
* Output: xact.templates.VelocityTemplate
* Attribute Mappings:
  * template := "Template test value = '$var1'"

### Service Call
* xact.templates.VelocityService -> evaluate Template

If you execute the workflow, in the output of the evaluate-template step you should see the value "Template test value = 'Is ok!'"

