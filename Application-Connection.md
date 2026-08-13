
The "Connection" application provides tools for managing connections that are used and extended in the [Telnet](Application-Telnet) and [SSH](Application-SSH) applications.


## xact.connection.ManagedConnection
An abstract class, intended for opening and closing connections, and sending and receiving messages with them. 

It is implemented by xact.telnet.TelnetConnection in the [Telnet application](Application-Telnet) and xact.ssh.SSHConnection in the [SSH application](Application-SSH).

Among others, it declares the following abstract methods:
* connect
* disconnect
* receive
* send (Label "Send And Receive")


## xact.connection.DeviceType
An abstract class which declares several abstract methods; for details see below.

## xact.connection.DeviceTypeWithMultilineSupport
* BaseType: xact.connection.DeviceType

An abstract class that defines and implements the additional method partitionCommands(), which calls the analogous method in xact.templates.DocumentType from the Base-application.

## xact.connection.RuleBasedDeviceType
* BaseType: xact.connection.DeviceTypeWithMultilineSupport

### Implemented methods:

From the methods described below, isResponseComplete() is directly called by the send()-method of xact.telnet.TelnetConnection and xact.ssh.SSHConnection, so its use is basically unavoidable. The other methods are optional, but are called when you use the xact.connection.Send-workflow described below. Note that this means a possible discrepancy in the handling of the autoresponses, since isResponseComplete() includes them in the data of the sent commands, but not in the responses; for that, you have to explicitly call removeDeviceSpecifics().


#### isResponseComplete
This method examines the response to a command that was just sent. The IGNORES-Rules are checked (see below), and if matched, those parts of the response are ignored. After that, the PROMPTS-Rules are checked. If a PROMPTS-Rule matches, the internal status-attribute is set accordingly. In case that the rule contains an autoresponse-part, that part is directly sent over the connection as an additional command. The reply to that will be stored in the internal autoresponse-cache, from which it can be retrieved via the removeDeviceSpecifics()-method (see below).


#### partitionCommands
Extracts a list of commands from a text document. For each non-empty line will a new command-object be created, except when a line-block of three or more lines matches a MULTILINE-Rule (see below), that line-block then will create a single command with line-breaks.


#### removeDeviceSpecifics
Inserts into the response the missing parts which were stored in the autoreponse-cache (see below); then clears that cache.

#### getState
Returns the value of the internal status-attribute that is set when handling the PROMPTS-Rules (see below).



## xact.connection.Send
A Workflow that translates a text document into a list of commands (see partitionCommands above). For each command, xact.connection.SingleSend will be called (see below).


## xact.connection.SingleSend
Handles a single command. Calls the send()-method of the connection, but also performs additional functionality by calling several appropriate methods of xact.templates.DocumentType and xact.connection.DeviceType.



## Parsing of configuration Files
When subclassing the RuleBasedDeviceType-class, it is expected that a configuration file is included in the application directories, with the name of the subclass followed by suffix ".conf" as filename.

This configuration file will be parsed line-by-line to provide three lists of rules: PROMPTS-Rules, MULTILINE-Rules and IGNORES-Rules. 


#### PROMPTS-Rules
Syntax: 
```<command pattern>;<prompt pattern>[;<state>[;<autoresponse>]]```

PROMPTS-Rules describe replies to a command. If the patterns for the command and prompt (i.e. request and reply) match, the internal status-attribute will be set to ```<state>```, and, if ```<autoresponse>``` is given, that will be sent directly afterwards as additional command.


#### MULTILINE-Rules
Syntax: 
```<command start pattern>;<middle pattern>;<end pattern>```

MULTILINE-Rules describe commands that contain line breaks. The start pattern must match the first line of the command, the end pattern the last line, and the middle pattern must match all lines in between.


#### IGNORES-Rules
Syntax: 
```<command pattern>;<ignore pattern>```

IGNORES-Rules describe parts of command replies that will be ignored, i.e. removed before matching the PROMPTS-Rules.

### Example Configuration File

<details>

<summary>Example.conf</summary>

```
# 
# This file contains rules used by xact.connection.RuleBasedDeviceType.
# The rules determine the behaviour of the device in regards to
# 1. Prompt detection and automatic responses
# 2. Multiline command detection
# 
# Lines beginning with # are comments.
# Empty lines are ignored.
# Encoding: 
# This file is parsed in UTF8.
# The following characters will be unescaped (must be escaped in the rules):
# ; -> \;
# \n, \r, \t
# \ -> \\
# whitespaces inside of rules/regular expressions will not be removed.
#
# All rules will be tried in the same order as they are defined here.
# Only the first matching rule will be used.
# 
#
#
# PROMPTS-Rules:
# ---------------------
# Prompt-Rules consist of up to 4 parts, separated by semicolons (;):
# 1. command pattern (regexp): The rule is used, if the current command matches this pattern
#    Examples:
#    - Empty Pattern means that the command is a single line break
#    - Pattern = ".*": All commands match this pattern, even multi line commands
# 2. prompt pattern (regexp): The rule is used, if the current prompt matches this pattern
#    Examples:
#    - ".*\nPassword: ": If the prompt asks for a password, a pattern like this could be used
# 3. resulting state (optional): The device type holds a state that is set by matching rules that define a state.
#    If the state is empty or not set (no second semicolon), the state will not change, when this prompt is detected.
#    This information is used by the xact.connection:Send Workflow to ensure (if validation is enabled in the SendParameters)
#    that the device does not change its state during the execution of a set of commands.
# 4. automatic response (optional): When the prompt is successfuly detected by matching 1. and 2., this automatic response
#    is sent to the device.
#
#
# Examples:
# 1. Does not set state, but has automatic response:
#.*;Are you sure you want to restore factory settings?(Y/N):;;Y
# 2. Differentiate states between config mode and normal mode:
# .*;.*gippe9(config.*)# ;Config
# .*;.*gippe9# ;Normal
#
#
# Attention: Please note that prompts may typically contain the "echo" of the command. Thus the prompt patterns typically start with .*
#
#
#
# MULTILINE-Rules:
# ---------------------
# Multiline detection is done in the partitionCommands() service on the commands contained in the document 
# that is the input for the xact.connection.Send Workflow.
# Multiline Rules consist of 3 parts, separated by semicolons:
# 1. command start pattern (regexp)
# 2. middle pattern (regexp)
# 3. end pattern (regexp)
# The document is split in lines separated by linebreaks ('\n'). Each line is either part of a multiline command or
# a standalone command. To detect the lines of a multiline command the rules are used as follows:
# - Check if a line matches the start pattern.
# - if true try to match the following lines to the middle pattern, until the end pattern is found
# - A multiline command is successfully found when the start pattern and end pattern is found separated only by middle patterns.
# - There must not be a line that matches the middle pattern.
# Example:
# echo "first
# second"
# could be matched by the rule (start with quotes, end with quotes, don't have quotes in between):
# [^"]*"[^"]*;[^"]*;.*"
#
# When a multiline command is sent, there is no need to try to detect prompts in between sending the lines of the command.
#
#
# IGNORES-Rules
# Partial text of the response of the device will be ignored for prompt detection if they match one of the Ignore Rules.
# A Ignore Rule consists of 2 parts, separated by semicolon:
# 1. command pattern (regexp)
# 2. pattern for the text to ignore (regexp)
# Ignore Patterns do not apply to single lines but to the whole response. 
#

PROMPTS
#<command pattern>;<prompt pattern>[;<state>[;<autoresponse>]]


MULTILINE
#<command start pattern>;<middle pattern>;<end pattern>


IGNORES
#<command pattern>;<ignore pattern>

```

</details>
