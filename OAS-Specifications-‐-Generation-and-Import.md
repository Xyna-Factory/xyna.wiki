## Content
This page provides an overview of the process of generating applications from OAS conform specifications and importing them into Xyna.

## Process Overview

Below you can find an overview of import process of a specification file. The specification must be either a Yaml or JSON file. 
In the first step the generator reads the specification file and generates one or multiple applications, which are imported into Xyna automatically.
Once all applications have been generated and imported into Xyna, several steps must be performed manually to implement business logic and to expose the api.


![OpenApi Generator](https://github.com/Xyna-Factory/xyna/assets/152617491/efa88e5b-b524-430f-973c-4f5eee285607)


## Step 1 - Import Specification File

The figure below shows the import mask for OAS/TMF specification files. 
The generation and import process can be started by navigating to the tab "OAS Import" on the left-hand side in the Xyna Factory Manager GUI.
To start the import process a specification file muste be passed to the generator. Therefore [WIP]...

![XynaGUI-OASImport-01](https://github.com/Xyna-Factory/xyna/assets/152617491/61168022-d409-40cb-b356-29df43e986a0)

After the import process has completed successfully, three applications are available in Xyna. 
* The datamodel application contains Xyna datatypes for every object defined in the specifications schema section (see content section of image below): 
![oas_example_datamodel](https://github.com/Xyna-Factory/xyna/assets/152617491/d6627d93-4c13-4b25-98c2-015a9e006803)

* The provider application contains the "OAS Filter" instance, the abstract path instance datatype and the response/request datatypes (see content section of image below): ![oas_example_app_prov](https://github.com/Xyna-Factory/xyna/assets/152617491/ac9ef5c8-9a3f-4550-85db-2c06a54ce74b)

*  The client application contains request/response datatypes and workflows for the case Xyna acts as a client (see content section of image below): 
![oas_example_client_app](https://github.com/Xyna-Factory/xyna/assets/152617491/189c2405-7fc3-4e02-afa1-6baaa0255d0b)


## Step 2 - Create new workspace for the implementation

The next step is to create a workspace that will be used for your implementation workflows. This is necessary because applications are readonly in Xyna.
Inside the "Factory Manager" GUI click on the tab "Workspaces", which can be found on the left hand side (see image below).

![CreateNewWorkspace](https://github.com/Xyna-Factory/xyna/assets/152617491/f71fb1fd-195c-4733-8c48-662168813a34)

Now click on the plus button in the top right corner to create a new workspace (see image below). Give it a descriptive name related to your application.
For instance, when implementing the provider application workflows for the example API, this could be "Example_API_Provider_Impl".

![CreateNewWorkspace2](https://github.com/Xyna-Factory/xyna/assets/152617491/2c5d9790-e87e-4a18-8104-2bf801950719)






## Step 3 - Derivation of the abstract datatype

The import process generates an abstract datatype which contains the methods your api will expose as abstract services.
These methods are defined within your specification file (e.g. GET /resource) and structured via the "tags" keyword.
For every tag defined in your specification one abstract datatype is created inside Xyna. 
This abstract datatype is needed to dispatch incoming requests to the implemented business logic, which was not existent at generation time, at runtime.

The second step is to create a new datatype. Switch to the Process Modeller inside the Xyna GUI. Click on the plus symbol in the top left corner (see image below) to create a new object. Choose "Data Type". Leave the tab open and navigate to the generated abstract datatype

![ProcessModeller_DeriveAbstractDatatype01](https://github.com/Xyna-Factory/xyna/assets/152617491/1d66ec33-47ae-4a5a-b3c3-36444457e7cb)











