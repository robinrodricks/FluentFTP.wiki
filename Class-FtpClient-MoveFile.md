## FtpClient.MoveFile()

<a name='M-FluentFTP-FtpClient-BeginMoveFile-System-String,System-String,FluentFTP-FtpRemoteExists,System-AsyncCallback,System-Object-'></a>
### BeginMoveFile(path,dest,existsMode,callback,state)

Begins an asynchronous operation to move a file on the remote file system, from one directory to another.
Always checks if the source file exists. Checks if the dest file exists based on the \`existsMode\` parameter.
Only throws exceptions for critical errors.

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the object |
| dest | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The new full or relative path including the new name of the object |
| existsMode | [FluentFTP.FtpRemoteExists](#T-FluentFTP-FtpRemoteExists 'FluentFTP.FtpRemoteExists') | Should we check if the dest file exists? And if it does should we overwrite/skip the operation? |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | Async callback |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State object |




<a name='M-FluentFTP-FtpClient-EndMoveFile-System-IAsyncResult-'></a>
### EndMoveFile(ar)

Ends a call to [BeginMoveFile](#M-FluentFTP-FtpClient-BeginMoveFile-System-String,System-String,FluentFTP-FtpRemoteExists,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginMoveFile(System.String,System.String,FluentFTP.FtpRemoteExists,System.AsyncCallback,System.Object)')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ar | [System.IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') | IAsyncResult returned from [BeginMoveFile](#M-FluentFTP-FtpClient-BeginMoveFile-System-String,System-String,FluentFTP-FtpRemoteExists,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginMoveFile(System.String,System.String,FluentFTP.FtpRemoteExists,System.AsyncCallback,System.Object)') |





<a name='M-FluentFTP-FtpClient-MoveFile-System-String,System-String,FluentFTP-FtpRemoteExists-'></a>
### MoveFile(path,dest,existsMode)

Moves a file on the remote file system from one directory to another.
Always checks if the source file exists. Checks if the dest file exists based on the \`existsMode\` parameter.
Only throws exceptions for critical errors.

##### Returns

Whether the file was moved

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the object |
| dest | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The new full or relative path including the new name of the object |
| existsMode | [FluentFTP.FtpRemoteExists](#T-FluentFTP-FtpRemoteExists 'FluentFTP.FtpRemoteExists') | Should we check if the dest file exists? And if it does should we overwrite/skip the operation? |




<a name='M-FluentFTP-FtpClient-MoveFileAsync-System-String,System-String,FluentFTP-FtpRemoteExists,System-Threading-CancellationToken-'></a>
### MoveFileAsync(path,dest,existsMode,token)

Moves a file asynchronously on the remote file system from one directory to another.
Always checks if the source file exists. Checks if the dest file exists based on the \`existsMode\` parameter.
Only throws exceptions for critical errors.

##### Returns

Whether the file was moved

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the object |
| dest | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The new full or relative path including the new name of the object |
| existsMode | [FluentFTP.FtpRemoteExists](#T-FluentFTP-FtpRemoteExists 'FluentFTP.FtpRemoteExists') | Should we check if the dest file exists? And if it does should we overwrite/skip the operation? |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |
