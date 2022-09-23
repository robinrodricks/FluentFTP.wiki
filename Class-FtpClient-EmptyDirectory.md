## FtpClient.EmptyDirectory()

<a name='M-FluentFTP-FtpClient-BeginEmptyDirectory-System-String,System-AsyncCallback,System-Object-'></a>
### BeginEmptyDirectory(path,callback,state)

Begins an asynchronous operation to delete the contents of the specified directory.

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path of the directory to empty |
| callback | [AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | Async callback |
| state | [Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State object |




<a name='M-FluentFTP-FtpClient-BeginEmptyDirectory-System-String,FluentFTP-FtpListOption,System-AsyncCallback,System-Object-'></a>
### BeginEmptyDirectory(path,options,callback,state)

Begins an asynchronous operation to delete the contenst of the specified directory.

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path of the directory to empty |
| options | [FtpListOption](https://github.com/robinrodricks/FluentFTP/wiki/Enum-FtpListOption) | Useful to delete hidden files or dot-files. |
| callback | [AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | Async callback |
| state | [Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State object |





<a name='M-FluentFTP-FtpClient-EndEmptyDirectory-System-IAsyncResult-'></a>
### EndEmptyDirectory(ar)

Ends a call to [](#o-BeginEmptyDirectory 'BeginEmptyDirectory')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ar | [IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') | IAsyncResult returned from BeginEmptyDirectory |





<a name='M-FluentFTP-FtpClient-EmptyDirectory-System-String-'></a>
### EmptyDirectory(path)

Deletes the contents of the specified directory.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path of the directory to empty |




<a name='M-FluentFTP-FtpClient-EmptyDirectory-System-String,FluentFTP-FtpListOption-'></a>
### EmptyDirectory(path,options)

Deletes the contents of the specified directory.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path of the directory to empty |
| options | [FtpListOption](https://github.com/robinrodricks/FluentFTP/wiki/Enum-FtpListOption) | Useful to delete hidden files or dot-files. |




<a name='M-FluentFTP-FtpClient-EmptyDirectoryAsync-System-String,System-Threading-CancellationToken-'></a>
### EmptyDirectoryAsync(path,token)

Asynchronously removes a directory and all its contents.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path of the directory to empty |
| token | [CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:CancellationToken 'CancellationToken') | Cancellation Token |




<a name='M-FluentFTP-FtpClient-EmptyDirectoryAsync-System-String,FluentFTP-FtpListOption,System-Threading-CancellationToken-'></a>
### EmptyDirectoryAsync(path,options,token)

Asynchronously removes a directory and all its contents.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path of the directory to empty |
| options | [FtpListOption](https://github.com/robinrodricks/FluentFTP/wiki/Enum-FtpListOption) | Useful to delete hidden files or dot-files. |
| token | [CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:CancellationToken 'CancellationToken') | Cancellation Token |