## FtpClient.FileExists()

<a name='M-FluentFTP-FtpClient-BeginFileExists-System-String,System-AsyncCallback,System-Object-'></a>
### BeginFileExists(path,callback,state)

Begins an asynchronous operation to check if a file exists on the 
server by taking a  file listing of the parent directory in the path
and comparing the results the path supplied.

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the file |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | Async callback |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State object |




<a name='M-FluentFTP-FtpClient-EndFileExists-System-IAsyncResult-'></a>
### EndFileExists(ar)

Ends a call to [](#o-BeginFileExists 'BeginFileExists')

##### Returns

True if the file exists, false otherwise

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ar | [System.IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') | IAsyncResult returned from [](#o-BeginFileExists 'BeginFileExists') |






<a name='M-FluentFTP-FtpClient-FileExists-System-String-'></a>
### FileExists(path)

Checks if a file exists on the server.

##### Returns

True if the file exists

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the file |





<a name='M-FluentFTP-FtpClient-FileExistsAsync-System-String,System-Threading-CancellationToken-'></a>
### FileExistsAsync(path,token)

Checks if a file exists on the server asynchronously.

##### Returns

True if the file exists, false otherwise

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the file |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

