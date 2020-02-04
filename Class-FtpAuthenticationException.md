## FtpAuthenticationException

Exception triggered on authentication failures

<a name='M-FluentFTP-FtpAuthenticationException-#ctor-System-String,System-String-'></a>
### #ctor(code,message)

Initializes a new instance of a FtpAuthenticationException

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| code | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Status code |
| message | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Associated message |

<a name='M-FluentFTP-FtpAuthenticationException-#ctor-FluentFTP-FtpReply-'></a>
### #ctor(reply)

Initializes a new instance of a FtpAuthenticationException

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| reply | [FluentFTP.FtpReply](#T-FluentFTP-FtpReply 'FluentFTP.FtpReply') | The FtpReply to build the exception from |

<a name='M-FluentFTP-FtpAuthenticationException-#ctor-System-Runtime-Serialization-SerializationInfo,System-Runtime-Serialization-StreamingContext-'></a>
### #ctor()

Must be implemented so every Serializer can Deserialize the Exception
