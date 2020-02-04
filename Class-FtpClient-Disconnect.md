## FtpClient.Disconnect()

<a name='M-FluentFTP-FtpClient-BeginDisconnect-System-AsyncCallback,System-Object-'></a>
### BeginDisconnect(callback,state)

Initiates a disconnection on the server

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | [AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') method |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State object |





<a name='M-FluentFTP-FtpClient-EndDisconnect-System-IAsyncResult-'></a>
### EndDisconnect(ar)

Ends a call to [BeginDisconnect](#M-FluentFTP-FtpClient-BeginDisconnect-System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginDisconnect(System.AsyncCallback,System.Object)')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ar | [System.IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') | [IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') returned from [BeginDisconnect](#M-FluentFTP-FtpClient-BeginDisconnect-System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginDisconnect(System.AsyncCallback,System.Object)') |




<a name='M-FluentFTP-FtpClient-Disconnect'></a>
### Disconnect()

Disconnects from the server




<a name='M-FluentFTP-FtpClient-DisconnectAsync-System-Threading-CancellationToken-'></a>
### DisconnectAsync()

Disconnects from the server asynchronously
