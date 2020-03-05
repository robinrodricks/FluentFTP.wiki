## FtpCommandException

Exception triggered on command failures

<a name='M-FluentFTP-FtpCommandException-#ctor-System-String,System-String-'></a>
### #ctor(code,message)

Initializes a new instance of a FtpResponseException

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| code | [String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Status code |
| message | [String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Associated message |

<a name='M-FluentFTP-FtpCommandException-#ctor-FluentFTP-FtpReply-'></a>
### #ctor(reply)

Initializes a new instance of a FtpResponseException

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| reply | [FluentFTP.FtpReply](https://github.com/robinrodricks/FluentFTP/wiki/Class-FtpReply) | The FtpReply to build the exception from |

<a name='M-FluentFTP-FtpCommandException-#ctor-System-Runtime-Serialization-SerializationInfo,System-Runtime-Serialization-StreamingContext-'></a>
### #ctor()

Must be implemented so every Serializer can Deserialize the Exception

<a name='P-FluentFTP-FtpCommandException-CompletionCode'></a>
### CompletionCode

Gets the completion code associated with the response

<a name='P-FluentFTP-FtpCommandException-ResponseType'></a>
### ResponseType

The type of response received from the last command executed
