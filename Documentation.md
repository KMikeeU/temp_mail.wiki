# Documentation
You can refer to this documentation to get help on any Classes and Methods of this package. 

## `Tempmail(self, address=None)`
- *address* - str - A user specified address

### `Tempmail().address`
The Email address associated with the object.

### `Tempmail().recent`
A list of all emails received by the address

### `Tempmail().check(self)`
Adds new Emails to the Tempmail().recent list

returns a list of Email() objects

### `Tempmail().checkloop(self, callback=lambda m: m, async=True)`
Checks for new emails periodically
- *callback* - callable - A callable which will be called when a new email is received (an Email() object is passed as an argument)
- *async* - bool - defines whether the checks should be performed in the background
***

## `Email(self, author=None, content=None, to=None, subject=None)`
- *author* - str - The sender of the email
- *content* - str - The content of the email
- *to* - str - Who the email was sent to
- *subject* - str - The subject of the email

### `Email().author`
The sender of the email
### `Email().content`
The content of the email
### `Email().to`
Who the email was sent to
### `Email().subject`
The subject of the email
### `Email().links()`
returns a list of every link contained in an email body