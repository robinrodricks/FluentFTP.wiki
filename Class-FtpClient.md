## FtpClient

A connection to a single FTP server. Interacts with any FTP/FTPS server and provides a high-level and low-level API to work with files and folders.

Debugging problems with FTP is much easier when you enable logging. See the FAQ on our Github project page for more info.

<a name='M-FluentFTP-FtpClient-#ctor'></a>
### #ctor()

Creates a new instance of an FTP Client.

<a name='M-FluentFTP-FtpClient-#ctor-System-String-'></a>
### #ctor()

Creates a new instance of an FTP Client, with the given host.

<a name='M-FluentFTP-FtpClient-#ctor-System-String,System-Net-NetworkCredential-'></a>
### #ctor()

Creates a new instance of an FTP Client, with the given host and credentials.

<a name='M-FluentFTP-FtpClient-#ctor-System-String,System-Int32,System-Net-NetworkCredential-'></a>
### #ctor()

Creates a new instance of an FTP Client, with the given host, port and credentials.

<a name='M-FluentFTP-FtpClient-#ctor-System-String,System-String,System-String-'></a>
### #ctor()

Creates a new instance of an FTP Client, with the given host, username and password.

<a name='M-FluentFTP-FtpClient-#ctor-System-String,System-Int32,System-String,System-String-'></a>
### #ctor()

Creates a new instance of an FTP Client, with the given host, port, username and password.

<a name='M-FluentFTP-FtpClient-#ctor-System-Uri-'></a>
### #ctor()

Creates a new instance of an FTP Client, with the given host.

<a name='M-FluentFTP-FtpClient-#ctor-System-Uri,System-Net-NetworkCredential-'></a>
### #ctor()

Creates a new instance of an FTP Client, with the given host and credentials.

<a name='M-FluentFTP-FtpClient-#ctor-System-Uri,System-String,System-String-'></a>
### #ctor()

Creates a new instance of an FTP Client, with the given host and credentials.

<a name='M-FluentFTP-FtpClient-#ctor-System-Uri,System-Int32,System-String,System-String-'></a>
### #ctor()

Creates a new instance of an FTP Client, with the given host, port and credentials.

<a name='F-FluentFTP-FtpClient-OnLogEvent'></a>
### OnLogEvent

Add a custom listener here to get events every time a message is logged.

<a name='F-FluentFTP-FtpClient-_EPSVNotSupported'></a>
### _EPSVNotSupported

Used to improve performance of OpenPassiveDataStream.
Enhanced-passive mode is tried once, and if not supported, is not tried again.

<a name='F-FluentFTP-FtpClient-_FileSizeASCIINotSupported'></a>
### _FileSizeASCIINotSupported

Used to improve performance of GetFileSize.
SIZE command is tried, and if the server cannot send it in ASCII mode, we switch to binary each time you call GetFileSize.
However most servers will support ASCII, so we can get the file size without switching to binary, improving performance.

<a name='F-FluentFTP-FtpClient-_RecursiveListSupported'></a>
### _RecursiveListSupported

Used to improve performance of GetListing.
You can set this to true by setting the RecursiveList property.

<a name='F-FluentFTP-FtpClient-m_asyncmethods'></a>
### m_asyncmethods

A list of asynchronous methods that are in progress

<a name='F-FluentFTP-FtpClient-m_lastCommandUtc'></a>
### m_lastCommandUtc

When last command was sent (NOOP or other), for having [Noop](#M-FluentFTP-FtpClient-Noop 'FluentFTP.FtpClient.Noop')
respect the [NoopInterval](#P-FluentFTP-FtpClient-NoopInterval 'FluentFTP.FtpClient.NoopInterval').

<a name='F-FluentFTP-FtpClient-m_lock'></a>
### m_lock

Used for internally synchronizing access to this
object from multiple threads

<a name='F-FluentFTP-FtpClient-m_stream'></a>
### m_stream

Control connection socket stream

<a name='P-FluentFTP-FtpClient-ActivePorts'></a>
### ActivePorts

Ports used for Active Data Connection

<a name='P-FluentFTP-FtpClient-AddressResolver'></a>
### AddressResolver

Delegate used for resolving local address, used for active data connections
This can be used in case you're behind a router, but port forwarding is configured to forward the
ports from your router to your internal IP. In that case, we need to send the router's IP instead of our internal IP.
See example: FtpClient.GetPublicIP -> This uses Ipify api to find external IP

<a name='P-FluentFTP-FtpClient-BaseStream'></a>
### BaseStream

Gets the base stream for talking to the server via
the control connection.

<a name='P-FluentFTP-FtpClient-BulkListing'></a>
### BulkListing

If true, increases performance of GetListing by reading multiple lines
of the file listing at once. If false then GetListing will read file
listings line-by-line. If GetListing is having issues with your server,
set it to false.

The number of bytes read is based upon [BulkListingLength](#P-FluentFTP-FtpClient-BulkListingLength 'FluentFTP.FtpClient.BulkListingLength').

<a name='P-FluentFTP-FtpClient-BulkListingLength'></a>
### BulkListingLength

Bytes to read during GetListing. Only honored if [BulkListing](#P-FluentFTP-FtpClient-BulkListing 'FluentFTP.FtpClient.BulkListing') is true.

<a name='P-FluentFTP-FtpClient-Capabilities'></a>
### Capabilities

Gets the server capabilities represented by an array of capability flags

<a name='P-FluentFTP-FtpClient-CheckCapabilities'></a>
### CheckCapabilities

When this value is set to true (default) the control connection
will set which features are available by executing the FEAT command
when the connect method is called.

<a name='P-FluentFTP-FtpClient-ClientCertificates'></a>
### ClientCertificates

Client certificates to be used in SSL authentication process

<a name='P-FluentFTP-FtpClient-ConnectTimeout'></a>
### ConnectTimeout

Gets or sets the length of time in milliseconds to wait for a connection 
attempt to succeed before giving up. Default is 15000 (15 seconds).

<a name='P-FluentFTP-FtpClient-ConnectionType'></a>
### ConnectionType

Gets the connection type

<a name='P-FluentFTP-FtpClient-Credentials'></a>
### Credentials

Credentials used for authentication

<a name='P-FluentFTP-FtpClient-DataConnectionConnectTimeout'></a>
### DataConnectionConnectTimeout

Gets or sets the length of time in milliseconds for a data connection
to be established before giving up. Default is 15000 (15 seconds).

<a name='P-FluentFTP-FtpClient-DataConnectionEncryption'></a>
### DataConnectionEncryption

Indicates if data channel transfers should be encrypted. Only valid if [EncryptionMode](#P-FluentFTP-FtpClient-EncryptionMode 'FluentFTP.FtpClient.EncryptionMode')
property is not equal to [None](#F-FluentFTP-FtpEncryptionMode-None 'FluentFTP.FtpEncryptionMode.None').

<a name='P-FluentFTP-FtpClient-DataConnectionReadTimeout'></a>
### DataConnectionReadTimeout

Gets or sets the length of time in milliseconds the data channel
should wait for the server to send data. Default value is 
15000 (15 seconds).

<a name='P-FluentFTP-FtpClient-DataConnectionType'></a>
### DataConnectionType

Data connection type, default is AutoPassive which tries
a connection with EPSV first and if it fails then tries
PASV before giving up. If you know exactly which kind of
connection you need you can slightly increase performance
by defining a specific type of passive or active data
connection here.

<a name='P-FluentFTP-FtpClient-DownloadDataType'></a>
### DownloadDataType

Controls if the high-level API downloads files in Binary or ASCII mode.

<a name='P-FluentFTP-FtpClient-DownloadRateLimit'></a>
### DownloadRateLimit

Rate limit for downloads in kbytes/s. Set this to 0 for unlimited speed.
Honored by high-level API such as Upload(), Download(), UploadFile(), DownloadFile()..

<a name='P-FluentFTP-FtpClient-EnableThreadSafeDataConnections'></a>
### EnableThreadSafeDataConnections

When this value is set to true (default) the control connection
is cloned and a new connection the server is established for the
data channel operation. This is a thread safe approach to make
asynchronous operations on a single control connection transparent
to the developer.

<a name='P-FluentFTP-FtpClient-Encoding'></a>
### Encoding

Gets or sets the text encoding being used when talking with the server. The default
value is [ASCII](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Text.Encoding.ASCII 'System.Text.Encoding.ASCII') however upon connection, the client checks
for UTF8 support and if it's there this property is switched over to
[UTF8](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Text.Encoding.UTF8 'System.Text.Encoding.UTF8'). Manually setting this value overrides automatic detection
based on the FEAT list; if you change this value it's always used
regardless of what the server advertises, if anything.

<a name='P-FluentFTP-FtpClient-EncryptionMode'></a>
### EncryptionMode

Type of SSL to use, or none. Default is none. Explicit is TLS, Implicit is SSL.

<a name='P-FluentFTP-FtpClient-HashAlgorithms'></a>
### HashAlgorithms

Get the hash types supported by the server, if any. This
is a recent extension to the protocol that is not fully
standardized and is not guaranteed to work. See here for
more details:
http://tools.ietf.org/html/draft-bryan-ftpext-hash-02

<a name='P-FluentFTP-FtpClient-Host'></a>
### Host

The server to connect to

<a name='P-FluentFTP-FtpClient-InternetProtocolVersions'></a>
### InternetProtocolVersions

Flags specifying which versions of the internet protocol to
support when making a connection. All addresses returned during
name resolution are tried until a successful connection is made.
You can fine tune which versions of the internet protocol to use
by adding or removing flags here. I.e., setting this property
to FtpIpVersion.IPv4 will cause the connection process to
ignore IPv6 addresses. The default value is ANY version.

<a name='P-FluentFTP-FtpClient-IsClone'></a>
### IsClone

Gets a value indicating if this control connection is a clone. This property
is used with data streams to determine if the connection should be closed
when the stream is closed. Servers typically only allow 1 data connection
per control connection. If you try to open multiple data connections this
object will be cloned for 2 or more resulting in N new connections to the
server.

<a name='P-FluentFTP-FtpClient-IsConnected'></a>
### IsConnected

Gets a value indicating if the connection is alive

<a name='P-FluentFTP-FtpClient-IsDisposed'></a>
### IsDisposed

Gets a value indicating if this object has already been disposed.

<a name='P-FluentFTP-FtpClient-LastReply'></a>
### LastReply

Gets the last reply received from the server

<a name='P-FluentFTP-FtpClient-ListingCulture'></a>
### ListingCulture

Culture used to parse file listings

<a name='P-FluentFTP-FtpClient-ListingParser'></a>
### ListingParser

File listing parser to be used. 
Automatically calculated based on the type of the server, unless changed.

<a name='P-FluentFTP-FtpClient-Lock'></a>
### Lock

For usage by FTP proxies only

<a name='P-FluentFTP-FtpClient-MaximumDereferenceCount'></a>
### MaximumDereferenceCount

Gets or sets a value that controls the maximum depth
of recursion that [](#o-DereferenceLink 'DereferenceLink') will follow symbolic
links before giving up. You can also specify the value
to be used as one of the overloaded parameters to the
[](#o-DereferenceLink 'DereferenceLink') method. The default value is 20. Specifying
-1 here means indefinitely try to resolve a link. This is
not recommended for obvious reasons (stack overflow).

<a name='P-FluentFTP-FtpClient-NoopInterval'></a>
### NoopInterval

Gets or sets the length of time in milliseconds after last command
(NOOP or other) that a NOOP command is sent by [Noop](#M-FluentFTP-FtpClient-Noop 'FluentFTP.FtpClient.Noop').
This is called during downloading/uploading if
[EnableThreadSafeDataConnections](#P-FluentFTP-FtpClient-EnableThreadSafeDataConnections 'FluentFTP.FtpClient.EnableThreadSafeDataConnections') is false. Setting this
interval to 0 disables [Noop](#M-FluentFTP-FtpClient-Noop 'FluentFTP.FtpClient.Noop') all together.
The default value is 0 (disabled).

<a name='P-FluentFTP-FtpClient-PlainTextEncryption'></a>
### PlainTextEncryption

Indicates if the encryption should be disabled immediately after connecting using a CCC command.
This is useful when you have a FTP firewall that requires plaintext FTP, but your server mandates FTPS connections.

<a name='P-FluentFTP-FtpClient-Port'></a>
### Port

The port to connect to. If this value is set to 0 (Default) the port used
will be determined by the type of SSL used or if no SSL is to be used it 
will automatically connect to port 21.

<a name='P-FluentFTP-FtpClient-ReadTimeout'></a>
### ReadTimeout

Gets or sets the length of time wait in milliseconds for data to be
read from the underlying stream. The default value is 15000 (15 seconds).

<a name='P-FluentFTP-FtpClient-RecursiveList'></a>
### RecursiveList

Detect if your FTP server supports the recursive LIST command (LIST -R).
If you know for sure that this is supported, return true here.

<a name='P-FluentFTP-FtpClient-RetryAttempts'></a>
### RetryAttempts

Gets or sets the retry attempts allowed when a verification failure occurs during download or upload.
This value must be set to 1 or more.

<a name='P-FluentFTP-FtpClient-SendHost'></a>
### SendHost

Controls if the HOST command is sent immediately after the handshake.
Useful when you are using shared hosting and you need to inform the
FTP server which domain you want to connect to.

<a name='P-FluentFTP-FtpClient-SendHostDomain'></a>
### SendHostDomain

Controls which domain is sent with the HOST command.
If this is null, then the Host parameter of the FTP client is sent.

<a name='P-FluentFTP-FtpClient-ServerOS'></a>
### ServerOS

Gets the operating system of the FTP server that we're connected to.

<a name='P-FluentFTP-FtpClient-ServerType'></a>
### ServerType

Gets the type of the FTP server software that we're connected to.

<a name='P-FluentFTP-FtpClient-SocketKeepAlive'></a>
### SocketKeepAlive

Gets or sets a value indicating if [KeepAlive](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Net.Sockets.SocketOptionName.KeepAlive 'System.Net.Sockets.SocketOptionName.KeepAlive') should be set on 
the underlying stream's socket. If the connection is alive, the option is
adjusted in real-time. The value is stored and the KeepAlive option is set
accordingly upon any new connections. The value set here is also applied to
all future data streams. It has no affect on cloned control connections or
data connections already in progress. The default value is false.

<a name='P-FluentFTP-FtpClient-SocketPollInterval'></a>
### SocketPollInterval

Gets or sets the length of time in milliseconds
that must pass since the last socket activity
before calling [Poll](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Net.Sockets.Socket.Poll 'System.Net.Sockets.Socket.Poll(System.Int32,System.Net.Sockets.SelectMode)') 
on the socket to test for connectivity. 
Setting this interval too low will
have a negative impact on performance. Setting this
interval to 0 disables Polling all together.
The default value is 15 seconds.

<a name='P-FluentFTP-FtpClient-SslBuffering'></a>
### SslBuffering

Whether to use SSL Buffering to speed up data transfer during FTP operations

<a name='P-FluentFTP-FtpClient-SslProtocols'></a>
### SslProtocols

Encryption protocols to use. Only valid if EncryptionMode property is not equal to [None](#F-FluentFTP-FtpEncryptionMode-None 'FluentFTP.FtpEncryptionMode.None').
Default value is .NET Framework defaults from the [SslStream](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Net.Security.SslStream 'System.Net.Security.SslStream') class.

<a name='P-FluentFTP-FtpClient-StaleDataCheck'></a>
### StaleDataCheck

Gets or sets a value indicating whether a test should be performed to
see if there is stale (unrequested data) sitting on the socket. In some
cases the control connection may time out but before the server closes
the connection it might send a 4xx response that was unexpected and
can cause synchronization errors with transactions. To avoid this
problem the [](#o-Execute 'Execute') method checks to see if there is any data
available on the socket before executing a command. On Azure hosting
platforms this check can cause an exception to be thrown. In order
to work around the exception you can set this property to false
which will skip the test entirely however doing so eliminates the
best effort attempt of detecting such scenarios. See this thread
for more details about the Azure problem:
https://netftp.codeplex.com/discussions/535879

<a name='P-FluentFTP-FtpClient-SystemType'></a>
### SystemType

Gets the type of system/server that we're connected to. Typically begins with "WINDOWS" or "UNIX".

<a name='P-FluentFTP-FtpClient-TimeConversion'></a>
### TimeConversion

Controls how timestamps returned by the server are converted.
The default setting assumes that all servers return UTC.

<a name='P-FluentFTP-FtpClient-TimeOffset'></a>
### TimeOffset

Time difference between server and client, in hours.
If the server is located in New York and you are in London then the time difference is -5 hours.

<a name='P-FluentFTP-FtpClient-TransferChunkSize'></a>
### TransferChunkSize

Gets or sets the number of bytes transferred in a single chunk (a single FTP command).
Used by [](#o-UploadFile 'UploadFile')/[](#o-UploadFileAsync 'UploadFileAsync') and [](#o-DownloadFile 'DownloadFile')/[](#o-DownloadFileAsync 'DownloadFileAsync')
to transfer large files in multiple chunks.

<a name='P-FluentFTP-FtpClient-UngracefullDisconnection'></a>
### UngracefullDisconnection

Disconnect from the server without sending QUIT. This helps
work around IOExceptions caused by buggy connection resets
when closing the control connection.

<a name='P-FluentFTP-FtpClient-UploadDataType'></a>
### UploadDataType

Controls if the high-level API uploads files in Binary or ASCII mode.

<a name='P-FluentFTP-FtpClient-UploadRateLimit'></a>
### UploadRateLimit

Rate limit for uploads in kbyte/s. Set this to 0 for unlimited speed.
Honored by high-level API such as Upload(), Download(), UploadFile(), DownloadFile()..

<a name='P-FluentFTP-FtpClient-ValidateAnyCertificate'></a>
### ValidateAnyCertificate

Accept any SSL certificate received from the server and skip performing
the validation using the ValidateCertificate callback.
Useful for Powershell users.

<a name='P-FluentFTP-FtpClient-ValidateCertificateRevocation'></a>
### ValidateCertificateRevocation

Indicates if the certificate revocation list is checked during authentication.
Useful when you need to maintain the certificate chain validation,
but skip the certificate revocation check.






<a name='M-FluentFTP-FtpClient-CloneConnection'></a>
### CloneConnection()

Clones the control connection for opening multiple data streams

##### Returns

A new control connection with the same property settings as this one

<a name='M-FluentFTP-FtpClient-CloseDataStream-FluentFTP-FtpDataStream-'></a>
### CloseDataStream(stream)

Disconnects a data stream

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| stream | [FluentFTP.FtpDataStream](#T-FluentFTP-FtpDataStream 'FluentFTP.FtpDataStream') | The data stream to close |




<a name='M-FluentFTP-FtpClient-CopyStateFlags-FluentFTP-FtpClient-'></a>
### CopyStateFlags()

These flags must be copied when we quickly clone the connection.

<a name='M-FluentFTP-FtpClient-Create'></a>
### Create()

Creates a new instance of this class. Useful in FTP proxy classes.

##### Returns



<a name='M-FluentFTP-FtpClient-DisableUTF8'></a>
### DisableUTF8()

Disables UTF8 support and changes the Encoding property
back to ASCII. If the server returns an error when trying
to turn UTF8 off a FtpCommandException will be thrown.



<a name='M-FluentFTP-FtpClient-Dispose'></a>
### Dispose()

Disconnects from the server, releases resources held by this
object.


<a name='M-FluentFTP-FtpClient-Finalize'></a>
### Finalize()

Finalizer


<a name='M-FluentFTP-FtpClient-FireValidateCertficate-FluentFTP-FtpSocketStream,FluentFTP-FtpSslValidationEventArgs-'></a>
### FireValidateCertficate(stream,e)

Catches the socket stream ssl validation event and fires the event handlers
attached to this object for validating SSL certificates

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| stream | [FluentFTP.FtpSocketStream](#T-FluentFTP-FtpSocketStream 'FluentFTP.FtpSocketStream') | The stream that fired the event |
| e | [FluentFTP.FtpSslValidationEventArgs](#T-FluentFTP-FtpSslValidationEventArgs 'FluentFTP.FtpSslValidationEventArgs') | The event args used to validate the certificate |


<a name='M-FluentFTP-FtpClient-GetAbsolutePath-System-String-'></a>
### GetAbsolutePath()

Ensure a relative path is absolute by appending the working dir

<a name='M-FluentFTP-FtpClient-GetAbsolutePathAsync-System-String,System-Threading-CancellationToken-'></a>
### GetAbsolutePathAsync()

Ensure a relative path is absolute by appending the working dir


<a name='M-FluentFTP-FtpClient-GetAsyncDelegate``1-System-IAsyncResult-'></a>
### GetAsyncDelegate\`\`1(ar)

Retrieves the delegate for the specified IAsyncResult and removes
it from the m_asyncmethods collection if the operation is successful

##### Returns

The delegate that generated the specified IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ar | [System.IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') | The IAsyncResult to retrieve the delegate for |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | Type of delegate to retrieve |




<a name='M-FluentFTP-FtpClient-GetFeatures-FluentFTP-FtpReply-'></a>
### GetFeatures(reply)

Populates the capabilities flags based on capabilities
supported by this server. This method is overridable
so that new features can be supported

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| reply | [FluentFTP.FtpReply](#T-FluentFTP-FtpReply 'FluentFTP.FtpReply') | The reply object from the FEAT command. The InfoMessages property will
contain a list of the features the server supported delimited by a new line '\n' character. |



<a name='M-FluentFTP-FtpClient-GetLocalAddress-System-Net-IPAddress-'></a>
### GetLocalAddress(ip)

Returns the ip address to be sent to the server for the active connection

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ip | [System.Net.IPAddress](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Net.IPAddress 'System.Net.IPAddress') |  |



<a name='M-FluentFTP-FtpClient-GetPublicIP'></a>
### GetPublicIP()

Calculate you public internet IP using the ipify service. Returns null if cannot be calculated.

##### Returns

Public IP Address



<a name='M-FluentFTP-FtpClient-Handshake'></a>
### Handshake()

Called during Connect(). Typically extended by FTP proxies.



<a name='M-FluentFTP-FtpClient-HandshakeAsync-System-Threading-CancellationToken-'></a>
### HandshakeAsync()

Called during [](#!-ConnectAsync-- 'ConnectAsync()'). Typically extended by FTP proxies.



<a name='M-FluentFTP-FtpClient-HasFeature-FluentFTP-FtpCapability-'></a>
### HasFeature(cap)

Performs a bitwise and to check if the specified
flag is set on the [Capabilities](#P-FluentFTP-FtpClient-Capabilities 'FluentFTP.FtpClient.Capabilities') property.

##### Returns

True if the feature was found, false otherwise

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| cap | [FluentFTP.FtpCapability](#T-FluentFTP-FtpCapability 'FluentFTP.FtpCapability') | The [FtpCapability](#T-FluentFTP-FtpCapability 'FluentFTP.FtpCapability') to check for |



<a name='M-FluentFTP-FtpClient-IsProxy'></a>
### IsProxy()

Checks if this FTP/FTPS connection is made through a proxy.




<a name='M-FluentFTP-FtpClient-OnValidateCertficate-FluentFTP-FtpSslValidationEventArgs-'></a>
### OnValidateCertficate(e)

Fires the SSL validation event

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| e | [FluentFTP.FtpSslValidationEventArgs](#T-FluentFTP-FtpSslValidationEventArgs 'FluentFTP.FtpSslValidationEventArgs') | Event Args |





<a name='M-FluentFTP-FtpClient-ReadStaleData-System-Boolean,System-Boolean,System-Boolean-'></a>
### ReadStaleData(closeStream,evenEncrypted,traceData)

Data shouldn't be on the socket, if it is it probably
means we've been disconnected. Read and discard
whatever is there and close the connection (optional).

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| closeStream | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | close the connection? |
| evenEncrypted | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | even read encrypted data? |
| traceData | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | trace data to logs? |




<a name='M-FluentFTP-FtpClient-ReadStaleDataAsync-System-Boolean,System-Boolean,System-Boolean,System-Threading-CancellationToken-'></a>
### ReadStaleDataAsync(closeStream,evenEncrypted,traceData,token)

Data shouldn't be on the socket, if it is it probably
means we've been disconnected. Read and discard
whatever is there and close the connection (optional).

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| closeStream | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | close the connection? |
| evenEncrypted | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | even read encrypted data? |
| traceData | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | trace data to logs? |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |





<a name='M-FluentFTP-FtpClient-StartListeningOnPort-FluentFTP-FtpDataStream-'></a>
### StartListeningOnPort(stream)

Open a local port on the given ActivePort or a random port.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| stream | [FluentFTP.FtpDataStream](#T-FluentFTP-FtpDataStream 'FluentFTP.FtpDataStream') |  |




<a name='M-FluentFTP-FtpClient-ValidateHost-System-Uri-'></a>
### ValidateHost(host)

Check if the host parameter is valid

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| host | [System.Uri](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Uri 'System.Uri') |  |


