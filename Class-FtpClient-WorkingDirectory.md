## FtpClient.WorkingDirectory

<a name='M-FluentFTP-FtpClient-BeginGetWorkingDirectory-System-AsyncCallback,System-Object-'></a>
### BeginGetWorkingDirectory(callback,state)

Begins an asynchronous operation to get the working directory

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | Async callback |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State object |






<a name='M-FluentFTP-FtpClient-EndGetWorkingDirectory-System-IAsyncResult-'></a>
### EndGetWorkingDirectory(ar)

Ends a call to [BeginGetWorkingDirectory](#M-FluentFTP-FtpClient-BeginGetWorkingDirectory-System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginGetWorkingDirectory(System.AsyncCallback,System.Object)')

##### Returns

The current working directory

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ar | [System.IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') | IAsyncResult returned from [BeginGetWorkingDirectory](#M-FluentFTP-FtpClient-BeginGetWorkingDirectory-System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginGetWorkingDirectory(System.AsyncCallback,System.Object)') |




<a name='M-FluentFTP-FtpClient-BeginSetWorkingDirectory-System-String,System-AsyncCallback,System-Object-'></a>
### BeginSetWorkingDirectory(path,callback,state)

Begins an asynchronous operation to set the working directory on the server

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The directory to change to |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | Async Callback |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State object |






<a name='M-FluentFTP-FtpClient-EndSetWorkingDirectory-System-IAsyncResult-'></a>
### EndSetWorkingDirectory(ar)

Ends a call to [BeginSetWorkingDirectory](#M-FluentFTP-FtpClient-BeginSetWorkingDirectory-System-String,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginSetWorkingDirectory(System.String,System.AsyncCallback,System.Object)')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ar | [System.IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') | IAsyncResult returned from [BeginSetWorkingDirectory](#M-FluentFTP-FtpClient-BeginSetWorkingDirectory-System-String,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginSetWorkingDirectory(System.String,System.AsyncCallback,System.Object)') |





<a name='M-FluentFTP-FtpClient-GetWorkingDirectory'></a>
### GetWorkingDirectory()

Gets the current working directory

##### Returns

The current working directory, ./ if the response couldn't be parsed.



<a name='M-FluentFTP-FtpClient-GetWorkingDirectoryAsync-System-Threading-CancellationToken-'></a>
### GetWorkingDirectoryAsync()

Gets the current working directory asynchronously

##### Returns

The current working directory, ./ if the response couldn't be parsed.







<a name='M-FluentFTP-FtpClient-SetWorkingDirectory-System-String-'></a>
### SetWorkingDirectory(path)

Sets the work directory on the server

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The path of the directory to change to |




<a name='M-FluentFTP-FtpClient-SetWorkingDirectoryAsync-System-String,System-Threading-CancellationToken-'></a>
### SetWorkingDirectoryAsync(path,token)

Sets the working directory on the server asynchronously

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The directory to change to |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |


