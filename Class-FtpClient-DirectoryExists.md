## FtpClient.DirectoryExists()

<a name='M-FluentFTP-FtpClient-BeginDirectoryExists-System-String,System-AsyncCallback,System-Object-'></a>
### BeginDirectoryExists(path,callback,state)

Begins an asynchronous operation to test if the specified directory exists on the server. 
This method works by trying to change the working directory to
the path specified. If it succeeds, the directory is changed
back to the old working directory and true is returned. False
is returned otherwise and since the CWD failed it is assumed
the working directory is still the same.

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path of the directory to check for |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | Async callback |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State object |




<a name='M-FluentFTP-FtpClient-EndDirectoryExists-System-IAsyncResult-'></a>
### EndDirectoryExists(ar)

Ends a call to [BeginDirectoryExists](#M-FluentFTP-FtpClient-BeginDirectoryExists-System-String,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginDirectoryExists(System.String,System.AsyncCallback,System.Object)')

##### Returns

True if the directory exists. False otherwise.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ar | [System.IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') | IAsyncResult returned from BeginDirectoryExists |





<a name='M-FluentFTP-FtpClient-DirectoryExists-System-String-'></a>
### DirectoryExists(path)

Tests if the specified directory exists on the server. This
method works by trying to change the working directory to
the path specified. If it succeeds, the directory is changed
back to the old working directory and true is returned. False
is returned otherwise and since the CWD failed it is assumed
the working directory is still the same.

##### Returns

True if it exists, false otherwise.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The path of the directory |




<a name='M-FluentFTP-FtpClient-DirectoryExistsAsync-System-String,System-Threading-CancellationToken-'></a>
### DirectoryExistsAsync(path,token)

Tests if the specified directory exists on the server asynchronously. This
method works by trying to change the working directory to
the path specified. If it succeeds, the directory is changed
back to the old working directory and true is returned. False
is returned otherwise and since the CWD failed it is assumed
the working directory is still the same.

##### Returns

True if the directory exists. False otherwise.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path of the directory to check for |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |
