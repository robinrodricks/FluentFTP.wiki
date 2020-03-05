## FtpClient.GetFileSize()

<a name='M-FluentFTP-FtpClient-BeginGetFileSize-System-String,System-AsyncCallback,System-Object-'></a>
### BeginGetFileSize(path,callback,state)

Begins an asynchronous operation to retrieve the size of a remote file

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path of the file |
| callback | [AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | Async callback |
| state | [Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State object |




<a name='M-FluentFTP-FtpClient-EndGetFileSize-System-IAsyncResult-'></a>
### EndGetFileSize(ar)

Ends a call to [BeginGetFileSize](#M-FluentFTP-FtpClient-BeginGetFileSize-System-String,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginGetFileSize(System.String,System.AsyncCallback,System.Object)')

##### Returns

The size of the file, -1 if there was a problem.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ar | [IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') | IAsyncResult returned from [BeginGetFileSize](#M-FluentFTP-FtpClient-BeginGetFileSize-System-String,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginGetFileSize(System.String,System.AsyncCallback,System.Object)') |




<a name='M-FluentFTP-FtpClient-GetFileSize-System-String-'></a>
### GetFileSize(path)

Gets the size of a remote file, in bytes.

##### Returns

-1 if the command fails, otherwise the file size

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path of the file |




<a name='M-FluentFTP-FtpClient-GetFileSizeAsync-System-String,System-Threading-CancellationToken-'></a>
### GetFileSizeAsync(path,token)

Asynchronously gets the size of a remote file, in bytes.

##### Returns

The size of the file, -1 if there was a problem.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path of the file |
| token | [CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:CancellationToken 'CancellationToken') | Cancellation Token |

