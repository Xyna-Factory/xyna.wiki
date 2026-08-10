The ModelContextProtocol application contains a collection of datatypes representing mcp-objects. The purpose of this application is to allow application developers to create and publish mcp primitives (tools, resources and prompts). To that end, a developer can subclass `xint.mcp.MCPPrimitivesProvider` and provide application-specific implementations of the `Get Tools`, `Get Resources` and `Get Prompts` services. Since each primitive has a service for the developer to overwrite as well, creating a service project for the `xint.mcp.MCPPrimitivesProvider` can help keep the implementation readable. Every service in `xint.mcp.MCPPrimitivesProvider` returns a list of one specific mcp primitive. If multiple `xint.mcp.MCPPrimitivesProvider` subclasses are visible to a mcp server, it will combine primitives from all of them.

## Tools
To add a mcp tool, instantiate a subclass of `xint.mcp.schema.Tool`. Overwrite the `Call` service to provide tool-specific functionality.

## Resources
To add a mcp resource, instantiate a subclass of `xint.mcp.schema.Resource`. Overwrite the `Read` service. Since multiple resources may share the same `Read` implementation, a `xint.mcp.MCPPrimitivesProvider` subclass may return multiple objects of the same `xint.mcp.schema.Resource` subclass with different member variable values. While this applies to tools and prompts as well, this situation is particularly common for resources.

## Prompts
To add a mcp prompt, instantiate a subclass of `xint.mcp.schema.Prompt`. Overwrite the `Get` service to combine the input arguments into a prompt.

## See also
https://modelcontextprotocol.io

