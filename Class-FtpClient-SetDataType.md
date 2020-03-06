## FtpClient.SetDataType()

<a name='M-FluentFTP-FtpClient-BeginSetDataType-FluentFTP-FtpDataType,System-AsyncCallback,System-Object-'></a>
### BeginSetDataType(type,callback,state)

Begins an asynchronous operation to set the data type of information sent over the data stream

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| type | [FtpDataType](https://github.com/robinrodricks/FluentFTP/wiki/Enum-FtpDataType) | ASCII/Binary |
| callback | [AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | Async callback |
| state | [Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State object |





<a name='M-FluentFTP-FtpClient-EndSetDataType-System-IAsyncResult-'></a>
### EndSetDataType(ar)

Ends a call to [BeginSetDataType](#M-FluentFTP-FtpClient-BeginSetDataType-FluentFTP-FtpDataType,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginSetDataType(FluentFTP.FtpDataType,System.AsyncCallback,System.Object)')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ar | [IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') | IAsyncResult returned from [BeginSetDataType](#M-FluentFTP-FtpClient-BeginSetDataType-FluentFTP-FtpDataType,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginSetDataType(FluentFTP.FtpDataType,System.AsyncCallback,System.Object)') |





<a name='M-FluentFTP-FtpClient-SetDataType-FluentFTP-FtpDataType-'></a>
### SetDataType(type)

Sets the data type of information sent over the data stream

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| type | [FtpDataType](https://github.com/robinrodricks/FluentFTP/wiki/Enum-FtpDataType) | ASCII/Binary |




<a name='M-FluentFTP-FtpClient-SetDataTypeAsync-FluentFTP-FtpDataType,System-Threading-CancellationToken-'></a>
### SetDataTypeAsync(type,token)

Sets the data type of information sent over the data stream asynchronously

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| type | [FtpDataType](https://github.com/robinrodricks/FluentFTP/wiki/Enum-FtpDataType) | ASCII/Binary |
| token | [CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:CancellationToken 'CancellationToken') | Cancellation Token |




<a name='M-FluentFTP-FtpClient-SetDataTypeNoLock-FluentFTP-FtpDataType-'></a>
### SetDataTypeNoLock(type)

Internal method that handles actually setting the data type.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| type | [FtpDataType](https://github.com/robinrodricks/FluentFTP/wiki/Enum-FtpDataType) | ASCII/Binary. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [FtpCommandException](https://github.com/robinrodricks/FluentFTP/wiki/Class-FtpCommandException) | Thrown when a FTP Command error condition occurs. |
| [FtpException](https://github.com/robinrodricks/FluentFTP/wiki/Class-FtpException) | Thrown when a FTP error condition occurs. |

##### Remarks

This method doesn't do any locking to prevent recursive lock scenarios.  Callers must do their own locking.




<a name='M-FluentFTP-FtpClient-SetDataTypeNoLockAsync-FluentFTP-FtpDataType,System-Threading-CancellationToken-'></a>
### SetDataTypeNoLockAsync(type,token)

Sets the data type of information sent over the data stream asynchronously

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| type | [FtpDataType](https://github.com/robinrodricks/FluentFTP/wiki/Enum-FtpDataType) | ASCII/Binary |
| token | [CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:CancellationToken 'CancellationToken') | Cancellation Token |
