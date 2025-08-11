## General
[[TMF | https://www.tmforum.org/]] Tools are based on the following assumptions:
* You want to implement TMF640 API but use a differently structured service data model in Xyna Data Types as the "backend".
* You are ok with using the TMFv4 extension of TMF633 and TMF640 that are present in the OAS schema files: (https://github.com/Xyna-Factory/xyna-factory/tree/main/modules/xfmg/tmf/datamodels)
* These changes include:
    * Backport of TMFv5 typed characteristics
    * Characteristics in ServiceRelationships
    * ExternalIdentifiers
    * Validation: [[Constraints | Constraints (TMF Tools)]] and [[AllowedChanges | Allowed Changes (TMF Tools)]]

TMF Tools are designed to support 4 use cases, including workflows for each of them to call from your TMF640 request handler workflows.
1) "Instantiate" (**xfmg.tmf640.ParseAndInstantiateService**): Map a TMF640 service representation to your own service data model in Xyna
2) "Create Spec" (**xfmg.tmf633.CreateServiceSpecification**): Generate the TMF633 specification json for the corresponding services, based on the Xyna data types of the services
3) "Transform" (**xfmg.tmf640.TransformService**): Reverse direction of 1)
4) "Validation" (**xfmg.tmf640.validation.ValidateService**, **xfmg.tmf640.validation.ValidateAllowedChanges**): Validate TMF640 services against service specification, including Constraints and AllowedChanges


## Usage
The typical steps to setup TMF Tools are: 
* You generate the Service Provider application using the OAS Importer (Factory Manager) from the TMF 640 OAS schema file.
* You add TMF Tools and Service Provider as additional dependencies to your workspace
* You implement the OAS API "tmf640.provider.ServiceApi" and override the methods you need, for example "POST /service". In the Workflow implementing this method you call the "validation" and "instantiate" workflows from TMF Tools. Then you call the service activation logic based on your own data model.
* You instantiate the filter provided by the "Service Provider" application (and corresponding HTTP trigger). At runtime the filter will automatically find your ServiceApi subtype and invoke it.

For the TMF Tools to work you have to add [[Annotations | Annotations (TMF Tools)]] to your own data model that tell the TMF Tools which Xyna data types are to be used as your services and how their fields/members are to be represented in TMF.
