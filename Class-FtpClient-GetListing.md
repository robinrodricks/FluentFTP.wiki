## FtpClient.GetListing()

<a name='M-FluentFTP-FtpClient-BeginGetListing-System-AsyncCallback,System-Object-'></a>
### BeginGetListing(callback,state)

Begins an asynchronous operation to get a file listing from the server. 
Each [FtpListItem](#T-FluentFTP-FtpListItem 'FluentFTP.FtpListItem') object returned contains information about the file that was able to be retrieved.

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | AsyncCallback method |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State object |

##### Remarks

If a [DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') property is equal to [MinValue](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime.MinValue 'System.DateTime.MinValue') then it means the 
date in question was not able to be retrieved. If the [Size](#F-FluentFTP-FtpListItem-Size 'FluentFTP.FtpListItem.Size') property
is equal to 0, then it means the size of the object could also not
be retrieved.





<a name='M-FluentFTP-FtpClient-BeginGetListing-System-String,System-AsyncCallback,System-Object-'></a>
### BeginGetListing(path,callback,state)

Begins an asynchronous operation to get a file listing from the server. 
Each [FtpListItem](#T-FluentFTP-FtpListItem 'FluentFTP.FtpListItem') object returned contains information about the file that was able to be retrieved.

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The path to list |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | AsyncCallback method |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State object |

##### Remarks

If a [DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') property is equal to [MinValue](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime.MinValue 'System.DateTime.MinValue') then it means the 
date in question was not able to be retrieved. If the [Size](#F-FluentFTP-FtpListItem-Size 'FluentFTP.FtpListItem.Size') property
is equal to 0, then it means the size of the object could also not
be retrieved.





<a name='M-FluentFTP-FtpClient-BeginGetListing-System-String,FluentFTP-FtpListOption,System-AsyncCallback,System-Object-'></a>
### BeginGetListing(path,options,callback,state)

Gets a file listing from the server asynchronously

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The path to list |
| options | [FluentFTP.FtpListOption](https://github.com/robinrodricks/FluentFTP/wiki/Enum-FtpListOption) | Options that dictate how the list operation is performed |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | AsyncCallback method |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State object |




<a name='M-FluentFTP-FtpClient-EndGetListing-System-IAsyncResult-'></a>
### EndGetListing(ar)

Ends a call to [](#o-BeginGetListing 'BeginGetListing')

##### Returns

An array of items retrieved in the listing

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ar | [System.IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') | IAsyncResult return from [](#o-BeginGetListing 'BeginGetListing') |








<a name='M-FluentFTP-FtpClient-GetListing'></a>
### GetListing()

Gets a file listing from the server from the current working directory. Each [FtpListItem](#T-FluentFTP-FtpListItem 'FluentFTP.FtpListItem') object returned
contains information about the file that was able to be retrieved.

##### Returns

An array of FtpListItem objects

##### Remarks

If a [DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') property is equal to [MinValue](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime.MinValue 'System.DateTime.MinValue') then it means the 
date in question was not able to be retrieved. If the [Size](#F-FluentFTP-FtpListItem-Size 'FluentFTP.FtpListItem.Size') property
is equal to 0, then it means the size of the object could also not
be retrieved.



<a name='M-FluentFTP-FtpClient-GetListing-System-String-'></a>
### GetListing(path)

Gets a file listing from the server. Each [FtpListItem](#T-FluentFTP-FtpListItem 'FluentFTP.FtpListItem') object returned
contains information about the file that was able to be retrieved.

##### Returns

An array of FtpListItem objects

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The path of the directory to list |

##### Remarks

If a [DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') property is equal to [MinValue](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime.MinValue 'System.DateTime.MinValue') then it means the 
date in question was not able to be retrieved. If the [Size](#F-FluentFTP-FtpListItem-Size 'FluentFTP.FtpListItem.Size') property
is equal to 0, then it means the size of the object could also not
be retrieved.



<a name='M-FluentFTP-FtpClient-GetListing-System-String,FluentFTP-FtpListOption-'></a>
### GetListing(path,options)

Gets a file listing from the server. Each [FtpListItem](#T-FluentFTP-FtpListItem 'FluentFTP.FtpListItem') object returned
contains information about the file that was able to be retrieved.

##### Returns

An array of FtpListItem objects

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The path of the directory to list |
| options | [FluentFTP.FtpListOption](https://github.com/robinrodricks/FluentFTP/wiki/Enum-FtpListOption) | Options that dictate how a list is performed and what information is gathered. |

##### Remarks

If a [DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') property is equal to [MinValue](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime.MinValue 'System.DateTime.MinValue') then it means the 
date in question was not able to be retrieved. If the [Size](#F-FluentFTP-FtpListItem-Size 'FluentFTP.FtpListItem.Size') property
is equal to 0, then it means the size of the object could also not
be retrieved.



<a name='M-FluentFTP-FtpClient-GetListingAsync-System-String,FluentFTP-FtpListOption,System-Threading-CancellationToken-'></a>
### GetListingAsync(path,options,token)

Gets a file listing from the server asynchronously. Each [FtpListItem](#T-FluentFTP-FtpListItem 'FluentFTP.FtpListItem') object returned
contains information about the file that was able to be retrieved.

##### Returns

An array of items retrieved in the listing

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The path to list |
| options | [FluentFTP.FtpListOption](https://github.com/robinrodricks/FluentFTP/wiki/Enum-FtpListOption) | Options that dictate how the list operation is performed |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

##### Remarks

If a [DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') property is equal to [MinValue](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime.MinValue 'System.DateTime.MinValue') then it means the 
date in question was not able to be retrieved. If the [Size](#F-FluentFTP-FtpListItem-Size 'FluentFTP.FtpListItem.Size') property
is equal to 0, then it means the size of the object could also not
be retrieved.



<a name='M-FluentFTP-FtpClient-GetListingAsync-System-String,System-Threading-CancellationToken-'></a>
### GetListingAsync(path,token)

Gets a file listing from the server asynchronously. Each [FtpListItem](#T-FluentFTP-FtpListItem 'FluentFTP.FtpListItem') object returned
contains information about the file that was able to be retrieved.

##### Returns

An array of items retrieved in the listing

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The path to list |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

##### Remarks

If a [DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') property is equal to [MinValue](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime.MinValue 'System.DateTime.MinValue') then it means the 
date in question was not able to be retrieved. If the [Size](#F-FluentFTP-FtpListItem-Size 'FluentFTP.FtpListItem.Size') property
is equal to 0, then it means the size of the object could also not
be retrieved.



<a name='M-FluentFTP-FtpClient-GetListingAsync-System-Threading-CancellationToken-'></a>
### GetListingAsync()

Gets a file listing from the server asynchronously. Each [FtpListItem](#T-FluentFTP-FtpListItem 'FluentFTP.FtpListItem') object returned
contains information about the file that was able to be retrieved.

##### Returns

An array of items retrieved in the listing

##### Remarks

If a [DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') property is equal to [MinValue](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime.MinValue 'System.DateTime.MinValue') then it means the 
date in question was not able to be retrieved. If the [Size](#F-FluentFTP-FtpListItem-Size 'FluentFTP.FtpListItem.Size') property
is equal to 0, then it means the size of the object could also not
be retrieved.



