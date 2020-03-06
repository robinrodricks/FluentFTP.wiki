## FtpClient.OpenWrite()


<a name='M-FluentFTP-FtpClient-BeginOpenWrite-System-String,System-AsyncCallback,System-Object-'></a>
### BeginOpenWrite(path,callback,state)

Begins an asynchronous operation to open the specified file for writing

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Full or relative path of the file |
| callback | [AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | Async callback |
| state | [Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State object |




<a name='M-FluentFTP-FtpClient-BeginOpenWrite-System-String,FluentFTP-FtpDataType,System-AsyncCallback,System-Object-'></a>
### BeginOpenWrite(path,type,callback,state)

Begins an asynchronous operation to open the specified file for writing

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Full or relative path of the file |
| type | [FtpDataType](https://github.com/robinrodricks/FluentFTP/wiki/Enum-FtpDataType) | ASCII/Binary |
| callback | [AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | Async callback |
| state | [Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State object |





<a name='M-FluentFTP-FtpClient-EndOpenWrite-System-IAsyncResult-'></a>
### EndOpenWrite(ar)

Ends a call to [](#o-BeginOpenWrite 'BeginOpenWrite')

##### Returns

A writable stream

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ar | [IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') | [IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') returned from [](#o-BeginOpenWrite 'BeginOpenWrite') |




<a name='M-FluentFTP-FtpClient-OpenWrite-System-String-'></a>
### OpenWrite(path)

Opens the specified file for writing. Please call GetReply() after you have successfully transfered the file to read the "OK" command sent by the server and prevent stale data on the socket.

##### Returns

A stream for writing to the file on the server

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Full or relative path of the file |




<a name='M-FluentFTP-FtpClient-OpenWrite-System-String,FluentFTP-FtpDataType-'></a>
### OpenWrite(path,type)

Opens the specified file for writing. Please call GetReply() after you have successfully transfered the file to read the "OK" command sent by the server and prevent stale data on the socket.

##### Returns

A stream for writing to the file on the server

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Full or relative path of the file |
| type | [FtpDataType](https://github.com/robinrodricks/FluentFTP/wiki/Enum-FtpDataType) | ASCII/Binary |




<a name='M-FluentFTP-FtpClient-OpenWrite-System-String,FluentFTP-FtpDataType,System-Boolean-'></a>
### OpenWrite(path,type,checkIfFileExists)

Opens the specified file for writing. Please call GetReply() after you have successfully transfered the file to read the "OK" command sent by the server and prevent stale data on the socket.

##### Returns

A stream for writing to the file on the server

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Full or relative path of the file |
| type | [FtpDataType](https://github.com/robinrodricks/FluentFTP/wiki/Enum-FtpDataType) | ASCII/Binary |
| checkIfFileExists | [Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Only set this to false if you are SURE that the file does not exist. If true, it reads the file size and saves it into the stream length. |




<a name='M-FluentFTP-FtpClient-OpenWriteAsync-System-String,FluentFTP-FtpDataType,System-Boolean,System-Threading-CancellationToken-'></a>
### OpenWriteAsync(path,type,checkIfFileExists,token)

Opens the specified file for writing. Please call GetReply() after you have successfully transfered the file to read the "OK" command sent by the server and prevent stale data on the socket.

##### Returns

A stream for writing to the file on the server

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Full or relative path of the file |
| type | [FtpDataType](https://github.com/robinrodricks/FluentFTP/wiki/Enum-FtpDataType) | ASCII/Binary |
| checkIfFileExists | [Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Only set this to false if you are SURE that the file does not exist. If true, it reads the file size and saves it into the stream length. |
| token | [CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:CancellationToken 'CancellationToken') | Cancellation Token |




<a name='M-FluentFTP-FtpClient-OpenWriteAsync-System-String,FluentFTP-FtpDataType,System-Threading-CancellationToken-'></a>
### OpenWriteAsync(path,type,token)

Opens the specified file for writing. Please call GetReply() after you have successfully transfered the file to read the "OK" command sent by the server and prevent stale data on the socket. asynchronously

##### Returns

A stream for writing to the file on the server

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Full or relative path of the file |
| type | [FtpDataType](https://github.com/robinrodricks/FluentFTP/wiki/Enum-FtpDataType) | ASCII/Binary |
| token | [CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:CancellationToken 'CancellationToken') | Cancellation Token |




<a name='M-FluentFTP-FtpClient-OpenWriteAsync-System-String,System-Threading-CancellationToken-'></a>
### OpenWriteAsync(path,token,token)

Opens the specified file for writing. Please call GetReply() after you have successfully transfered the file to read the "OK" command sent by the server and prevent stale data on the socket. asynchronously

##### Returns

A stream for writing to the file on the server

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Full or relative path of the file |
| token | [CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:CancellationToken 'CancellationToken') | Cancellation Token |
