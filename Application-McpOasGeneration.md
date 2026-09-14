The McpOasGeneration application provides mcp tools, resources and prompts to import and manage oas application.

After importing McpOasGeneration, you can either add its mcp primitives to an existing mcp server, or add a HttpTrigger, McpServerFilter pair to the application.

To add the application's mcp primitives to an existing xyna mcp server, add McpOasGeneration to the dependencies of the mcp server application. 

If you want to publish the application's mcp primitives on a separate xyna mcp server, add the MCPServer application to the dependencies of McpOasGeneration. Afterwards, deploy a HttpTrigger instance in the McpOasGeneration application. Finally, deploy a McpServerFilter instance to the McpOasGeneration application as well. Make sure it is connected to the HttpTrigger instance you created in the previous step and both are deployed in the McpOasGeneration context.