
The "RegExp" application contains tools for manipulating strings with regular expressions.

## Example: Split String

### Mapping
* Output: base.text
* Attribute Mappings:
  * text = "abc_def+_ghi#++jkl"

### Mapping
* Output: xint.RegularExpression
* Attribute Mappings:
  * expression = "[_+#]+"

### Service Call
* xint.RegularExpressionUtils.split

The result is a base.Text-list ["abc", "def", "ghi", "jkl"]


## Example: Match Substring Groups

### Mapping
* Output: base.text
* Attribute Mappings:
  * text = "abc+##def--ghi"

### Mapping
* Output: xint.RegularExpression
* Attribute Mappings:
  * expression = "(\w+)([#+]+)(\w+)"

### Service Call
* xint.RegularExpressionUtils.matchRegularExpression

The result is a base.Text-list ["abc", "+##", "def"]

