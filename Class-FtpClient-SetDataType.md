## FtpClient.SetDataType()

<a name='M-FluentFTP-FtpClient-BeginSetDataType-FluentFTP-FtpDataType,System-AsyncCallback,System-Object-'></a>
### BeginSetDataType(type,callback,state)

Begins an asynchronous operation to set the data type of information sent over the data stream

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| type | [FluentFTP.FtpDataType](#T-FluentFTP-FtpDataType 'FluentFTP.FtpDataType') | ASCII/Binary |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | Async callback |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State object |





<a name='M-FluentFTP-FtpClient-EndSetDataType-System-IAsyncResult-'></a>
### EndSetDataType(ar)

Ends a call to [BeginSetDataType](#M-FluentFTP-FtpClient-BeginSetDataType-FluentFTP-FtpDataType,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginSetDataType(FluentFTP.FtpDataType,System.AsyncCallback,System.Object)')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ar | [System.IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') | IAsyncResult returned from [BeginSetDataType](#M-FluentFTP-FtpClient-BeginSetDataType-FluentFTP-FtpDataType,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginSetDataType(FluentFTP.FtpDataType,System.AsyncCallback,System.Object)') |





<a name='M-FluentFTP-FtpClient-SetDataType-FluentFTP-FtpDataType-'></a>
### SetDataType(type)

Sets the data type of information sent over the data stream

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| type | [FluentFTP.FtpDataType](#T-FluentFTP-FtpDataType 'FluentFTP.FtpDataType') | ASCII/Binary |




<a name='M-FluentFTP-FtpClient-SetDataTypeAsync-FluentFTP-FtpDataType,System-Threading-CancellationToken-'></a>
### SetDataTypeAsync(type,token)

Sets the data type of information sent over the data stream asynchronously

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| type | [FluentFTP.FtpDataType](#T-FluentFTP-FtpDataType 'FluentFTP.FtpDataType') | ASCII/Binary |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |




<a name='M-FluentFTP-FtpClient-SetDataTypeNoLock-FluentFTP-FtpDataType-'></a>
### SetDataTypeNoLock(type)

Internal method that handles actually setting the data type.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| type | [FluentFTP.FtpDataType](#T-FluentFTP-FtpDataType 'FluentFTP.FtpDataType') | ASCII/Binary. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [FluentFTP.FtpCommandException](#T-FluentFTP-FtpCommandException 'FluentFTP.FtpCommandException') | Thrown when a FTP Command error condition occurs. |
| [FluentFTP.FtpException](#T-FluentFTP-FtpException 'FluentFTP.FtpException') | Thrown when a FTP error condition occurs. |

##### Remarks

This method doesn't do any locking to prevent recursive lock scenarios.  Callers must do their own locking.




<a name='M-FluentFTP-FtpClient-SetDataTypeNoLockAsync-FluentFTP-FtpDataType,System-Threading-CancellationToken-'></a>
### SetDataTypeNoLockAsync(type,token)

Sets the data type of information sent over the data stream asynchronously

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| type | [FluentFTP.FtpDataType](#T-FluentFTP-FtpDataType 'FluentFTP.FtpDataType') | ASCII/Binary |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |
