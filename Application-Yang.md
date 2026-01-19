

The Xyna Yang module contains a graphical user interface that is included in the Xyna Fractal Modeller. It is accessed in the Xyna Factory Manager by the submenu "Yang <Application-Version-Number>".

(Note: The submenu only appears if the Xyna Yang module has been actually installed.)

The following example shows how to import yang datastructures into the Xyna Factory, configure them in the gui, generate service groups, and use these generated service groups in Xyna workflows to create xml documents.

(The example was tested with Xyna Yang application version 1.2.0.)

# Yang files

The yang datastructures we will use in the example are contained in the following text files:


<details>
<summary>cap_test_1.xml</summary>

```
<?xml version="1.0" encoding="UTF-8"?>
<nsp:hello xmlns:nsp="urn:ietf:params:xml:ns:netconf:base:1.0">
  <nsp:capabilities>
    <nsp:capability>http://www.gip.com/xyna/yang/test/test_1</nsp:capability>
  </nsp:capabilities>
  <nsp:session-id>1</nsp:session-id>
</nsp:hello>
```

</details>


<details>
<summary>yang_test_module_1.yang</summary>

```
module test_module_1 {
  yang-version 1.1;
  namespace "http://www.gip.com/xyna/yang/test/test_1";
  prefix "test_1";
  revision 2026-01-15;

  rpc testrpc_1 {
    input {
      uses group_aa1;
    }
  }

  grouping group_aa1 {
    container aa1_root {
      container aab1 {
        leaf aac1 {
          type string;
        }
        leaf aac2 {
          type string;
        }
        leaf aac3 {
          type string;
        }
      }
      container aab2 {
        list aac4_list_1 {
          key "aad1";
          leaf aad1 {
            type string;
          }
        }
      }
    }
  }

  grouping group_aa2 {
    container aa2_root {
      container aab3 {
        leaf aac4 {
          type string;
        }
        leaf aac5 {
          type string;
        }
      }
    }
  }

}
```

</details>

Copypaste the content of these files into a text editor and save them on your local file system.

# Import the Yang Device Application
Click the button "Import Yang device application" and enter the following values in the opened dialog:
* Application Name: App_YangDevice_1
* Application Version: 1.0
* Datatype FQN: yang.test_1.device.TestDevice_1

Then click the button "Upload Capabilities File" and open the file "cap_test_1.xml" you saved above. The file will be uploaded in the background. After that click "Create Yang Device Application". A new application with the name and version you entered will be created, which contains a datatype with the fully qualified name you entered. The meta-info of this datatype contains the data of the uploaded capabilities file.


# Import the Yang Module collection
Click the button "Import Yang module collection" and enter the following values in the opened dialog:
* Application Name: App_YangModule_1
* Application Version: 1.0
* Datatype FQN: yang.test_1.module.TestModule_1

Then click the button "Upload Yang Modules", and open the file "yang_test_module_1.yang" you saved above. Then click the button "Create Yang Module Collection Application". Similar to above, a new application with the entered name and version will be created, which contains a single datatype with the FQN you entered. The meta-info of this datatype contains the data of the uploaded yang module, coded as base64.

# Add a new Workspace
* In the Factory Manager, open the submenu "Workspaces", and click the button "+" in the upper right corner. Enter the name "Wsp_Yang_Test_1". A new workspace with that name will be created.

* In the displayed table of workspaces, click the new entry "Wsp_Yang_Test_1" to open the detail view.
* In table "Requires" click the button "Manage"
* In the openend dialog, check the entries for applications "App_YangDevice_1" and "App_YangModule_1", and click "Apply".

# Create the Operation Service Group
Return to the submenu with the Yang gui. Click the button "Create Opreation" and enter the following values in the opened dialog:

* Operation Group: yang.test_1.operation.OperationServices_1
* Operation Name: operation_TestRpc_1
* Workspace: Wsp_Yang_Test_1
* Yang Tag Name: testrpc_1
* Device Fqn: yang.test_1.device.TestDevice_1

Leave "(Optional) Yang Tag Namespace" empty, and check "Yang Tag is RPC". Then click "Create Operation".

Switch to the tab of the Process Modeller and select "Wsp_Yang_Test_1" as the current workspace. You will find that it contains the generated service group "yang.test_1.operation.OperationServices_1".

# Create a Datatype for the List Input Data
In the Process Modeller, in workspace "Wsp_Yang_Test_1", create a new datatype. Label = "Text List", Path = "yang.test_1.input". Add a variable also called "Text List" and select as its data type "base.Text". Click the "toggle multiplicity" button (initialy with caption "1") to change the multiplicity of the variable into a list. Then click "Deploy".


# Configure the Rpc Input
The Yang submenu displays a table "Operations". Here you will see a new entry for "yang.test_1.operation.OperationServices_1" and operation "operation_TestRpc_1". Click this line in the table; to the right a detail view opens. Click "Add input" and enter:
* Variable Name: textList
* Fqn: yang.test_1.input.TextList

Click "Add". The values you entered will appear in the "Input" table.

Below a table called "testrpc_1" is displayed. Here you can navigate the tree structure of the yang module. Click succesively on "group_aa1", "aa1_root", "aab2" and "aac4_list_1". Then click the "Configure" button and, in the dialog, enter "index1:textList.textList". Click "Save" and "Close". To the right, a new detail view element appears; click on "aad1". Another detail view element opens. In the input box enter "index1.text", the click "Save".

Explanation: You have configured how list data contained in the datatype "yang.test_1.input.TextList" should be mapped into an xml created by yang. The name "index1" used above is a (freely chosable) name for a list index. "textList.textList" is the path to the list in the datatype. "text" is the attribute name in a single list element in the datatype which will be mapped to the xml.

In the service group type "yang.test_1.operation.OperationServices_1" you can see, if you open the "Implementation" tab for service "operation_TestRpc_1", how the configuration you just entered in the gui was translated into Java code.

# Create XML with a workflow
In the Process Modeller, in workspace "Wsp_Yang_Test_1", create a new workflow, Label = "Yang XML Test 1", Path = "yang.test_1.workflows". By Drag-and-Drop, insert operation "yang.test_1.operation.OperationServices_1.operation_TestRpc_1" into the workflow. Above that, add an empty Mapping, and drag-and-drop the input elements "MessageId" and "Netconf" into the output of that Mapping; this means that empty objects of that types will be created. Then, add another Mapping and drag-and-drop the input element "TextList" into its output. Build two mapping lines with the values 'textList.TextList[0].text = "value-1"' and 'textList.TextList[1].text = "value-2"'. Then save and deploy the workflow, then start it. In the output of the step "operation_TestRpc_1" you will see the xml with the list element values you entered above.


# Create a non-Rpc Operation
It is also possible to create XML from yang datastructures without using a rpc definition.

To configure an example for this, return to the Yang submenu. Click the button "Create Operation" again and enter the following values in the opened dialog:

* Operation Group: yang.test_1.operation.OperationServices_1
* Operation Name: operation_Group_aa2
* Workspace: Wsp_Yang_Test_1
* Yang Tag Name: group_aa2
* Device Fqn: yang.test_1.device.TestDevice_1

Leave "(Optional) Yang Tag Namespace" empty again, and, this time, do NOT check "Yang Tag is RPC". Then click "Create Operation". You will see that the service group "yang.test_1.operation.OperationServices_1" has gained a second Service called "operation_Group_aa2", which has its own entry in the "Operations"-table of the Yang submenu. Here, analogously to above, add a new input with "Variable Name" = "text1" and "Fqn" = "base.Text".

In the detail view for "group_aa2", navigate to "aa2_root", "aab3" and "aac4". In the input box enter "text1", then save.

In the Process Modeller, create a new workflow with Label = "Yang XML Test 2" and Path = "yang.test_1.workflows". Insert operation "yang.test_1.operation.OperationServices_1.operation_Group_aa2". Above, add a mapping with empty output of type "xmcp.yang.TraceYangMappingCollection", and a Mapping with output of type "base.Text" and assignment 'text = "value-3"'. Below, add a call to "xmcp.yang.YangMappingCollection.createXml". Save and deploy the workflow, then start it. In the output of step "createXml" you will see the generated xml with the value you entered.
