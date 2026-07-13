

The "ScriptExecutor" application contains functionality to start shell scripts and shell commands from a Xyna workflow.

## Service Group xact.XScrpt.services.ScriptExecutorService

xact.XScrpt.services.ScriptExecutorService contains two services which are both labeled "Script Executor Service". 

Variant 2 is internally called "ScriptExecutorServiceWithMode". Besides that the variants differ only in their input parameters: Variant 1 bundles the parameters in the wrapper type xact.XScrpt.datatypes.ScriptExecutionParams, while variant 2 receives them as several parameters. 

The function of parameter attributes is almost identical for both variants, with one difference: Only variant 2 has a parameter of type xact.XScrpt.datatypes.ScriptOutputMode. Its (boolean) attribute MixedMode indicates if the output and error streams from the shell call are redirected to the same stream, with true as default. That means, in the service output xact.XScrpt.datatypes.ScriptExecutionResult, attribute scriptError will remain empty, and the error stream output will be found in the attribute scriptOutput, together with the normal output.

The parameter xact.XScrpt.datatypes.ScriptExecutionParams can take the form of two subclasses: 

* xact.XScrpt.datatypes.ScriptImplementation. The attribute Content is intended to contain a complete shell script, which will be saved as a temporary file and then executed by the default shell. (Unless, if you supply a shebang '#!' in the first line, you request a different executing shell, for example ```#! /bin/bash```).

* xact.XScrpt.datatypes.ScriptCallString: The content of attribute CallString will be the executable that is called, with the "arguments" list in the service call parameters supplying the parameters that will be passes to that executable. Note that normally the attribute CallString itself must be an executable name without whitespaces or parameters. However, if CallString starts with the character '-', a special syntax is possible: The string will be split by whitespace, with the first part used as the executable and the following as parameters. Additionally, after the character ',' the remaining part of the string will not be split anymore.

Remember that parameters passed directly to an executable will not be processed by a shell, so no variable substitution or similar will take place. However, if you call a shell directly by giving "sh" or "bash" as your executable, with first parameter "-c", the second parameter will be processed like a normal shell command.

Example: ```-sh -c ,echo "$PATH"``` will display the content of your PATH-variable.
On the other hand ```-echo "$PATH"``` will only display the literal "$PATH" since it was passed directly to the echo-executable.


## Example Workflow


### Template
* Create a Document template section in the workflow which contains the following text:
```
for i in $( seq 1 15 ); do printf "%s " $i >&2; sleep 1; done
```

### Mapping
* Input: xact.templates.Document
* Output: xact.XScrpt.datatypes.ScriptImplementation
* Attribute Mappings:
  * Content = document.text

### Mapping
* Output: Empty list of xact.XScrpt.datatypes.ScriptArgument

### Mapping
* Output: xact.XScrpt.datatypes.ScriptExpectedReturnValue

### Mapping
* Output: xact.XScrpt.datatypes.ScriptTimeout
* Attribute Mappings: 
  * timeout = 5

### Mapping
* Output: xact.XScrpt.datatypes.ScriptOutputMode
* Attribute Mappings: 
  * MixedMode = false

### Service Call
* xact.XScrpt.services.ScriptExecutorService.ScriptExecutorServiceWithMode (Label "Script Executor Service", Variant with 5 input parameters)


If you start the workflow, it will run for 5 seconds and then show the output value "1 2 3 4 5" in xact.XScrpt.datatypes.ScriptExecutionResult.scriptError. This happens because the value 5 for the timeout stops the script execution before the loop in the script reaches its normal end at value 15. The $i >&2 in the script itself has redirected the shell output to the error stream, that is why it appears in output attribute scriptError instead of scriptOutput.

