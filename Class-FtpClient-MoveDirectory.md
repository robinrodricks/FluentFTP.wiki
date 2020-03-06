## FtpClient.MoveDirectory()


<a name='M-FluentFTP-FtpClient-BeginMoveDirectory-System-String,System-String,FluentFTP-FtpRemoteExists,System-AsyncCallback,System-Object-'></a>
### BeginMoveDirectory(path,dest,existsMode,callback,state)

Begins an asynchronous operation to move a directory on the remote file system, from one directory to another.
Always checks if the source directory exists. Checks if the dest directory exists based on the \`existsMode\` parameter.
Only throws exceptions for critical errors.

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the object |
| dest | [String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The new full or relative path including the new name of the object |
| existsMode | [FtpRemoteExists](https://github.com/robinrodricks/FluentFTP/wiki/Enum-FtpRemoteExists) | Should we check if the dest directory exists? And if it does should we overwrite/skip the operation? |
| callback | [AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | Async callback |
| state | [Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State object |





<a name='M-FluentFTP-FtpClient-EndMoveDirectory-System-IAsyncResult-'></a>
### EndMoveDirectory(ar)

Ends a call to [BeginMoveDirectory](#M-FluentFTP-FtpClient-BeginMoveDirectory-System-String,System-String,FluentFTP-FtpRemoteExists,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginMoveDirectory(System.String,System.String,FluentFTP.FtpRemoteExists,System.AsyncCallback,System.Object)')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ar | [IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') | IAsyncResult returned from [BeginMoveDirectory](#M-FluentFTP-FtpClient-BeginMoveDirectory-System-String,System-String,FluentFTP-FtpRemoteExists,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginMoveDirectory(System.String,System.String,FluentFTP.FtpRemoteExists,System.AsyncCallback,System.Object)') |




<a name='M-FluentFTP-FtpClient-MoveDirectory-System-String,System-String,FluentFTP-FtpRemoteExists-'></a>
### MoveDirectory(path,dest,existsMode)

Moves a directory on the remote file system from one directory to another.
Always checks if the source directory exists. Checks if the dest directory exists based on the \`existsMode\` parameter.
Only throws exceptions for critical errors.

##### Returns

Whether the directory was moved

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the object |
| dest | [String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The new full or relative path including the new name of the object |
| existsMode | [FtpRemoteExists](https://github.com/robinrodricks/FluentFTP/wiki/Enum-FtpRemoteExists) | Should we check if the dest directory exists? And if it does should we overwrite/skip the operation? |





<a name='M-FluentFTP-FtpClient-MoveDirectoryAsync-System-String,System-String,FluentFTP-FtpRemoteExists,System-Threading-CancellationToken-'></a>
### MoveDirectoryAsync(path,dest,existsMode,token)

Moves a directory asynchronously on the remote file system from one directory to another.
Always checks if the source directory exists. Checks if the dest directory exists based on the \`existsMode\` parameter.
Only throws exceptions for critical errors.

##### Returns

Whether the directory was moved

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the object |
| dest | [String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The new full or relative path including the new name of the object |
| existsMode | [FtpRemoteExists](https://github.com/robinrodricks/FluentFTP/wiki/Enum-FtpRemoteExists) | Should we check if the dest directory exists? And if it does should we overwrite/skip the operation? |
| token | [CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:CancellationToken 'CancellationToken') | Cancellation Token |
