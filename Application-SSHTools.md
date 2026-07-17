

The "SSHTools" application contains a shared library with tools to examine text documents for errors (intended to be used on replies to ssh commands).


## xact.ssh.ErrorConditions

Creates two lists of regular expressions (in form of yet uncompiled strings): regexePlus and regexeMinus.

The constructor parses a file at the path given in the input parameter.

Lines starting with "#" are ignored.

Lines starting with "+ " are added to the regexePlus-list, lines starting with "- " to the regexeMinus-List.


## xact.ssh.SSHTools

### Method checkForError
Input parameters:
* String output
* ErrorConditions conditions
* String indicatorForErrors

* Output: boolean

From the input parameter conditions the regexePlus and regexeMinus are extracted.

The parameter output is split into lines.

For each line, for all elements of regexePlus and regexeMinus, checks are performed:

Unless the line is empty, it is tried to match against all regular expressions in regexeMinus (black list). If one or more matches, that is interpreted that an error was discovered, and the checkForError-method finished with return value true.

If the input parameter indicatorForErrors is null or empty, no more checks are performed.

Otherwise, if the line starts with the string value of indicatorForErrors, it is checked if the line matches any of the regular expressions in regexePlus (white list). If yes, it means that the line is interpreted as containing no error, and the checks are coninued with the next line. But if no regexp in regexePlus matches, the line does signify an error, and the checkForError-method finished with return value true.

If the checks for all lines finish without matching an error, the method returns false.


