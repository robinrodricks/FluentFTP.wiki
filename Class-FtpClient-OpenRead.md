## FtpClient.OpenRead()


<a name='M-FluentFTP-FtpClient-BeginOpenRead-System-String,System-AsyncCallback,System-Object-'></a>
### BeginOpenRead(path,callback,state)

Begins an asynchronous operation to open the specified file for reading

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path of the file |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | Async Callback |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State object |




<a name='M-FluentFTP-FtpClient-BeginOpenRead-System-String,FluentFTP-FtpDataType,System-AsyncCallback,System-Object-'></a>
### BeginOpenRead(path,type,callback,state)

Opens the specified file for reading

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path of the file |
| type | [FluentFTP.FtpDataType](#T-FluentFTP-FtpDataType 'FluentFTP.FtpDataType') | ASCII/Binary |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | Async Callback |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State object |




<a name='M-FluentFTP-FtpClient-BeginOpenRead-System-String,System-Int64,System-AsyncCallback,System-Object-'></a>
### BeginOpenRead(path,restart,callback,state)

Begins an asynchronous operation to open the specified file for reading

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path of the file |
| restart | [System.Int64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int64 'System.Int64') | Resume location |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | Async Callback |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State object |




<a name='M-FluentFTP-FtpClient-BeginOpenRead-System-String,FluentFTP-FtpDataType,System-Int64,System-AsyncCallback,System-Object-'></a>
### BeginOpenRead(path,type,restart,callback,state)

Begins an asynchronous operation to open the specified file for reading

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path of the file |
| type | [FluentFTP.FtpDataType](#T-FluentFTP-FtpDataType 'FluentFTP.FtpDataType') | ASCII/Binary |
| restart | [System.Int64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int64 'System.Int64') | Resume location |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | Async Callback |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State object |





<a name='M-FluentFTP-FtpClient-EndOpenRead-System-IAsyncResult-'></a>
### EndOpenRead(ar)

Ends a call to [](#o-BeginOpenRead 'BeginOpenRead')

##### Returns

A readable stream of the remote file

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ar | [System.IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') | [IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') returned from [](#o-BeginOpenRead 'BeginOpenRead') |




<a name='M-FluentFTP-FtpClient-OpenRead-System-String-'></a>
### OpenRead(path)

Opens the specified file for reading

##### Returns

A stream for reading the file on the server

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path of the file |




<a name='M-FluentFTP-FtpClient-OpenRead-System-String,FluentFTP-FtpDataType-'></a>
### OpenRead(path,type)

Opens the specified file for reading

##### Returns

A stream for reading the file on the server

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path of the file |
| type | [FluentFTP.FtpDataType](#T-FluentFTP-FtpDataType 'FluentFTP.FtpDataType') | ASCII/Binary |




<a name='M-FluentFTP-FtpClient-OpenRead-System-String,FluentFTP-FtpDataType,System-Boolean-'></a>
### OpenRead(path,type,checkIfFileExists)

Opens the specified file for reading

##### Returns

A stream for reading the file on the server

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path of the file |
| type | [FluentFTP.FtpDataType](#T-FluentFTP-FtpDataType 'FluentFTP.FtpDataType') | ASCII/Binary |
| checkIfFileExists | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Only set this to false if you are SURE that the file does not exist. If true, it reads the file size and saves it into the stream length. |




<a name='M-FluentFTP-FtpClient-OpenRead-System-String,FluentFTP-FtpDataType,System-Int64-'></a>
### OpenRead(path,type,restart)

Opens the specified file for reading

##### Returns

A stream for reading the file on the server

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path of the file |
| type | [FluentFTP.FtpDataType](#T-FluentFTP-FtpDataType 'FluentFTP.FtpDataType') | ASCII/Binary |
| restart | [System.Int64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int64 'System.Int64') | Resume location |




<a name='M-FluentFTP-FtpClient-OpenRead-System-String,System-Int64-'></a>
### OpenRead(path,restart)

Opens the specified file for reading

##### Returns

A stream for reading the file on the server

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path of the file |
| restart | [System.Int64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int64 'System.Int64') | Resume location |




<a name='M-FluentFTP-FtpClient-OpenRead-System-String,System-Int64,System-Boolean-'></a>
### OpenRead(path,restart,checkIfFileExists)

Opens the specified file for reading

##### Returns

A stream for reading the file on the server

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path of the file |
| restart | [System.Int64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int64 'System.Int64') | Resume location |
| checkIfFileExists | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Only set this to false if you are SURE that the file does not exist. If true, it reads the file size and saves it into the stream length. |




<a name='M-FluentFTP-FtpClient-OpenRead-System-String,FluentFTP-FtpDataType,System-Int64,System-Boolean-'></a>
### OpenRead(path,type,restart,checkIfFileExists)

Opens the specified file for reading

##### Returns

A stream for reading the file on the server

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path of the file |
| type | [FluentFTP.FtpDataType](#T-FluentFTP-FtpDataType 'FluentFTP.FtpDataType') | ASCII/Binary |
| restart | [System.Int64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int64 'System.Int64') | Resume location |
| checkIfFileExists | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Only set this to false if you are SURE that the file does not exist. If true, it reads the file size and saves it into the stream length. |




<a name='M-FluentFTP-FtpClient-OpenReadAsync-System-String,FluentFTP-FtpDataType,System-Int64,System-Boolean,System-Threading-CancellationToken-'></a>
### OpenReadAsync(path,type,restart,checkIfFileExists,token)

Opens the specified file for reading asynchronously

##### Returns

A stream for reading the file on the server

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path of the file |
| type | [FluentFTP.FtpDataType](#T-FluentFTP-FtpDataType 'FluentFTP.FtpDataType') | ASCII/Binary |
| restart | [System.Int64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int64 'System.Int64') | Resume location |
| checkIfFileExists | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Only set this to false if you are SURE that the file does not exist. If true, it reads the file size and saves it into the stream length. |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |




<a name='M-FluentFTP-FtpClient-OpenReadAsync-System-String,FluentFTP-FtpDataType,System-Int64,System-Threading-CancellationToken-'></a>
### OpenReadAsync(path,type,restart,token)

Opens the specified file for reading asynchronously

##### Returns

A readable stream of the remote file

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path of the file |
| type | [FluentFTP.FtpDataType](#T-FluentFTP-FtpDataType 'FluentFTP.FtpDataType') | ASCII/Binary |
| restart | [System.Int64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int64 'System.Int64') | Resume location |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |




<a name='M-FluentFTP-FtpClient-OpenReadAsync-System-String,FluentFTP-FtpDataType,System-Threading-CancellationToken-'></a>
### OpenReadAsync(path,type,token)

Opens the specified file for reading asynchronously

##### Returns

A readable stream of the remote file

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path of the file |
| type | [FluentFTP.FtpDataType](#T-FluentFTP-FtpDataType 'FluentFTP.FtpDataType') | ASCII/Binary |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |




<a name='M-FluentFTP-FtpClient-OpenReadAsync-System-String,System-Int64,System-Threading-CancellationToken-'></a>
### OpenReadAsync(path,restart,token)

Opens the specified file for reading asynchronously

##### Returns

A readable stream of the remote file

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path of the file |
| restart | [System.Int64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int64 'System.Int64') | Resume location |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |




<a name='M-FluentFTP-FtpClient-OpenReadAsync-System-String,System-Threading-CancellationToken-'></a>
### OpenReadAsync(path,token,token)

Opens the specified file for reading asynchronously

##### Returns

A readable stream of the remote file

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path of the file |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |
