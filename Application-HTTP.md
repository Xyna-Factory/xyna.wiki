
# Create a HTTP Trigger
* In Xyna Factory Manager, click the "Trigger" submenu. Make sure a line that begins with "Http" is displayed (otherwise, check if the Http application is imported yet). Click the "+" button on the right end of the line to create a new trigger instance, with parameters:
  * Trigger instance name: Choose a name for your new trigger instance here.
  * Runtime Context: The name of the workspace you want to use.
* Click the "+"-button to right of "Startparameter", in the field "parameter" select "port", and in "value" the HTTP port you want to use for your tests (for example 9020).
* Then click "Deploy trigger".


# Create a HTTP Filter
The trigger you created above already listens at HTTP port 9020, but does nothing yet if it receives incoming requests. For that you need a filter.
* In Xyna Factory Manager, click the "Filter" submenu. Click the "+" button in the line that starts with "HTTPForwardingFilter", and set the parameters:
  * Filter instance name: Choose a name.
  * Runtime Context: The name of the workspace you want to use, preferably the same one you used for the trigger above.
  * Trigger instance name: The trigger instance name you chose above.
* Then click "Deploy Filter".


# Example Workflow: Receive HTTP from Filter
Open an empty workflow, save it (for example) as label = "Receiver from Filter WF 1", package "test.http".

This is the workflow that will be called by the filter. It must implement a complicated signature with lots of parameters. However, there is a simple workaround: Just drag-and-drop "xact.http.example.HTTPForwardingFilterInterface" into the empty workflow, and copy its input and output parameters by drag-and-drop into the input and output parameters of the workflow. 

(Be careful that the order of parameters is not changed.)

Then delete again the call to "xact.http.example.HTTPForwardingFilterInterface" in this workflow.

### Mapping
* Input: xact.templates.Document
* Output: xact.templates.Document
* Attribute Mappings:
  * text := concat("My answer to: ", input Document.text)
  * (The concat()-function is inserted by pressing the letter "K" in an edit-mode Mapping line.)

### Mapping
* Output: xact.http.enums.statuscode.OK

### Mapping
* Output: xact.http.Header


The workflow-outputs Document and Header will have an ambiguity, you need to manually connect them to the Mappings (not the workflow input).


# Create an Order Type for the Filter Call
* The HTTPForwardingFilter automatically tries to start a workflow when it receives an incoming message. However, it does not know the name of the actual workflow you created above; instead it starts a so-called order type with a generic name that contains the port you chose for the trigger above. This order type needs to be connected with the receiver workflow you created above.
* In Xyna Factory Manager, click the "Order Types" submenu.
* Click the "+" button in the upper right corner to create a new order type.
* For "name", insert "xact.http.ProcessHTTPRequest.port=\<port>", so in our example with port 9020 it would be "xact.http.ProcessHTTPRequest.port=9020".
* For "Workspace / Application", insert again your workspace name.
* For "Execution Destination", insert the name of the Receiver-Workflow you created above (test.http.ReceiverFromFilterWF1).
* Click "Add" to create the order type.


# Example Workflow: Send HTTP
Open an empty workflow, save it (for example) as label = "Test HTTP Send and Receive 1", package "test.http".

This workflow will send a Http post message to port 9020 and then display the answer it receives. 

(The answer comes from the trigger-filter pair and the receiver workflow created above.)

### Mapping
* Output: xact.http.ConnectParameterHostPort
* Attribute Mappings:
  * Host := "localhost"
  * Port := "9020"

### Service Call
* xact.http.HTTPService.Get HTTP Connection
  * Override the compensation area and insert there another service call to close the connection also in case of errors: xact.http.HTTPConnection.Close Connection

### Mapping
* Output: xact.templates.Document
* Attribute Mappings:
  * text := "my request message 1"

### Mapping
* Output: xact.http.enums.httpmethods.POST

### Mapping
* Output: xact.http.Header

### Mapping
* Input: xact.http.Header
* Input: xact.http.enums.httpmethods.POST
* Output: xact.http.SendParameter
* Attribute Mappings:
  * URL-path.Path := "/test1"
  * HTTP Methd := input POST
  * Header := input Header

### Service Call
* xact.http.HTTPService.Send Document

### Service Call
* xact.http.HTTPService.Receive Document

### Service Call
* xact.http.HTTPConnection.Close Connection

If you start the workflow, and the trigger and filter as well as the receiver-workflow are all deployed, you should see as output of the "Receive Document" step the text "My answer to: My request message 1"

