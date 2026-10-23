This tutorial explains, how to use to integrated McpOasGeneration Application to import and use OAS applications into a Xyna system. The prerequisite for this tutorial is a running Xyna system, best set up with the tutorial ([Easy installation via Docker](https://github.com/Xyna-Factory/xyna/wiki/Easy-installation-via-Docker)). You should expose the port 3000 in the docker-compose file like:

    ports:
    # see https://docs.docker.com/engine/network/#published-ports
      - "8000-8010"
      - 3000:3000

With the following steps the MCP server can be created, a example OAS Application can be imported and it can then be tested from a Visual Studio Code chat.

## Import MCP Apps

* docker exec -it xyna bash
* cd /opt/xyna/xyna_001/server
* ./xynafactory.sh importapplication -filename /tmp/XynaBlackEdition/components/xint/ModelContextProtocol.1.0.0.app
* ./xynafactory.sh importapplication -filename /tmp/XynaBlackEdition/components/xint/McpServer.1.0.1.app
* ./xynafactory.sh importapplication -filename /tmp/XynaBlackEdition/components/xfmg/OasAppManagement.1.7.35.app

Normally, now you would import the McpOasGenerationApp with the command
'./xynafactory.sh importapplication -filename /tmp/XynaBlackEdition/components/xfmg/McpOasGeneration.1.0.1.app', but until the next Xyna Patch you have to use the version in the release folder: https://github.com/Xyna-Factory/xyna/releases/download/McpImportTutorial/McpOasGeneration.1.0.1.zip

The easiest way is to import this app just via the GUI (FactoryManager -> Applications -> Import Application.

* ./xynafactory.sh addruntimecontextdependency -ownerApplicationName McpServer -ownerVersionName 1.0.1 -requirementApplicationName McpOasGeneration -requirementVersionName 1.0.1

Then you can start the application with:

* ./xynafactory.sh startapplication -applicationName McpServer -versionName 1.0.1

or trigger and filter separately with:

* ./xynafactory.sh enabletriggerinstance -applicationName McpServer -versionName 1.0.1 -triggerinstancename Http
* ./xynafactory.sh enablefilterinstance -applicationName McpServer -versionName 1.0.1 -filterinstancename McpServerFilter

## Create the file mcp.json

Create the file mcp.json in the folder ~/.vscode. The file should look like:

    {
      "mcpServers": {
        "xyna": {
          "type": "http",
          "url": "http://localhost:3000/mcp"
        }
      }
    }

## Use the MCP Server

You can now use commands like:

    import the provider part of the specification under: https://github.com/Xyna-Factory/xyna/releases/download/McpImportTutorial/xyna_ping_v1.3.yaml
or

    list the tools of http://localhost:3000/mcp

You should receive a message like: Imported the provider part of xyna_ping_v1.3.yaml successfully. Client generation was disabled; the MCP server returned Ok. And also you should be able to find two new application in the applications tab of the Xyna Factory Manager:


<img width="690" height="414" alt="image" src="https://github.com/user-attachments/assets/f417a538-1c9f-4500-be33-27e554ab5277" />
