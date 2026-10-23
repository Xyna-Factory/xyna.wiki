This tutorial explains, how to use to integrated McpOasGeneration Application to import and use OAS applications into a Xyna system. The prerequisite for this tutorial is a running Xyna system, best set up with the tutorial ([Easy installation via Docker](https://github.com/Xyna-Factory/xyna/wiki/Easy-installation-via-Docker)).

With the following steps the MCP server can be created, a example OAS Application can be imported and it can then be tested from a Visual Studio Code chat.

## Import MCP Apps

* `docker exec -it xyna bash`
* `cd /opt/xyna/xyna_001/server`
* ./xynafactory.sh importapplication -filename /tmp/XynaBlackEdition/components/xint/ModelContextProtocol.1.0.0.app
* ./xynafactory.sh importapplication -filename /tmp/XynaBlackEdition/components/xint/McpServer.1.0.1.app
* ./xynafactory.sh importapplication -filename /tmp/XynaBlackEdition/components/xfmg/OasAppManagement.1.7.35.app`