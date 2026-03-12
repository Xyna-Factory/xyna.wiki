
The examples below use the public LDAP server "ldap.forumsys.com".

To use the functionality of the LDAP application, you first need to generate XMOM datatypes corresponding to the LDAP server you want to access. The example below shows how to do that.

NOTE: The generated XMOM datatypes will be in workspace "default workspace", an option to choose another workspace is currently not implemented. If you want to create your workflows in another workspace, you will need to configure it with a reference to "default workspace" in the Xyna Factory Manager.


## Example Workflow: Generate LDAP datatypes

### Mapping
* Output: base.Host
* Attribute Mappings:
  * hostname = "ldap.forumsys.com"

### Mapping
* Output: base.Port
* Attribute Mappings:
  * Value = 389

### Mapping
* Output: base.Credentials
* Attribute Mappings:
  * username = "uid=pasteur,dc=example,dc=com"
  * password = "password"

### Service Call
* xact.ldap.generation.LDAPManagement.reloadLDAPSchemaAndRegenerateArtifacts


## Example Workflow: Perform LDAP Search
This example requires that the workflow above has been executed, and the new datatypes generated successfully, including "xact.ldap.generation.core.LDAPPerson" which will be used below.
 
### Mapping
* Output: base.Host
* Attribute Mappings:
  * hostname = "ldap.forumsys.com"

### Mapping
* Output: base.Port
* Attribute Mappings:
  * Value = 389

### Mapping
* Output: base.Credentials
* Attribute Mappings:
  * username = "uid=pasteur,dc=example,dc=com"
  * password = "password"

### Service Call
* xact.ldap.LDAPServices.lDAPBind
  * Open the Compensation area of this service call and add a call to xact.ldap.LDAPServices.lDAPUnbind there.

### Mapping
* Output: xact.ldap.LDAPDistinguishedName
* Attribute Mappings:
  * distinguishedName = "dc=example,dc=com"

### Mapping
* Output: xact.ldap.LDAPRelativeDistinguishedName
* Attribute Mappings:
  * relativeDistinguishedName = "uid=pasteur,dc=example,dc=com"

### Mapping
* Output: xact.ldap.generation.core.LDAPPerson (empty object)

### Mapping
* Output: xact.ldap.SearchRecursiveScope (empty object)

### Service Call
* xact.ldap.LDAPServices.lDAPSearch

### Service Call
* xact.ldap.LDAPServices.lDAPUnbind
