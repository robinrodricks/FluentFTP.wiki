## FtpDataStream

Base class for data stream connections

<a name='M-FluentFTP-FtpDataStream-#ctor-FluentFTP-FtpClient-'></a>
### #ctor(conn)

Creates a new data stream object

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| conn | [FluentFTP.FtpClient](#T-FluentFTP-FtpClient 'FluentFTP.FtpClient') | The control connection to be used for carrying out this operation |

<a name='P-FluentFTP-FtpDataStream-CommandStatus'></a>
### CommandStatus

Gets the status of the command that was used to open
this data channel

<a name='P-FluentFTP-FtpDataStream-ControlConnection'></a>
### ControlConnection

Gets or sets the control connection for this data stream. Setting
the control connection causes the object to be cloned and a new
connection is made to the server to carry out the task. This ensures
that multiple streams can be opened simultaneously.

<a name='P-FluentFTP-FtpDataStream-Length'></a>
### Length

Gets or sets the length of the stream. Only valid for file transfers
and only valid on servers that support the Size command.

<a name='P-FluentFTP-FtpDataStream-Position'></a>
### Position

Gets or sets the position of the stream

<a name='M-FluentFTP-FtpDataStream-Close'></a>
### Close()

Closes the connection and reads the server's reply

<a name='M-FluentFTP-FtpDataStream-Finalize'></a>
### Finalize()

Finalizer

<a name='M-FluentFTP-FtpDataStream-Read-System-Byte[],System-Int32,System-Int32-'></a>
### Read(buffer,offset,count)

Reads data off the stream

##### Returns

The number of bytes read

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| buffer | [System.Byte[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte[] 'System.Byte[]') | The buffer to read into |
| offset | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Where to start in the buffer |
| count | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Number of bytes to read |

<a name='M-FluentFTP-FtpDataStream-ReadAsync-System-Byte[],System-Int32,System-Int32,System-Threading-CancellationToken-'></a>
### ReadAsync(buffer,offset,count,token)

Reads data off the stream asynchronously

##### Returns

The number of bytes read

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| buffer | [System.Byte[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte[] 'System.Byte[]') | The buffer to read into |
| offset | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Where to start in the buffer |
| count | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Number of bytes to read |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | The cancellation token for this task |

<a name='M-FluentFTP-FtpDataStream-SetLength-System-Int64-'></a>
### SetLength(value)

Sets the length of this stream

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [System.Int64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int64 'System.Int64') | Value to apply to the Length property |

<a name='M-FluentFTP-FtpDataStream-SetPosition-System-Int64-'></a>
### SetPosition(pos)

Sets the position of the stream. Intended to be used
internally by FtpControlConnection.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| pos | [System.Int64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int64 'System.Int64') | The position |

<a name='M-FluentFTP-FtpDataStream-Write-System-Byte[],System-Int32,System-Int32-'></a>
### Write(buffer,offset,count)

Writes data to the stream

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| buffer | [System.Byte[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte[] 'System.Byte[]') | The buffer to write to the stream |
| offset | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Where to start in the buffer |
| count | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The number of bytes to write to the buffer |

<a name='M-FluentFTP-FtpDataStream-WriteAsync-System-Byte[],System-Int32,System-Int32,System-Threading-CancellationToken-'></a>
### WriteAsync(buffer,offset,count,token)

Writes data to the stream asynchronously

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| buffer | [System.Byte[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte[] 'System.Byte[]') | The buffer to write to the stream |
| offset | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Where to start in the buffer |
| count | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The number of bytes to write to the buffer |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | The [CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') for this task |
