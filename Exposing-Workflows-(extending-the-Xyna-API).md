# Steps to expose a Workflow via HTTP REST

In order to expose custom Workflows via Xyna's REST interface to any northbound interface, the following steps are necessary:

## Create a Trigger
Create a [Trigger Instance](https://github.com/Xyna-Factory/xyna/wiki/Trigger) using the existing [HTTP Trigger](https://github.com/Xyna-Factory/xyna/wiki/HTTP-Trigger), delivered with Xyna:

`./xynafactory.sh deploytrigger -workspaceName <workspace name> -triggerName Http -triggerInstanceName <desired name of trigger instance> -startParameters port=<number of port>`

### Example
Below command would create trigger instance named "Http_OAS4220" which listens on the port number 4220. This trigger will be deployed in the same workspace as the workflow is deployed in:

`./xynafactory.sh deploytrigger -workspaceName 'Webpage_Impl_WS' -triggerName Http -triggerInstanceName Http_OAS4220 -startParameters port=4220`

## Create a Filter
Create a [Filter Instance](https://github.com/Xyna-Factory/xyna/wiki/Filter) using the existing [HTTPForwarding Filter](https://github.com/Xyna-Factory/xyna/wiki/HTTP-Forwarding-Filter), delivered with Xyna:

`./xynafactory.sh deployfilter -filterName HTTPForwardingFilter -workspaceName <workspace name> -triggerInstanceName <trigger instance name created in previous step> -filterInstanceName <filter instance name>`

**Remark: Filter Instances do not necessarily have to live in the same Runtime Context as their Trigger Instance.**

## Create a dispatcher Workflow
The dispatcher Workflow will be called by the new Filter Instance to handle the incoming requests. Follow the below steps to create such a Workflow.

**Remark: The modeled Workflow has to be deployed in the same workspace in which the Trigger and Filter are deployed.**

Use the [Xyna Process Modeller](https://github.com/Xyna-Factory/xyna/wiki/Xyna-Process-Modeller) to model the Workflow:

### Define the input signature (do not change the order of parameters):

1. URL-path (xact.http.URLPath)
1. host (base.Host)
1. Port (base.Port)
1. Http Method (xact.http.enums.httpmethods.HTTPMethod)
1. Header (xact.http.Header)
1. Document (xact.templates.Document)

<img width="498" alt="dispatcher input signature" src="https://github.com/Xyna-Factory/xyna/assets/107180330/8a67241e-50d3-4614-9336-703dba7af4be">

### Define the output signature (do not change the order of parameters):

1. Document (xact.templates.Document)
1. Header (xact.http.Header)
1. HTTP Status Code (xact.http.enums.statuscode.HTTPStatusCode)

<img width="527" alt="dispatcher output signature" src="https://github.com/Xyna-Factory/xyna/assets/107180330/2bdd6461-5cf3-42c4-a838-32c3fd88172b">

### Differentiate HTTP methods
To differentiate the HTTP request's method, add a [Type Choice](https://github.com/Xyna-Factory/xyna/wiki/Type-Choice) step, search for the `HTTP Method` data type and drag it into the Type Choice’s header.

<img width="452" alt="dispatcher type choice header" src="https://github.com/Xyna-Factory/xyna/assets/107180330/7f165b7d-bfae-4fde-be42-69baaa8a6929">

Once the Type Choice has been set the `HTTP Method`, it will create all the supported HTTP methods like `POST`, `GET`, `DELETE`, `PUT`, `PATCH`, OPTION`.

<img width="940" alt="dispatcher type choice content" src="https://github.com/Xyna-Factory/xyna/assets/107180330/7ccc09bc-6589-4fd9-ab15-c97d5830880c">

### Convert the input into a Xyna Data Type
The Document input parameter contains the request as (JSON) text. Since we want to work with that data inside this Workflow, it has to be converted into Xyna Data Types. So in order to do that we need to add the [Coded Service](https://github.com/Xyna-Factory/xyna/wiki/Coded-Service) called `Parse Object From JSON with Options`. Search for it and drag the service in place.

<img width="1920" alt="Dispatcher Type Choice Content" src="https://github.com/user-attachments/assets/e3c58648-e112-49a1-8770-efcae722c873" />
<img width="1920" alt="1 - Parse Object From JSON (new)" src="https://github.com/user-attachments/assets/f947774a-fbf6-4d62-9303-f8eb889eafc0" />

### Perform business logic
Now it's time to perform the business logic to process the input data which the user/system has sent.

<img width="834" alt="dispatcher invoke" src="https://github.com/Xyna-Factory/xyna/assets/107180330/fcd48ea6-1b9e-449b-a599-2141490dc432">

### Send response
Since the response also needs to be sent as a JSON object, we need another Coded Service named `Write JSON with Options` or `Write JSON List with Options`. Use latter if you have a list of items to be sent as JSON response.

<img width="1920" alt="Writer JSON with Options" src="https://github.com/user-attachments/assets/9242d282-b8b2-4c30-864c-9b25af69f91b" />

### Link dispatcher Workflow
Create the [Order Type](https://github.com/Xyna-Factory/xyna/wiki/Order-Type) in the Factory Manager, which maps the incoming requests to the dispatcher Workflow:

* **Name of the Order Type**: `xact.http.ProcessHTTPRequest.port=4220` *(port value must be the value used for the Trigger Instance)*
* **Execution Destination**: Full qualified name of the dispatcher Workflow *(the one created above)*

<img width="1920" alt="Order Type" src="https://github.com/user-attachments/assets/86d55a1d-3938-4966-9963-c5f67ed3d0a8" />