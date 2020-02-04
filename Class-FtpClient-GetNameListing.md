## FtpClient.GetNameListing()

<a name='M-FluentFTP-FtpClient-BeginGetNameListing-System-String,System-AsyncCallback,System-Object-'></a>
### BeginGetNameListing(path,callback,state)

Begin an asynchronous operation to return a file/directory listing using the NLST command.

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The path of the directory to list |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | Async Callback |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State object |




<a name='M-FluentFTP-FtpClient-BeginGetNameListing-System-AsyncCallback,System-Object-'></a>
### BeginGetNameListing(callback,state)

Begin an asynchronous operation to return a file/directory listing using the NLST command.

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | Async Callback |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State object |





<a name='M-FluentFTP-FtpClient-EndGetNameListing-System-IAsyncResult-'></a>
### EndGetNameListing(ar)

Ends a call to [](#o-BeginGetNameListing 'BeginGetNameListing')

##### Returns

An array of file and directory names if any were returned.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ar | [System.IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') | IAsyncResult object returned from [](#o-BeginGetNameListing 'BeginGetNameListing') |






<a name='M-FluentFTP-FtpClient-GetNameListing'></a>
### GetNameListing()

Returns a file/directory listing using the NLST command.

##### Returns

A string array of file and directory names if any were returned.



<a name='M-FluentFTP-FtpClient-GetNameListing-System-String-'></a>
### GetNameListing(path)

Returns a file/directory listing using the NLST command.

##### Returns

A string array of file and directory names if any were returned.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The path of the directory to list |



<a name='M-FluentFTP-FtpClient-GetNameListingAsync-System-String,System-Threading-CancellationToken-'></a>
### GetNameListingAsync(path,token)

Returns a file/directory listing using the NLST command asynchronously

##### Returns

An array of file and directory names if any were returned.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The path of the directory to list |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |



<a name='M-FluentFTP-FtpClient-GetNameListingAsync-System-Threading-CancellationToken-'></a>
### GetNameListingAsync()

Returns a file/directory listing using the NLST command asynchronously

##### Returns

An array of file and directory names if any were returned.
