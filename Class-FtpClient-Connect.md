## FtpClient.Connect()

<a name='M-FluentFTP-FtpClient-BeginConnect-System-AsyncCallback,System-Object-'></a>
### BeginConnect(callback,state)

Initiates a connection to the server

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | AsyncCallback method |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State object |





<a name='M-FluentFTP-FtpClient-EndConnect-System-IAsyncResult-'></a>
### EndConnect(ar)

Ends an asynchronous connection attempt to the server from [BeginConnect](#M-FluentFTP-FtpClient-BeginConnect-System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginConnect(System.AsyncCallback,System.Object)')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ar | [System.IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') | [IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') returned from [BeginConnect](#M-FluentFTP-FtpClient-BeginConnect-System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginConnect(System.AsyncCallback,System.Object)') |






<a name='M-FluentFTP-FtpClient-Connect'></a>
### Connect()

Connect to the server

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | Thrown if this object has been disposed. |




<a name='M-FluentFTP-FtpClient-Connect-FluentFTP-FtpSocketStream-'></a>
### Connect(stream)

Connect to the FTP server. Overwritten in proxy classes.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| stream | [FluentFTP.FtpSocketStream](#T-FluentFTP-FtpSocketStream 'FluentFTP.FtpSocketStream') |  |




<a name='M-FluentFTP-FtpClient-Connect-FluentFTP-FtpSocketStream,System-String,System-Int32,FluentFTP-FtpIpVersion-'></a>
### Connect()

Connect to the FTP server. Overwritten in proxy classes.




<a name='M-FluentFTP-FtpClient-Connect-FluentFTP-FtpProfile-'></a>
### Connect()

Connect to the given server profile.




<a name='M-FluentFTP-FtpClient-Connect-System-Uri,System-Boolean-'></a>
### Connect(uri,checkcertificate)

Connects to the specified URI. If the path specified by the URI ends with a
/ then the working directory is changed to the path specified.

##### Returns

FtpClient object

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| uri | [System.Uri](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Uri 'System.Uri') | The URI to parse |
| checkcertificate | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Indicates if a ssl certificate should be validated when using FTPS schemes |




<a name='M-FluentFTP-FtpClient-Connect-System-Uri-'></a>
### Connect(uri)

Connects to the specified URI. If the path specified by the URI ends with a
/ then the working directory is changed to the path specified.

##### Returns

FtpClient object

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| uri | [System.Uri](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Uri 'System.Uri') | The URI to parse |



<a name='M-FluentFTP-FtpClient-ConnectAsync-System-Threading-CancellationToken-'></a>
### ConnectAsync()

Connect to the server

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | Thrown if this object has been disposed. |




<a name='M-FluentFTP-FtpClient-ConnectAsync-FluentFTP-FtpSocketStream,System-Threading-CancellationToken-'></a>
### ConnectAsync(stream,token)

Connect to the FTP server. Overwritten in proxy classes.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| stream | [FluentFTP.FtpSocketStream](#T-FluentFTP-FtpSocketStream 'FluentFTP.FtpSocketStream') |  |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') |  |




<a name='M-FluentFTP-FtpClient-ConnectAsync-FluentFTP-FtpSocketStream,System-String,System-Int32,FluentFTP-FtpIpVersion,System-Threading-CancellationToken-'></a>
### ConnectAsync()

Connect to the FTP server. Overwritten in proxy classes.




<a name='M-FluentFTP-FtpClient-ConnectAsync-FluentFTP-FtpProfile,System-Threading-CancellationToken-'></a>
### ConnectAsync()

Connect to the given server profile.