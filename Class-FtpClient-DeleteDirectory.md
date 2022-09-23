## FtpClient.DeleteDirectory()

<a name='M-FluentFTP-FtpClient-BeginDeleteDirectory-System-String,System-AsyncCallback,System-Object-'></a>
### BeginDeleteDirectory(path,callback,state)

Begins an asynchronous operation to delete the specified directory and all its contents.

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path of the directory to delete |
| callback | [AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | Async callback |
| state | [Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State object |




<a name='M-FluentFTP-FtpClient-BeginDeleteDirectory-System-String,FluentFTP-FtpListOption,System-AsyncCallback,System-Object-'></a>
### BeginDeleteDirectory(path,options,callback,state)

Begins an asynchronous operation to delete the specified directory and all its contents.

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path of the directory to delete |
| options | [FtpListOption](https://github.com/robinrodricks/FluentFTP/wiki/Enum-FtpListOption) | Useful to delete hidden files or dot-files. |
| callback | [AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | Async callback |
| state | [Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State object |





<a name='M-FluentFTP-FtpClient-EndDeleteDirectory-System-IAsyncResult-'></a>
### EndDeleteDirectory(ar)

Ends a call to [](#o-BeginDeleteDirectory 'BeginDeleteDirectory')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ar | [IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') | IAsyncResult returned from BeginDeleteDirectory |





<a name='M-FluentFTP-FtpClient-DeleteDirectory-System-String-'></a>
### DeleteDirectory(path)

Deletes the specified directory and all its contents.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path of the directory to delete |




<a name='M-FluentFTP-FtpClient-DeleteDirectory-System-String,FluentFTP-FtpListOption-'></a>
### DeleteDirectory(path,options)

Deletes the specified directory and all its contents.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path of the directory to delete |
| options | [FtpListOption](https://github.com/robinrodricks/FluentFTP/wiki/Enum-FtpListOption) | Useful to delete hidden files or dot-files. |




<a name='M-FluentFTP-FtpClient-DeleteDirectoryAsync-System-String,System-Threading-CancellationToken-'></a>
### DeleteDirectoryAsync(path,token)

Asynchronously removes a directory and all its contents.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path of the directory to delete |
| token | [CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:CancellationToken 'CancellationToken') | Cancellation Token |




<a name='M-FluentFTP-FtpClient-DeleteDirectoryAsync-System-String,FluentFTP-FtpListOption,System-Threading-CancellationToken-'></a>
### DeleteDirectoryAsync(path,options,token)

Asynchronously removes a directory and all its contents.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path of the directory to delete |
| options | [FtpListOption](https://github.com/robinrodricks/FluentFTP/wiki/Enum-FtpListOption) | Useful to delete hidden files or dot-files. |
| token | [CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:CancellationToken 'CancellationToken') | Cancellation Token |
