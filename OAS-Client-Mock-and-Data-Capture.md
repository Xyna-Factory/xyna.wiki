# OAS Client Mock and Data Capture

This page documents the two related [[OAS | OAS-Specifications-Generation-and-Import]] client extensions added to the generated client workflows:

- OAS Client Mock: switch generated OAS client calls to local mock responses from sim files.
- OAS Data Capture: capture request/response communication to JSON files that can be uses as a base for creating sim files for the mock feature (but not directly - they do not contain conditionals yet).

The runtime logic is implemented by the used HTTP response resolver in [modules/xact/http/mdmimpl/HTTPResponseResolverImpl](modules/xact/http/mdmimpl/HTTPResponseResolverImpl) and the generated client workflow templates in [modules/xfmg/oas/oasAppManagement/sharedlib/xyna-openapi/generators/xmom-client/src/main/resources/xmom-client/requestWorkflowWithProcessing_mock.mustache](modules/xfmg/oas/oasAppManagement/sharedlib/xyna-openapi/generators/xmom-client/src/main/resources/xmom-client/requestWorkflowWithProcessing_mock.mustache) and [modules/xfmg/oas/oasAppManagement/sharedlib/xyna-openapi/generators/xmom-client/src/main/resources/xmom-client/requestWorkflowWithProcessing.mustache](modules/xfmg/oas/oasAppManagement/sharedlib/xyna-openapi/generators/xmom-client/src/main/resources/xmom-client/requestWorkflowWithProcessing.mustache).

## OAS Client Mock

### 0. Preparation / Prerequisites

Before using the mock feature:

1. Install the OAS application management application.
2. Import an OAS specification file (YAML/JSON) and generate a client application with the mock option enabled.
3. Ensure the Xyna Properties are configured properly.

### 1. Typical use case

The generated client connects to the real OAS endpoint as usual. When the generated client property `oas.client.<AppName>.mock.active` is enabled, the request is intercepted and the HTTP response resolver looks in a local directory for a matching sim file instead of calling the real endpoint.

This makes it easy to:

- test a client against stable local responses,
- reproduce edge cases without changing the real backend,
- switch between real and mocked traffic without removing or replacing the endpoint call in the generated workflow.

In practice, the client continues to use the same generated workflow and same request/response model; only the final HTTP response source changes.

### 2. How to generate

The generator supports mock generation via the CLI:

```bash
./xynafactory.sh help buildoasapplication
usage: buildoasapplication -applicationName <arg> [-c] [-d] [-m] [-p] -path <arg>
Create Applications based on open api specifications
   -applicationName <arg>                  Name of the application to generate
   -c,--buildClient                        Create a client application as well
   -d,--generateDataCaptureOption          Create option for client to capture communication data
   -m,--generateMockOption                 Create option to use mock in client
   -p,--buildProvider                      Create a provider application as well
   -path <arg>                             Path to the specification file
```

The generator adds the mock logic only for client generation. The generated workflow reads the mock property and routes calls through the resolver when enabled.

The generated apps are put into /tmp/filemgmt/oas, from where you'll need to import them afterwards (./xynafactory.sh help importapplication).

### 3. What does it do?

When the mock is active, the generated client workflow does the following:

1. Reads the property `oas.client.<AppName>.mock.active`.
2. Reads the property `oas.client.<AppName>.mock.simfiledir`.
3. Resolves the current request using the HTTP response resolver.
4. Scans the configured directory for matching sim files.
5. Tries the matching conditions in file name order.
6. Returns the first matching response; otherwise (HTTPResponseResolver returns 404) falls back to normal http call.

The resolver keeps a file cache and refreshes it when files are created, removed, or modified. This means sim files can be edited while runtime is active and the updated content is picked up without restarting the service.

Important implementation behavior:

- The resolver is file-based and directory-scoped.
- File names are processed in sorted order.
- A matching response is selected by evaluating conditions for each response block inside each sim file.
- If no response block matches, the result is 404 Not Found.

### 4. Configuration (runtime)

The generated client workflow creates these Xyna Properties:

- `oas.client.<AppName>.mock.active`  
  Type: Boolean  
  Default: `false`

- `oas.client.<AppName>.mock.simfiledir`  
  Type: String  
  Default in generator: `/opt/xyna/xyna_001/module/<AppName>/sim_tests`


### 5. Sim files (HTTP Response Resolver)

The mock data is read from JSON files in the configured sim directory. Each file can contain one or more response variants. This means you could have a singluar file that contains all possible responses, or one response per file. Maybe order the responses in files per use case.

#### 5.1 Syntax

The file content is a JSON object with:

- `fileMatch` (optional): conditions that decide whether the file is relevant at all.
- `responses`: one or more entries with:
  - `match`: conditions that decide whether the response entry applies.
  - `response`: response body payload.
  - `responseCode`: HTTP response code, optional.
  - `reason`: HTTP reason phrase, optional.

The supported match sources are:

- `method`
- `url`
- `header` with a `key`
- `body`

The supported operations are:

- `equals`
- `regex`

#### 5.2 Example

```json
{
  "fileMatch": [
    { "source": "header", "op": "equals", "key": "X-Client", "value": "demo" }
  ],
  "responses": [
    {
      "match": [
        { "source": "method", "op": "equals", "value": "GET" },
        { "source": "url", "op": "regex", "value": ".*\/users\/42.*" }
      ],
      "response": { "id": 42, "name": "Alice" },
      "responseCode": 200,
      "reason": "OK"
    },
    {
      "match": [
        { "source": "method", "op": "equals", "value": "GET" }
      ],
      "response": { "error": "not authorized" },
      "responseCode": 401
    }
  ]
}
```

#### 5.3 Important notes

- Regular expressions are evaluated with Java `String.matches(...)` semantics.
- No special flags are enabled by default.
- `DOTALL` is not active by default.
- If your regex must match across line breaks, prepend `(?s)` manually, for example:

```json
{ "source": "body", "op": "regex", "value": "(?s).*\"status\"\s*:\s*\"OK\".*" }
```

This matters especially when request bodies or response bodies contain newlines.

### 6. Problems and analysis

If the mock does not behave as expected, use the following checks:

- Add debug logging in `log4j2.xml`:

```xml
<Logger name="xact.http.impl.HTTPResponseResolverServiceOperationImpl" level="debug" />
```

- Check the Xyna audit and order execution logs for the generated client call.
- Verify the property values for `mock.active` and `mock.simfiledir`.
- Validate the sim file JSON syntax and the exact condition logic.
- Test regexes in a Java-compatible regex tool or editor before deploying them to production.
- Check whether the file name ordering is decisive, because the resolver returns the first matching file in sorted order.

## OAS Data Capture

### 0. Typical usage

Data capture is meant for a different purpose: a client call is executed normally, but before or after the HTTP call the generated workflow writes a captured record of the communication to disk.

This is especially useful when you want to:

- record a real interoperability call,
- store a message exchange for later mock reuse,
- adapt the recorded payload to add conditions, variability, or selective mock rules.

### 1. How to generate

Generate the client with the `-d` option or `--generateDataCaptureOption`:

```bash
./xynafactory.sh help buildoasapplication
```

The generated workflow includes data capture only when the client generation option is enabled.

### 2. What does it do?

When the property `oas.client.<AppName>.capture` is true, the generated workflow:

1. reads the current request payload,
2. reads the received response payload,
3. captures request headers, response headers, HTTP status, reason, timestamps, and Xyna order IDs,
4. creates an `HTTPCapture` object,
5. writes it as JSON to the configured capture directory.

The object is defined in [modules/xfmg/oas/oasBase/XMOM/xmcp/oas/datatype/client/HTTPCapture.xml](modules/xfmg/oas/oasBase/XMOM/xmcp/oas/datatype/client/HTTPCapture.xml).

The generated workflow uses `writeJSONWithOptions` with labels enabled, so the file output is easy to inspect and manually adapt into a mock sim file.

### 3. Configuration (runtime)

The generated client workflow creates these Xyna properties:

- `oas.client.<AppName>.capture`  
  Type: Boolean  
  Default: `false`

- `oas.client.<AppName>.capture.dir`  
  Type: String  
  Default: `/tmp`

### 4. Data capture files

The captured JSON file includes fields such as:

- `method`
- `uRL`
- `requestPayload`
- `responsePayload`
- `requestHeader`
- `responseHeader`
- `hTTPStatusCode`
- `reason`
- `requestTime`
- `responseTime`
- `xynaOrderId`
- `xynaRootOrderId`

The generator writes one file per captured exchange, using the order IDs and a timestamp to build the file name. The captured payloads are designed to be human-readable and ready for adaptation into a mock sim file.

## Quick summary

- Mock mode: local simulated HTTP responses, controlled by generated properties and sim files.
- Data capture mode: records actual client traffic as JSON, suitable for deriving mock rules from them.
- The same client generation flow can enable both options together or separately.
- Mock matching is condition-based, file-based, and resolved by the HTTP response resolver.
