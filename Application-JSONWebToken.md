
The application JSONWebToken provides tools to create, verify and decode json web tokens, which can be used for online authentication.


# xact.http.jwt.JSONWebToken

Note: The services in xact.http.jwt.JSONWebToken are instance methods, that means they are bound to a single instance object of the datatype. However, each service uses only specific attributes of the instance object as input and others as output.


## Create and Sign JWS Token
Using the instance attributes "jWTHeader" and "jWTClaims" as input (details for claims see below), this service creates a json web token that contains the header and claims from the input and is signed with the "key" input parameter.


## Parse Token Unsecured
This service parses a json web token that is signed but not encrypted (like the ones created with the "Create and Sign JWS Token" service). The signature will not be checked. Only the "token" attribute of the instance object is used as input.


## Validate and Parse JWS Token
This service validates and parses a json web token that is signed but not encrypted. Unlike "Parse Token Unsecured", the signature will be checked, using the "key" input parameter. Of the instance object, only the "token" attribute is used as input.
If the token contains a claim "expiration", it will be checked if that date is still in the future.

## Extract Bearer Token
This service expects the input parameter "header" (of type xact.http.Header, corresponding to the header of a HTTP request) to contain in attribute "headerField" a list element with attribute "name"="Authorization" and attribute "value" containing a string beginning with "Bearer ". The remaining part of the "value" attribute after "Bearer " will be extracted and copied to the token attribute of a new xact.http.jwt.JSONWebToken instance object in the output.

# xact.http.jwt.JWTClaims

The attributes "expiration", "notBefore" and "issuedAt" have as datatype base.date.AbsoluteDate. The "format" attribute of such a date can be assigned to the datatype "base.date.CustomDateFormat", containing an attribute "dateFormat".

As input any date format can be used, but in parsed output the format will be "yyyy-MM-dd'T'HH:mm:ss.SSS'Z'". In the input, set as the "date" attribute of an AbsoluteDate object a string containing a date formatted corresponding to the "format" attribute, for example "2027-01-01T00:00:00.000Z".

To set the "audience" claims, in most cases you should use the attribute "audienceArray", which contains a string list. However, if you are sending the json web token to a destination that expects the json format of the audience attribute to be a single string, not a list, you can do that by setting the attribute "audienceSingle" of the XMOM object and leaving "audienceArray" empty.

(The attribute "audience" in xact.http.jwt.JWTClaims is deprecated and its values will be ignored.)

# xact.http.jwt.KeyGenerator
The service "Generate Key Pair" creates a public and  a private key. A typical use case would be to use the private key as input for "Create and Sign JWS Token" (see above) and the public key as input for "Validate and Parse JWS Token".
