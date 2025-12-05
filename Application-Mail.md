
# Example Workflow: Register EMail Account

### Mapping
* Output: xact.mail.enums.IMAP (empty object)

### Mapping
* Input: xact.mail.enums.IMAP
* Output: xact.mail.account.MailAccountParameter
* Attribute Mappings:
  * Name := \<Choose a name to register the mail account in xyna>
  * User := \<Account username on mail server, usually the mail address>
  * Password := \<Account password on mail server>
  * Host := \<Hostname or IP-address of mail server>
  * Account Protocol.Protocol := (parameter) IMAP
  * Account Protocol.Security := null
  * Account Protocol.Port := \<IMAP port of mail server, for example 143>
  * Transport Protocol.Port := \<SMTP port of mail server, for example 25>

### Service Call
* xact.mail.account.MailAccountManagement -> Register Mail Account


# Example Workflow: Send EMail

### Mapping
* Output: xact.mail.MailAccount
* Attribute Mappings:
  * Name := \<Name with which the mail account was registered in xyna in the example above>

### Mapping
* Output: xact.mail.MailAddress
* Attribute Mappings:
  * MailAddress := \<Mail address of Sender>

### Mapping
* Output: xact.mail.MailRecipient
* Attribute Mappings:
  * MailAddress := \<Mail address of recipient>

### Mapping
* Input: xact.mail.MailAddress (Resolve ambiguity by connecting to the sender address above)
* Input: xact.mail.MailRecipient
* Output: xact.mail.Mail
* Attribute Mappings:
  * Subject := \<Subject of mail to send>
  * Body.text := \<Text of the body of the mail to send>
  * Sender := (parameter) MailAddress
  * Recipients[0] := (parameter) MailRecipient

### Service Call
* xact.mail.MailAdapter -> send



# Example Workflow: Receive EMail

### Mapping
* Output: xact.mail.MailAccount
* Attribute Mappings:
  * Name := \<Name with which the mail account was registered in xyna in the example above>

### Mapping
* Output: xact.mail.ReceiveOptions
* Attribute Mappings:
  * Delete after Read := false

### Service Call
* xact.mail.MailAdapter -> receive

