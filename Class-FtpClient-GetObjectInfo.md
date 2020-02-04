## FtpClient.GetObjectInfo()

<a name='M-FluentFTP-FtpClient-BeginGetObjectInfo-System-String,System-Boolean,System-AsyncCallback,System-Object-'></a>
### BeginGetObjectInfo(path,dateModified,callback,state)

Begins an asynchronous operation to return information about a remote file system object.

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Path of the file or folder |
| dateModified | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Get the accurate modified date using another MDTM command |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | Async Callback |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State object |

##### Remarks

You should check the [Capabilities](#P-FluentFTP-FtpClient-Capabilities 'FluentFTP.FtpClient.Capabilities') property for the [MLSD](#F-FluentFTP-FtpCapability-MLSD 'FluentFTP.FtpCapability.MLSD') 
flag before calling this method. Failing to do so will result in an InvalidOperationException
 being thrown when the server does not support machine listings. Returns null if the server response can't
be parsed or the server returns a failure completion code. The error for a failure
is logged with FtpTrace. No exception is thrown on error because that would negate
the usefulness of this method for checking for the existence of an object.





<a name='M-FluentFTP-FtpClient-EndGetObjectInfo-System-IAsyncResult-'></a>
### EndGetObjectInfo(ar)

Ends a call to [BeginGetObjectInfo](#M-FluentFTP-FtpClient-BeginGetObjectInfo-System-String,System-Boolean,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginGetObjectInfo(System.String,System.Boolean,System.AsyncCallback,System.Object)')

##### Returns

A [FtpListItem](#T-FluentFTP-FtpListItem 'FluentFTP.FtpListItem') if the command succeeded, or null if there was a problem.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ar | [System.IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') | IAsyncResult returned from [BeginGetObjectInfo](#M-FluentFTP-FtpClient-BeginGetObjectInfo-System-String,System-Boolean,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginGetObjectInfo(System.String,System.Boolean,System.AsyncCallback,System.Object)') |






<a name='M-FluentFTP-FtpClient-GetObjectInfo-System-String,System-Boolean-'></a>
### GetObjectInfo(path,dateModified)

Returns information about a file system object. Returns null if the server response can't
be parsed or the server returns a failure completion code. The error for a failure
is logged with FtpTrace. No exception is thrown on error because that would negate
the usefulness of this method for checking for the existence of an object.

##### Returns

A FtpListItem object

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The path of the file or folder |
| dateModified | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Get the accurate modified date using another MDTM command |




<a name='M-FluentFTP-FtpClient-GetObjectInfoAsync-System-String,System-Boolean-'></a>
### GetObjectInfoAsync(path,dateModified)

Return information about a remote file system object asynchronously.

##### Returns

A [FtpListItem](#T-FluentFTP-FtpListItem 'FluentFTP.FtpListItem') if the command succeeded, or null if there was a problem.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Path of the item to retrieve information about |
| dateModified | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Get the accurate modified date using another MDTM command |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.InvalidOperationException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.InvalidOperationException 'System.InvalidOperationException') | Thrown if the server does not support this Capability |

##### Remarks

You should check the [Capabilities](#P-FluentFTP-FtpClient-Capabilities 'FluentFTP.FtpClient.Capabilities') property for the [MLSD](#F-FluentFTP-FtpCapability-MLSD 'FluentFTP.FtpCapability.MLSD') 
flag before calling this method. Failing to do so will result in an InvalidOperationException
being thrown when the server does not support machine listings. Returns null if the server response can't
be parsed or the server returns a failure completion code. The error for a failure
is logged with FtpTrace. No exception is thrown on error because that would negate
the usefulness of this method for checking for the existence of an object.

