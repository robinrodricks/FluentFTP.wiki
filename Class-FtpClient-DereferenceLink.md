## FtpClient.DereferenceLink()

<a name='M-FluentFTP-FtpClient-BeginDereferenceLink-FluentFTP-FtpListItem,System-Int32,System-AsyncCallback,System-Object-'></a>
### BeginDereferenceLink(item,recMax,callback,state)

Begins an asynchronous operation to dereference a [FtpListItem](#T-FluentFTP-FtpListItem 'FluentFTP.FtpListItem') object

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| item | [FluentFTP.FtpListItem](#T-FluentFTP-FtpListItem 'FluentFTP.FtpListItem') | The item to dereference |
| recMax | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Maximum recursive calls |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | AsyncCallback |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State Object |




<a name='M-FluentFTP-FtpClient-BeginDereferenceLink-FluentFTP-FtpListItem,System-AsyncCallback,System-Object-'></a>
### BeginDereferenceLink(item,callback,state)

Begins an asynchronous operation to dereference a [FtpListItem](#T-FluentFTP-FtpListItem 'FluentFTP.FtpListItem') object. See the
[MaximumDereferenceCount](#P-FluentFTP-FtpClient-MaximumDereferenceCount 'FluentFTP.FtpClient.MaximumDereferenceCount') property for controlling
how deep this method will recurse before giving up.

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| item | [FluentFTP.FtpListItem](#T-FluentFTP-FtpListItem 'FluentFTP.FtpListItem') | The item to dereference |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | AsyncCallback |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State Object |





<a name='M-FluentFTP-FtpClient-EndDereferenceLink-System-IAsyncResult-'></a>
### EndDereferenceLink(ar)

Ends a call to [](#o-BeginDereferenceLink 'BeginDereferenceLink')

##### Returns

A [FtpListItem](#T-FluentFTP-FtpListItem 'FluentFTP.FtpListItem'), or null if the link can't be dereferenced

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ar | [System.IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') | IAsyncResult |





<a name='M-FluentFTP-FtpClient-DereferenceLink-FluentFTP-FtpListItem-'></a>
### DereferenceLink(item)

Recursively dereferences a symbolic link. See the
MaximumDereferenceCount property for controlling
how deep this method will recurse before giving up.

##### Returns

FtpListItem, null if the link can't be dereferenced

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| item | [FluentFTP.FtpListItem](#T-FluentFTP-FtpListItem 'FluentFTP.FtpListItem') | The symbolic link |




<a name='M-FluentFTP-FtpClient-DereferenceLink-FluentFTP-FtpListItem,System-Int32-'></a>
### DereferenceLink(item,recMax)

Recursively dereferences a symbolic link

##### Returns

FtpListItem, null if the link can't be dereferenced

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| item | [FluentFTP.FtpListItem](#T-FluentFTP-FtpListItem 'FluentFTP.FtpListItem') | The symbolic link |
| recMax | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The maximum depth of recursion that can be performed before giving up. |




<a name='M-FluentFTP-FtpClient-DereferenceLink-FluentFTP-FtpListItem,System-Int32,System-Int32@-'></a>
### DereferenceLink(item,recMax,count)

Dereference a FtpListItem object

##### Returns

FtpListItem, null if the link can't be dereferenced

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| item | [FluentFTP.FtpListItem](#T-FluentFTP-FtpListItem 'FluentFTP.FtpListItem') | The item to dereference |
| recMax | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Maximum recursive calls |
| count | [System.Int32@](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32@ 'System.Int32@') | Counter |




<a name='M-FluentFTP-FtpClient-DereferenceLinkAsync-FluentFTP-FtpListItem,System-Int32,FluentFTP-IntRef,System-Threading-CancellationToken-'></a>
### DereferenceLinkAsync(item,recMax,count,token)

Dereference a FtpListItem object

##### Returns

FtpListItem, null if the link can't be dereferenced

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| item | [FluentFTP.FtpListItem](#T-FluentFTP-FtpListItem 'FluentFTP.FtpListItem') | The item to dereference |
| recMax | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Maximum recursive calls |
| count | [FluentFTP.IntRef](#T-FluentFTP-IntRef 'FluentFTP.IntRef') | Counter |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |




<a name='M-FluentFTP-FtpClient-DereferenceLinkAsync-FluentFTP-FtpListItem,System-Int32,System-Threading-CancellationToken-'></a>
### DereferenceLinkAsync(item,recMax,token)

Dereference a [FtpListItem](#T-FluentFTP-FtpListItem 'FluentFTP.FtpListItem') object asynchronously

##### Returns

FtpListItem, null if the link can't be dereferenced

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| item | [FluentFTP.FtpListItem](#T-FluentFTP-FtpListItem 'FluentFTP.FtpListItem') | The item to dereference |
| recMax | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Maximum recursive calls |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |




<a name='M-FluentFTP-FtpClient-DereferenceLinkAsync-FluentFTP-FtpListItem,System-Threading-CancellationToken-'></a>
### DereferenceLinkAsync(item,token)

Dereference a [FtpListItem](#T-FluentFTP-FtpListItem 'FluentFTP.FtpListItem') object asynchronously

##### Returns

FtpListItem, null if the link can't be dereferenced

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| item | [FluentFTP.FtpListItem](#T-FluentFTP-FtpListItem 'FluentFTP.FtpListItem') | The item to dereference |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |
