## FtpClient.DeleteFile()

<a name='M-FluentFTP-FtpClient-BeginDeleteFile-System-String,System-AsyncCallback,System-Object-'></a>
### BeginDeleteFile(path,callback,state)

Begins an asynchronous operation to delete the specified file on the server

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the file |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | Async callback |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State object |





<a name='M-FluentFTP-FtpClient-EndDeleteFile-System-IAsyncResult-'></a>
### EndDeleteFile(ar)

Ends a call to [BeginDeleteFile](#M-FluentFTP-FtpClient-BeginDeleteFile-System-String,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginDeleteFile(System.String,System.AsyncCallback,System.Object)')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ar | [System.IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') | IAsyncResult returned from BeginDeleteFile |




<a name='M-FluentFTP-FtpClient-DeleteFile-System-String-'></a>
### DeleteFile(path)

Deletes a file on the server

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the file |




<a name='M-FluentFTP-FtpClient-DeleteFileAsync-System-String,System-Threading-CancellationToken-'></a>
### DeleteFileAsync(path,token)

Deletes a file from the server asynchronously

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the file |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |
