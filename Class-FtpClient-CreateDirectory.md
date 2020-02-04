## FtpClient.CreateDirectory()

<a name='M-FluentFTP-FtpClient-BeginCreateDirectory-System-String,System-AsyncCallback,System-Object-'></a>
### BeginCreateDirectory(path,callback,state)

Begins an asynchronous operation to create a remote directory. If the preceding
directories do not exist, then they are created.

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the new remote directory |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | Async callback |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State object |




<a name='M-FluentFTP-FtpClient-BeginCreateDirectory-System-String,System-Boolean,System-AsyncCallback,System-Object-'></a>
### BeginCreateDirectory(path,force,callback,state)

Begins an asynchronous operation to create a remote directory

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the new remote directory |
| force | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Try to create the whole path if the preceding directories do not exist |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | Async callback |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State object |





<a name='M-FluentFTP-FtpClient-EndCreateDirectory-System-IAsyncResult-'></a>
### EndCreateDirectory(ar)

Ends a call to [](#o-BeginCreateDirectory 'BeginCreateDirectory')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ar | [System.IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') | IAsyncResult returned from [](#o-BeginCreateDirectory 'BeginCreateDirectory') |





<a name='M-FluentFTP-FtpClient-CreateDirectory-System-String-'></a>
### CreateDirectory(path)

Creates a directory on the server. If the preceding
directories do not exist, then they are created.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the new remote directory |




<a name='M-FluentFTP-FtpClient-CreateDirectory-System-String,System-Boolean-'></a>
### CreateDirectory(path,force)

Creates a directory on the server

##### Returns

True if directory was created, false if it was skipped

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the new remote directory |
| force | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Try to force all non-existent pieces of the path to be created |




<a name='M-FluentFTP-FtpClient-CreateDirectoryAsync-System-String,System-Boolean,System-Threading-CancellationToken-'></a>
### CreateDirectoryAsync(path,force,token)

Creates a remote directory asynchronously

##### Returns

True if directory was created, false if it was skipped

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the new remote directory |
| force | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Try to create the whole path if the preceding directories do not exist |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |




<a name='M-FluentFTP-FtpClient-CreateDirectoryAsync-System-String,System-Threading-CancellationToken-'></a>
### CreateDirectoryAsync(path,token)

Creates a remote directory asynchronously. If the preceding
directories do not exist, then they are created.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the new remote directory |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

