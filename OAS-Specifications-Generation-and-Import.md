## Content

This page provides an overview of the process of generating applications from OAS conform specifications and importing them into Xyna.
1. [Process Overview](#process-overview)  
2. [Prerequisites](#prerequisites)
3. [Import and Override Process](#import-and-override-process)  
3.1. [Intergrated process in OAS Importer dialog](#intergrated-process-in-oas-importer-dialog)  
3.2. [Process involving Process Modeller](#process-involving-process-modeller)  
## Process Overview

Below you can find an overview of the import process of a specification file.
The specification must either be a YAML or JSON file.
In the first step the generator reads the specification file and generates one or multiple applications, which are imported into Xyna automatically.
Once all applications have been generated and imported into Xyna, several steps have to be performed manually to implement business logic and to expose the api.

![OpenApi Generator](https://github.com/Xyna-Factory/xyna/assets/152617491/efa88e5b-b524-430f-973c-4f5eee285607)

In this tutorial we use a minimalist Xyna Ping Service api for clarity:

<details>
<summary>xyna_ping_v1.2.yaml</summary>

```
openapi: 3.0.3
info:
  title: Xyna Ping Service
  description: |
      Services for testing the availability of the system
  version: "1.2"
tags:
- name: XynaPing
servers:
- url: https://serverRoot/pingservice/
paths:
  /ping:
    get:
      tags:
      - XynaPing
      summary: Ping Service
      parameters:
        - name: input
          in: query
          description: Optional Input
          required: false
          schema:
            type: string
      responses:
        '200':
          description: Created
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ResultObject'
        '404':
          description: Not Found
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error'
        '500':
          description: Internal Server Error
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error'
    post:
      tags:
      - XynaPing
      summary: Ping Service
      requestBody:
        description: The specification to be imported with control parameters
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/PingBody'
        required: true
      responses:
        '200':
          description: Created
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ResultObject'
        '404':
          description: Not Found
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error'
        '500':
          description: Internal Server Error
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error'
components:
  schemas:
    PingBody:
      type: object
      properties:
        inputStr:
          type: string
          description: Just an input body that is used as return value
    ResultObject:
      type: object
      properties:
        outputStr:
          type: string
          description: output object
    Error:
      required:
      - code
      type: object
      properties:
        code:
          type: string
          description: HTTP Error Code
        reason:
          type: string
          description: Explanation of the reason for the error which can be shown to a client user.
        message:
          type: string
          description: More details and corrective actions related to the error which can be shown to a client user.
```

</details>

## Prerequisites

The generator is contained in the application "OAS_Base". 
This application has to be imported into Xyna first. 
If you already have the application file, you can import it via the tab "Applications" in the Xyna Factory Manager GUI, using the button  "Import Application...".
Alternatively, the OAS_Base application is also included in the xyna-factory delivery bundle. You can find instructions to install the application on the [installation page](https://github.com/Xyna-Factory/xyna/wiki/Installation#oas_base).


## Import and Override Process
There are two ways to import the `.yaml` specification file and overwrite it's methods. The legacy path involves the Process Modeller and it's functionality to override the generated data type with methods.
The alternative is to only use the OAS Import dialog and override the data type directly from there.

In case special features like capturing responses and simulating responses are needed, please refer to the import options on the CLI: [OAS-Client-Mock-and-Data-Capture](https://github.com/Xyna-Factory/xyna/wiki/OAS-Client-Mock-and-Data-Capture).

### Intergrated process in OAS Importer dialog
#### Step 1 - Import OAS/TMF specification file
<img alt="OAS_Import" src="https://github.com/user-attachments/assets/120fb634-02d0-43be-a69d-9d9bb5f363c3" />
This step will generate Xyna objects following the provided specification file.

1. Select the Factory Manager and open the *OAS Import* plugin
2. Select *Generate and Import OAS Application* button to open the importer menu
3. Upload the specification `.yaml` file from disk
4. Choose, which applications should be generated. When acting as a provider and client, all three apps can be choosen
5. Define, which runtime context should be generated, usually *Application*
6. Start the generation process

#### Step 2 - Create a new workspace for the implementation
<img alt="WS" src="https://github.com/user-attachments/assets/41d91a43-c1a3-470d-9067-73f1d3bdf37a" />
As the API specification will be strictly divided from the actual implementation a new workspace has to be generated.

1. Filter for your specification and select it
2. Choose an existing workspace or provide a completely new name
3. Set and create the workspace

#### Step 3 - Derivation of the abstract API Data Types
<img alt="datatype" src="https://github.com/user-attachments/assets/d1eb54aa-9a83-4339-bdf4-297a10574f52" />
For an actual implementation the generated data type has to be overridden. This can be achieved by defining an implementation data type in the workspace:

1. Define a Label for the derived data type
2. Define a path for the derived data type
3. Create the implementation data type
The data type will be created in the workspace from step 2.

#### Step 4 - Creating endpoint skeleton
<img alt="methods" src="https://github.com/user-attachments/assets/8653386e-95bc-4992-984f-aa027adc1e00" />
After these steps the OAS Import status will be *incomplete*, because all the endpoint implementations are missing. To fix this, *manage* everyendpoint and either reference an existing workflow, which fits to the endpoint signature are create a new one by defining the label and the path.

Once this is done for every endpoint, the OAS Impport status will change to *Complete* and will indicate that an empty endpoint implementation was created.
<img alt="finalLink" src="https://github.com/user-attachments/assets/beadea96-5703-49b5-a4be-b8f0aa07ee1f" />
Now the methods can be fully implemented by switching to the workspace from step 2 in the Process Modeller. This can be postponed to later, as the skeleton of the methods is enough to progress with the remaining steps.

#### Step 5 - Trigger and filter deployment

Finally, we need to expose the api and make Xyna listen to incoming requests.
Xyna can react to external signals or requests via triggers and filters.
A Trigger implements an interface and can listen on a server socket for incoming requests.
For each request an event is created.
The trigger then calls the filters connected to it.
Filters take over the handling and dispatching of the events, usually by calling a Xyna-workflow.
(For more information, please have a look at the wiki pages [Trigger](https://github.com/Xyna-Factory/xyna/wiki/Trigger) and [Filter](https://github.com/Xyna-Factory/xyna/wiki/Filter)).

Generated provider applications contain an OAS filter that calls the workflows labelled "Endpoint".
As an example, the following image shows the endpoint workflow for the request "GET /ping".
The generated endpoint workflow contains pre- and post-processing steps as well as decode and encode steps for parsing and validation of the request and the response.
Your implementation workflow is called in the third step.

![endpoint_workflow](https://github.com/user-attachments/assets/152c61cc-dd52-4a63-9a8f-5762713232c2)

Deploy new trigger and filter instances:

1. Navigate to the Factory Manager and click on the tab "Trigger".
You should see the Http trigger, which is part of the Http application.
Click the plus button to deploy a new trigger instance.
![deploy_trigger](https://github.com/user-attachments/assets/453451b9-ddef-463a-b8fe-8974510137ce)
2. In the dialog window set a trigger instance name and set the workspace that contains your implementation as runtime context.
You can optionally add a description.
Click the plus button to add a new start parameter.
Select the parameter "port" and set a port for the trigger, e.g. 4246.
Use the image below to verify whether your settings are correct and hit "Deploy Trigger".
![trigger_dialog](https://github.com/user-attachments/assets/e963a7ad-3dbc-424a-b174-32ade64051c6)\
Check that the trigger instance is enabled, which is indicated by a "play" symbol next to the name.

3. Open the tab "Filter".
There should be an OAS Filter which is part of the generated provider application, in this case "Xyna_Ping_Service_Provider".
Click the plus button to deploy a new filter instance.
4. Enter a name for the filter instance and set the workspace with your implementation as runtime context.
Select the name of the trigger instance you just deployed to register this filter instance with the trigger instance.
You can add a description which is optional.
Compare your settings with those in the image below and click "Deploy Filter".\
![filter_dialog](https://github.com/user-attachments/assets/1dd32218-7756-49bd-9fe3-372b9c41255f)\
As before, check that the filter instance is enabled.

#### Step 6 - Testing

If you followed the steps in this tutorial, you should now be able to send requests to the api implemented in Xyna. This can be tested with a simple curl request. If you are on the same machine on which Xyna is running on, just execute:
```bash
$ curl localhost:4246/pingservice/ping
```
Use the correct port of your trigger instance.
With the implementation provided above, the return message looks like this:
```bash
{
    "outputStr" : "ping successful"
  }
```
If the query parameter for this endpoint is specified, the value is passed through to the output:
```bash
$ curl localhost:4246/pingservice/ping?input="Hello"
```
```bash
{
    "outputStr" : "Hello"
  }
```
You can also see in the Process Monitor that the endpoint workflow *xmcp.oas.provider.xynaPing.wf.GETPingEndpoint* is executed for each request.

### Process involving Process Modeller
#### Step 1 - Import OAS/TMF Specification File

The figure below shows the import mask for OAS/TMF specification files.

![oas_import_tab](https://github.com/user-attachments/assets/0dbb7eca-5d1d-4f22-910a-ab7f0c6147ae)

The generation and import process can be started by navigating to the tab "OAS Import" on the left-hand side in the Xyna Factory Manager GUI.
To start the import process click the button "Generate and Import OAS Applications" in the top right-hand corner, which opens an import dialog window.
Here you can upload your specification file. Keep the default options for the other settings and click "Start generation and Import" to start the import process.
Once the process has started you can safely close the dialog window.

Check the table if the import was successful.
You might need to refresh the table via the button in the top right-hand corner.
After the import process has completed successfully, three applications are available in Xyna:

* __Data Model Application__: contains Xyna datatypes for every object defined in the specifications schema section
![data_model_app](https://github.com/user-attachments/assets/eee40561-49ef-4b56-978d-51a0ce2944ad)
* __Provider Application__: contains the "OAS Filter" instance, the api path instance datatypes, the response/request data types and the endpoint workflows
![provider_app](https://github.com/user-attachments/assets/e04ba01e-62ec-4702-a6c9-8c0fca85437a)
* __Client Application__: contains request/response data types and request workflows for the case Xyna acts as a client
![client_app](https://github.com/user-attachments/assets/8ac9012f-9cb5-442a-a63b-e59e1eb1b3e2)

#### Step 2 - Create a new workspace for the implementation

As you saw in the previous step, the generated content is imported into applications by default.
Applications in Xyna are readonly.
With our generator we follow the approach to keep the generated content strictly separated form the implemented business logic.
Therefore, the next step is to create a workspace that will be used for your implementation workflows.
Inside the "Factory Manager" GUI click on the tab "Workspaces", which can be found on the left hand side.
Now click on the plus button in the top right corner to create a new workspace, see image below.

![new_workspace](https://github.com/user-attachments/assets/b88952ce-5f46-4aba-8a2e-06d7753579b3)

Give it a descriptive name related to your application.
In this example we want to implement the provider application workflows, so the name of the workspace could be "Xyna Ping Service Provider Impl".
The newly created workspace contains nothing and has no dependencies except for the "Processing" application.
To be able to use the Objects from the generated Applications in your workspace, you have to add the correct dependency manually, in this case the generated provider application "Xyna_Ping_Service_Provider".
Click the name of the workspace and then "Manage..." and add the application as dependency.

The result should look like in the image below:

![workspace_dependencies](https://github.com/user-attachments/assets/ebb8bdc3-0a7b-489f-b3b0-1eef396b21ee)

#### Step 3 - Derivation of the abstract api data types

The import process generates abstract api data types which contain the methods your api will expose.
These methods correspond to the defined methods and paths within your specification file (e.g. GET /ping) and are grouped according to the names given under the keyword "tags".
For every tag defined in your specification file, one api datatype is created inside Xyna.
These abstract data types are needed to dispatch incoming requests at runtime to the implemented business logic.

1. Switch to the Process Modeller inside the Xyna GUI.
First, change the active Workspace to the one you created in step 2 via the button in the top right-hand corner.
Click the search button on the right (magnifier) and search for "XynaPing Api" and open the data type with a double click.
This is the generated api data type.
You have to create a derived data type that you can modify.
Copy the fully qualified name (FQN), see image below.
![api_data_type](https://github.com/user-attachments/assets/0407dec1-820f-489f-8536-9931382eb3f8)
1. Then, click on the "new file" symbol in the top left corner to create a new object and choose "Data Type". Paste the FQN into the field "Base Type".
1. Fill in the field "Label" using the same label that is used for the abstract datatype and append "Impl". This is of course not strictly necessary, but it is good practice have to a clear naming convention to keep track of the data types.
1. Fill in the field "path", e.g. with "oas.impl".
Again, use a naming scheme that helps you to organize implemented data types and workflows.
1. Hit the top cog symbol in the upper left corner to deploy the data type.
The result should look like this:
![derived_data_type](https://github.com/user-attachments/assets/ff65ca33-42b2-4dd5-8b7f-f1595d049142)

#### Step 4 - Implementing the endpoints

The services of the derived data types must be overridden by your manual implementation.
Let's implement the endpoint "GET /ping" as an example.

1. Click on the path instance service under "Inherited Services" and hit the button "Override".
The service is now listed under "Overridden Services".
1. Switch to the "Implementation" tab and set the "Implementation Type" to "Reference".
A Plus symbol should appear:
![create_reference](https://github.com/user-attachments/assets/88dd69ec-7789-4819-a0eb-482eeb0baf19)
1. Clicking on the plus symbol "Open new workflow with matching signature" opens a new blank workflow with the correct signature (inputs/outpus) for the manual implementation workflow.
Leave the derived datatype open in the background.
1. Implement the method.
An example implementation may look as follows:
![implementation_workflow](https://github.com/user-attachments/assets/4e08507d-4813-4831-a3b5-95372d91c5cb)
The image shows a simple example implementation that checks if the query parameter of this endpoint is present in the request and copies the value to the output string of the response.
If no value was given, the message "ping successful" is returned instead.
An implementation workflow must return one of the generated response data types for this endpoint.
In the implementation above, only "GET /ping Response 200 OK" is used.

    *Please note*: In more complex workflows, like database operations, file input/output, or connections to other devices, a workflow may throw different types of exceptions on errors. It is important to ensure that each implementation workflow handles all exception types, except for "Exception" and "Server Exception" to preserve the correct signature of the overridden service.

1. When the workflow is finished click on the cog symbol to save and deploy the workflow. Enter a descriptive name and path for the workflow.
1. Switch back to the derived datatype and click in the field "Reference". Select the workflow you just deployed.
1. Deploy the derived datatype and repeat steps (1) to (6) for all the services you want to implement.

#### Step 5 - Trigger and filter deployment

Finally, we need to expose the api and make Xyna listen to incoming requests.
Xyna can react to external signals or requests via triggers and filters.
A Trigger implements an interface and can listen on a server socket for incoming requests.
For each request an event is created.
The trigger then calls the filters connected to it.
Filters take over the handling and dispatching of the events, usually by calling a Xyna-workflow.
(For more information, please have a look at the wiki pages [Trigger](https://github.com/Xyna-Factory/xyna/wiki/Trigger) and [Filter](https://github.com/Xyna-Factory/xyna/wiki/Filter)).

Generated provider applications contain an OAS filter that calls the workflows labelled "Endpoint".
As an example, the following image shows the endpoint workflow for the request "GET /ping".
The generated endpoint workflow contains pre- and post-processing steps as well as decode and encode steps for parsing and validation of the request and the response.
Your implementation workflow is called in the third step.

![endpoint_workflow](https://github.com/user-attachments/assets/152c61cc-dd52-4a63-9a8f-5762713232c2)

Deploy new trigger and filter instances:

1. Navigate to the Factory Manager and click on the tab "Trigger".
You should see the Http trigger, which is part of the Http application.
Click the plus button to deploy a new trigger instance.
![deploy_trigger](https://github.com/user-attachments/assets/453451b9-ddef-463a-b8fe-8974510137ce)
2. In the dialog window set a trigger instance name and set the workspace that contains your implementation as runtime context.
You can optionally add a description.
Click the plus button to add a new start parameter.
Select the parameter "port" and set a port for the trigger, e.g. 4246.
Use the image below to verify whether your settings are correct and hit "Deploy Trigger".
![trigger_dialog](https://github.com/user-attachments/assets/e963a7ad-3dbc-424a-b174-32ade64051c6)\
Check that the trigger instance is enabled, which is indicated by a "play" symbol next to the name.

3. Open the tab "Filter".
There should be an OAS Filter which is part of the generated provider application, in this case "Xyna_Ping_Service_Provider".
Click the plus button to deploy a new filter instance.
4. Enter a name for the filter instance and set the workspace with your implementation as runtime context.
Select the name of the trigger instance you just deployed to register this filter instance with the trigger instance.
You can add a description which is optional.
Compare your settings with those in the image below and click "Deploy Filter".\
![filter_dialog](https://github.com/user-attachments/assets/1dd32218-7756-49bd-9fe3-372b9c41255f)\
As before, check that the filter instance is enabled.

#### Step 6 - Testing

If you followed the steps in this tutorial, you should now be able to send requests to the api implemented in Xyna. This can be tested with a simple curl request. If you are on the same machine on which Xyna is running on, just execute:
```bash
$ curl localhost:4246/pingservice/ping
```
Use the correct port of your trigger instance.
With the implementation provided above, the return message looks like this:
```bash
{
    "outputStr" : "ping successful"
}
```
If the query parameter for this endpoint is specified, the value is passed through to the output:
```bash
$ curl localhost:4246/pingservice/ping?input="Hello"
```
```bash
{
    "outputStr" : "Hello"
}
```
You can also see in the Process Monitor that the endpoint workflow *xmcp.oas.provider.xynaPing.wf.GETPingEndpoint* is executed for each request.

## Further reading

* [Validation, pre- and post-processing](https://github.com/Xyna-Factory/xyna/wiki/OAS:-Validation-and-Processing-of-Requests-and-Responses)
* TMF import (WIP)
