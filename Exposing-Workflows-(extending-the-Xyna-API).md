#Steps to expose a Workflow via HTTP REST

In order to expose custom Workflows via Xyna's REST interface to any northbound interface, the following steps are necessary:

1. Create a [Trigger Instance](https://github.com/Xyna-Factory/xyna/wiki/Trigger) using the existing [HTTP Trigger](https://github.com/Xyna-Factory/xyna/wiki/HTTP-Trigger), delivered with Xyna:

`./xynafactory.sh deploytrigger -workspaceName <workspace name> -triggerName Http -triggerInstanceName <desired name of trigger instance> -startParameters port=<number of port>`

### Example
Below command would create trigger instance named "Http_OAS4220" which listens on the port number 4220. This trigger will be deployed in the same workspace as the workflow is deployed in:

`./xynafactory.sh deploytrigger -workspaceName 'Webpage_Impl_WS' -triggerName Http -triggerInstanceName Http_OAS4220 -startParameters port=4220`

2. Create a [Filter Instance](https://github.com/Xyna-Factory/xyna/wiki/Filter) using the existing [HTTPForwarding Filter](https://github.com/Xyna-Factory/xyna/wiki/HTTP-Forwarding-Filter), delivered with Xyna:

`./xynafactory.sh deployfilter -filterName HTTPForwardingFilter -workspaceName <workspace name> -triggerInstanceName <trigger instance name created in previous step> -filterInstanceName <filter instance name>`

### Remark
Filter Instances do not necessarily have to live in the same Runtime Context as their Trigger Instance.

3. Create a dispatcher Workflow, which can be called by the new Filter Instance. Follow the below steps to create such a dispatcher Workflow.

### Remark: The modeled Workflow has to be deployed in the same workspace in which the Trigger and Filter are deployed. Use the [Xyna Process Modeller](https://github.com/Xyna-Factory/xyna/wiki/Xyna-Process-Modeller) to model the Workflow:

3.1. Define the input signature (do not change the order of parameters):

3.1.1. URL-path (xact.http.URLPath)
3.1.1. host (base.Host)
3.1.1. Port (base.Port)
3.1.1. Http Method (xact.http.enums.httpmethods.HTTPMethod)
3.1.1. Header (xact.http.Header)
3.1.1. Document (xact.templates.Document)