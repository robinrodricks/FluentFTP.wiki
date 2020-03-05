## FtpException

FTP related error

<a name='M-FluentFTP-FtpException-#ctor-System-String-'></a>
### #ctor(message)

Initializes a new instance of the [FtpException](https://github.com/robinrodricks/FluentFTP/wiki/Class-FtpException) class.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| message | [String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The error message |

<a name='M-FluentFTP-FtpException-#ctor-System-String,System-Exception-'></a>
### #ctor(message,innerException)

Initializes a new instance of the [FtpException](https://github.com/robinrodricks/FluentFTP/wiki/Class-FtpException) class with an inner exception.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| message | [String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The error message that explains the reason for the exception. |
| innerException | [Exception](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Exception 'System.Exception') | The exception that is the cause of the current exception, or a null reference (Nothing in Visual Basic) if no inner exception is specified. |

<a name='M-FluentFTP-FtpException-#ctor-System-Runtime-Serialization-SerializationInfo,System-Runtime-Serialization-StreamingContext-'></a>
### #ctor()

Must be implemented so every Serializer can Deserialize the Exception
