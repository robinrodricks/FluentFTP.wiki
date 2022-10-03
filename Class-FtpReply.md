## FtpReply

Represents a reply to an event on the server

<a name='P-FluentFTP-FtpReply-Code'></a>
### Code

The status code of the response

<a name='P-FluentFTP-FtpReply-ErrorMessage'></a>
### ErrorMessage

Gets the error message including any informational output
that was sent by the server. Sometimes the final response
line doesn't contain anything informative as to what was going
on with the server. Instead it may send information messages so
in an effort to give as meaningful as a response as possible
the informational messages will be included in the error.

<a name='P-FluentFTP-FtpReply-InfoMessages'></a>
### InfoMessages

Informational messages sent from the server

<a name='P-FluentFTP-FtpReply-Message'></a>
### Message

The message, if any, that the server sent with the response

<a name='P-FluentFTP-FtpReply-Success'></a>
### Success

General success or failure of the last command executed

<a name='P-FluentFTP-FtpReply-Type'></a>
### Type

The type of response received from the last command executed

<a name='P-FluentFTP-FtpReply-Command'></a>
### Command

The command that provoked this reply, if available.