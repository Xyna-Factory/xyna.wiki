

The "SOAP" application provides tools to call SOAP webservices using the HTTP protocol.

## xact.soap.SOAPServices

### Service "Send Request"
Performs a SOAP webservice call.

The request given in the Document-parameter will be send to the HTTP URL given in the WebserviceConnectInformation-parameter. 

The headerField-parameter provides a list that will be added to the HTTP header (for example, to set a SOAPAction).

The headerField list must contain an element with key "content-type" and value starting with "text/xml".

SOAP version 1.2 is not supported. That means the SOAP-namespace to use is ```"http://schemas.xmlsoap.org/soap/envelope/"```.

If the request is not wrapped in a SOAP-envelope, one will added internally before the request is sent.

In the output parameter WebserviceResponseBody, the SOAP-envelope will be replaced by a simple wrapping ```<body>```-element.

Note: The redundant parameter attribute WebserviceConnectInformation.headerField is ignored.

