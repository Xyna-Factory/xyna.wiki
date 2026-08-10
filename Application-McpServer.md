The McpServer application provides a filter, as well as a trigger- and filterinstance to deploy a mcp server inside xyna. See [Application ModelContextProtocol](https://github.com/Xyna-Factory/xyna/wiki/Application-ModelContextProtocol) for information on defining and adding mcp primitives to the server.

Mcp server functionality is an interplay between three xyna applications:
* ModelContextProtocol -Defines the mcp primitive datatypes. Both of the other applications depend on the ModelContextProtocol application.
* McpServer - Defines the Filter that processes mcp client requests and dispatches them to available primitives.
* McpPrimitivesProvider - This is an application that contains a subclass of `xint.mcp.MCPPrimitivesProvider`.

There are two ways to combine them. You can either add the McpPrimitivesProvider application as a dependency to the McpServer. This results in all mcp primitives provided by the McpPrimitivesProvider application to be added to the McpServer. Alternatively, you can set the dependency the other way: Add the McpServer to the dependencies of McpPrimitivesProvider. In this case, you also have to create, or reuse, a http trigger instance and a McpServerFilter. This way, you can choose a different port and endpoint to serve your mcp server. Only mcp primitives visible to the runtime context of the McpServerFilter-instance are available.