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

<a name='M-FluentFTP-FtpClient-Authenticate'></a>
### Authenticate()

Performs a login on the server. This method is overridable so
that the login procedure can be changed to support, for example,
a FTP proxy.

<a name='M-FluentFTP-FtpClient-Authenticate-System-String,System-String-'></a>
### Authenticate()

Performs a login on the server. This method is overridable so
that the login procedure can be changed to support, for example,
a FTP proxy.

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [FluentFTP.FtpAuthenticationException](#T-FluentFTP-FtpAuthenticationException 'FluentFTP.FtpAuthenticationException') | On authentication failures |

##### Remarks

To handle authentication failures without retries, catch FtpAuthenticationException.

<a name='M-FluentFTP-FtpClient-AuthenticateAsync-System-Threading-CancellationToken-'></a>
### AuthenticateAsync()

Performs a login on the server. This method is overridable so
that the login procedure can be changed to support, for example,
a FTP proxy.

<a name='M-FluentFTP-FtpClient-AuthenticateAsync-System-String,System-String,System-Threading-CancellationToken-'></a>
### AuthenticateAsync()

Performs a login on the server. This method is overridable so
that the login procedure can be changed to support, for example,
a FTP proxy.

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [FluentFTP.FtpAuthenticationException](#T-FluentFTP-FtpAuthenticationException 'FluentFTP.FtpAuthenticationException') | On authentication failures |

##### Remarks

To handle authentication failures without retries, catch FtpAuthenticationException.

<a name='M-FluentFTP-FtpClient-AutoConnect'></a>
### AutoConnect()

Automatic FTP and FTPS connection negotiation.
This method tries every possible combination of the FTP connection properties, and connects to the first successful profile.
Returns the FtpProfile if the connection succeeded, or null if it failed.

<a name='M-FluentFTP-FtpClient-AutoConnectAsync-System-Threading-CancellationToken-'></a>
### AutoConnectAsync()

Automatic FTP and FTPS connection negotiation.
This method tries every possible combination of the FTP connection properties, and connects to the first successful profile.
Returns the FtpProfile if the connection succeeded, or null if it failed.

<a name='M-FluentFTP-FtpClient-AutoDetect-System-Boolean-'></a>
### AutoDetect(firstOnly)

Automatic FTP and FTPS connection negotiation.
This method tries every possible combination of the FTP connection properties, and returns the list of successful connection profiles.
You can configure it to stop after finding the first successful profile, or to collect all successful profiles.
You can then generate code for the profile using the FtpProfile.ToCode method.
If no successful profiles are found, a blank list is returned.

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| firstOnly | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Find all successful profiles (false) or stop after finding the first successful profile (true)? |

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

<a name='M-FluentFTP-FtpClient-BeginCreateDirectory-System-String,System-AsyncCallback,System-Object-'></a>
### BeginCreateDirectory(path,callback,state)

Begins an asynchronous operation to create a remote directory. If the preceding
directories do not exist, then they are created.

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the new remote directory |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | Async callback |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State object |

<a name='M-FluentFTP-FtpClient-BeginCreateDirectory-System-String,System-Boolean,System-AsyncCallback,System-Object-'></a>
### BeginCreateDirectory(path,force,callback,state)

Begins an asynchronous operation to create a remote directory

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the new remote directory |
| force | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Try to create the whole path if the preceding directories do not exist |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | Async callback |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State object |

<a name='M-FluentFTP-FtpClient-BeginDeleteDirectory-System-String,System-AsyncCallback,System-Object-'></a>
### BeginDeleteDirectory(path,callback,state)

Begins an asynchronous operation to delete the specified directory and all its contents.

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path of the directory to delete |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | Async callback |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State object |

<a name='M-FluentFTP-FtpClient-BeginDeleteDirectory-System-String,FluentFTP-FtpListOption,System-AsyncCallback,System-Object-'></a>
### BeginDeleteDirectory(path,options,callback,state)

Begins an asynchronous operation to delete the specified directory and all its contents.

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path of the directory to delete |
| options | [FluentFTP.FtpListOption](#T-FluentFTP-FtpListOption 'FluentFTP.FtpListOption') | Useful to delete hidden files or dot-files. |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | Async callback |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State object |

<a name='M-FluentFTP-FtpClient-BeginDeleteFile-System-String,System-AsyncCallback,System-Object-'></a>
### BeginDeleteFile(path,callback,state)

Begins an asynchronous operation to delete the specified file on the server

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the file |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | Async callback |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State object |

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

<a name='M-FluentFTP-FtpClient-BeginExecute-System-String,System-AsyncCallback,System-Object-'></a>
### BeginExecute(command,callback,state)

Performs execution of the specified command asynchronously

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| command | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The command to execute |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | The [AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') method |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State object |

<a name='M-FluentFTP-FtpClient-BeginFileExists-System-String,System-AsyncCallback,System-Object-'></a>
### BeginFileExists(path,callback,state)

Begins an asynchronous operation to check if a file exists on the 
server by taking a  file listing of the parent directory in the path
and comparing the results the path supplied.

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the file |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | Async callback |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State object |

<a name='M-FluentFTP-FtpClient-BeginGetChecksum-System-String,System-AsyncCallback,System-Object-'></a>
### BeginGetChecksum(path,callback,state)

Begins an asynchronous operation to retrieve a checksum of the given file using a checksum method that the server supports, if any.

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Full or relative path to remote file |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | AsyncCallback |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State Object |

##### Remarks

The algorithm used goes in this order:
1. HASH command; server preferred algorithm. See [SetHashAlgorithm](#M-FluentFTP-FtpClient-SetHashAlgorithm-FluentFTP-FtpHashAlgorithm- 'FluentFTP.FtpClient.SetHashAlgorithm(FluentFTP.FtpHashAlgorithm)')
2. MD5 / XMD5 commands
3. XSHA1 command
4. XSHA256 command
5. XSHA512 command
6. XCRC command

<a name='M-FluentFTP-FtpClient-BeginGetFileSize-System-String,System-AsyncCallback,System-Object-'></a>
### BeginGetFileSize(path,callback,state)

Begins an asynchronous operation to retrieve the size of a remote file

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path of the file |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | Async callback |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State object |

<a name='M-FluentFTP-FtpClient-BeginGetHash-System-String,System-AsyncCallback,System-Object-'></a>
### BeginGetHash(path,callback,state)

Begins an asynchronous operation to get the hash of an object on the server using the currently selected hash algorithm.

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The file you want the server to compute the hash for |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | AsyncCallback |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State object |

##### Remarks

Supported algorithms, if any, are available in the [HashAlgorithms](#P-FluentFTP-FtpClient-HashAlgorithms 'FluentFTP.FtpClient.HashAlgorithms')
property. You should confirm that it's not equal
to [NONE](#F-FluentFTP-FtpHashAlgorithm-NONE 'FluentFTP.FtpHashAlgorithm.NONE') before calling this method
otherwise the server trigger a [FtpCommandException](#T-FluentFTP-FtpCommandException 'FluentFTP.FtpCommandException')
due to a lack of support for the HASH command. You can
set the algorithm using the [SetHashAlgorithm](#M-FluentFTP-FtpClient-SetHashAlgorithm-FluentFTP-FtpHashAlgorithm- 'FluentFTP.FtpClient.SetHashAlgorithm(FluentFTP.FtpHashAlgorithm)') method and
you can query the server for the current hash algorithm
using the [GetHashAlgorithm](#M-FluentFTP-FtpClient-GetHashAlgorithm 'FluentFTP.FtpClient.GetHashAlgorithm') method.

This feature is experimental and based on the following draft:
http://tools.ietf.org/html/draft-bryan-ftpext-hash-02

<a name='M-FluentFTP-FtpClient-BeginGetHashAlgorithm-System-AsyncCallback,System-Object-'></a>
### BeginGetHashAlgorithm(callback,state)

Begins an asynchronous operation to get the currently selected hash algorithm for the HASH command.

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | Async callback |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State object |

##### Remarks

This feature is experimental. See this link for details:
http://tools.ietf.org/html/draft-bryan-ftpext-hash-02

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
| options | [FluentFTP.FtpListOption](#T-FluentFTP-FtpListOption 'FluentFTP.FtpListOption') | Options that dictate how the list operation is performed |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | AsyncCallback method |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State object |

<a name='M-FluentFTP-FtpClient-BeginGetMD5-System-String,System-AsyncCallback,System-Object-'></a>
### BeginGetMD5(path,callback,state)

Begins an asynchronous operation to retrieve a MD5 hash. The MD5 command is non-standard
and not guaranteed to work.

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Full or relative path to remote file |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | AsyncCallback |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State Object |

<a name='M-FluentFTP-FtpClient-BeginGetModifiedTime-System-String,FluentFTP-FtpDate,System-AsyncCallback,System-Object-'></a>
### BeginGetModifiedTime(path,type,callback,state)

Begins an asynchronous operation to get the modified time of a remote file

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full path to the file |
| type | [FluentFTP.FtpDate](#T-FluentFTP-FtpDate 'FluentFTP.FtpDate') | Return the date in local timezone or UTC?  Use FtpDate.Original to disable timezone conversion. |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | Async callback |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State object |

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

<a name='M-FluentFTP-FtpClient-BeginGetObjectInfo-System-String,System-Boolean,System-AsyncCallback,System-Object-'></a>
### BeginGetObjectInfo(path,dateModified,callback,state)

Begins an asynchronous operation to return information about a remote file system object.

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Path of the file or folder |
| dateModified | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Get the accurate modified date using another MDTM command |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | Async Callback |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State object |

##### Remarks

You should check the [Capabilities](#P-FluentFTP-FtpClient-Capabilities 'FluentFTP.FtpClient.Capabilities') property for the [MLSD](#F-FluentFTP-FtpCapability-MLSD 'FluentFTP.FtpCapability.MLSD') 
flag before calling this method. Failing to do so will result in an InvalidOperationException
 being thrown when the server does not support machine listings. Returns null if the server response can't
be parsed or the server returns a failure completion code. The error for a failure
is logged with FtpTrace. No exception is thrown on error because that would negate
the usefulness of this method for checking for the existence of an object.

<a name='M-FluentFTP-FtpClient-BeginGetWorkingDirectory-System-AsyncCallback,System-Object-'></a>
### BeginGetWorkingDirectory(callback,state)

Begins an asynchronous operation to get the working directory

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | Async callback |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State object |

<a name='M-FluentFTP-FtpClient-BeginGetXCRC-System-String,System-AsyncCallback,System-Object-'></a>
### BeginGetXCRC(path,callback,state)

Begins an asynchronous operation to retrieve a CRC hash. The XCRC command is non-standard
and not guaranteed to work.

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Full or relative path to remote file |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | AsyncCallback |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State Object |

<a name='M-FluentFTP-FtpClient-BeginGetXMD5-System-String,System-AsyncCallback,System-Object-'></a>
### BeginGetXMD5(path,callback,state)

Begins an asynchronous operation to retrieve a XMD5 hash. The XMD5 command is non-standard
and not guaranteed to work.

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Full or relative path to remote file |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | AsyncCallback |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State Object |

<a name='M-FluentFTP-FtpClient-BeginGetXSHA1-System-String,System-AsyncCallback,System-Object-'></a>
### BeginGetXSHA1(path,callback,state)

Begins an asynchronous operation to retrieve a SHA1 hash. The XSHA1 command is non-standard
and not guaranteed to work.

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Full or relative path to remote file |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | AsyncCallback |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State Object |

<a name='M-FluentFTP-FtpClient-BeginGetXSHA256-System-String,System-AsyncCallback,System-Object-'></a>
### BeginGetXSHA256(path,callback,state)

Begins an asynchronous operation to retrieve a SHA256 hash. The XSHA256 command is non-standard
and not guaranteed to work.

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Full or relative path to remote file |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | AsyncCallback |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State Object |

<a name='M-FluentFTP-FtpClient-BeginGetXSHA512-System-String,System-AsyncCallback,System-Object-'></a>
### BeginGetXSHA512(path,callback,state)

Begins an asynchronous operation to retrieve a SHA512 hash. The XSHA512 command is non-standard
and not guaranteed to work.

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Full or relative path to remote file |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | AsyncCallback |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State Object |

<a name='M-FluentFTP-FtpClient-BeginMoveDirectory-System-String,System-String,FluentFTP-FtpRemoteExists,System-AsyncCallback,System-Object-'></a>
### BeginMoveDirectory(path,dest,existsMode,callback,state)

Begins an asynchronous operation to move a directory on the remote file system, from one directory to another.
Always checks if the source directory exists. Checks if the dest directory exists based on the \`existsMode\` parameter.
Only throws exceptions for critical errors.

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the object |
| dest | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The new full or relative path including the new name of the object |
| existsMode | [FluentFTP.FtpRemoteExists](#T-FluentFTP-FtpRemoteExists 'FluentFTP.FtpRemoteExists') | Should we check if the dest directory exists? And if it does should we overwrite/skip the operation? |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | Async callback |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State object |

<a name='M-FluentFTP-FtpClient-BeginMoveFile-System-String,System-String,FluentFTP-FtpRemoteExists,System-AsyncCallback,System-Object-'></a>
### BeginMoveFile(path,dest,existsMode,callback,state)

Begins an asynchronous operation to move a file on the remote file system, from one directory to another.
Always checks if the source file exists. Checks if the dest file exists based on the \`existsMode\` parameter.
Only throws exceptions for critical errors.

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the object |
| dest | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The new full or relative path including the new name of the object |
| existsMode | [FluentFTP.FtpRemoteExists](#T-FluentFTP-FtpRemoteExists 'FluentFTP.FtpRemoteExists') | Should we check if the dest file exists? And if it does should we overwrite/skip the operation? |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | Async callback |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State object |

<a name='M-FluentFTP-FtpClient-BeginOpenAppend-System-String,System-AsyncCallback,System-Object-'></a>
### BeginOpenAppend(path,callback,state)

Begins an asynchronous operation to open the specified file for appending

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Full or relative path of the file |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | Async callback |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State object |

<a name='M-FluentFTP-FtpClient-BeginOpenAppend-System-String,FluentFTP-FtpDataType,System-AsyncCallback,System-Object-'></a>
### BeginOpenAppend(path,type,callback,state)

Begins an asynchronous operation to open the specified file for appending

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Full or relative path of the file |
| type | [FluentFTP.FtpDataType](#T-FluentFTP-FtpDataType 'FluentFTP.FtpDataType') | ASCII/Binary |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | Async callback |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State object |

<a name='M-FluentFTP-FtpClient-BeginOpenRead-System-String,System-AsyncCallback,System-Object-'></a>
### BeginOpenRead(path,callback,state)

Begins an asynchronous operation to open the specified file for reading

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path of the file |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | Async Callback |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State object |

<a name='M-FluentFTP-FtpClient-BeginOpenRead-System-String,FluentFTP-FtpDataType,System-AsyncCallback,System-Object-'></a>
### BeginOpenRead(path,type,callback,state)

Opens the specified file for reading

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path of the file |
| type | [FluentFTP.FtpDataType](#T-FluentFTP-FtpDataType 'FluentFTP.FtpDataType') | ASCII/Binary |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | Async Callback |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State object |

<a name='M-FluentFTP-FtpClient-BeginOpenRead-System-String,System-Int64,System-AsyncCallback,System-Object-'></a>
### BeginOpenRead(path,restart,callback,state)

Begins an asynchronous operation to open the specified file for reading

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path of the file |
| restart | [System.Int64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int64 'System.Int64') | Resume location |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | Async Callback |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State object |

<a name='M-FluentFTP-FtpClient-BeginOpenRead-System-String,FluentFTP-FtpDataType,System-Int64,System-AsyncCallback,System-Object-'></a>
### BeginOpenRead(path,type,restart,callback,state)

Begins an asynchronous operation to open the specified file for reading

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path of the file |
| type | [FluentFTP.FtpDataType](#T-FluentFTP-FtpDataType 'FluentFTP.FtpDataType') | ASCII/Binary |
| restart | [System.Int64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int64 'System.Int64') | Resume location |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | Async Callback |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State object |

<a name='M-FluentFTP-FtpClient-BeginOpenWrite-System-String,System-AsyncCallback,System-Object-'></a>
### BeginOpenWrite(path,callback,state)

Begins an asynchronous operation to open the specified file for writing

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Full or relative path of the file |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | Async callback |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State object |

<a name='M-FluentFTP-FtpClient-BeginOpenWrite-System-String,FluentFTP-FtpDataType,System-AsyncCallback,System-Object-'></a>
### BeginOpenWrite(path,type,callback,state)

Begins an asynchronous operation to open the specified file for writing

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Full or relative path of the file |
| type | [FluentFTP.FtpDataType](#T-FluentFTP-FtpDataType 'FluentFTP.FtpDataType') | ASCII/Binary |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | Async callback |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State object |

<a name='M-FluentFTP-FtpClient-BeginRename-System-String,System-String,System-AsyncCallback,System-Object-'></a>
### BeginRename(path,dest,callback,state)

Begins an asynchronous operation to rename an object on the remote file system.
Low level method that should NOT be used in most cases. Prefer MoveFile() and MoveDirectory().
Throws exceptions if the file does not exist, or if the destination file already exists.

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the object |
| dest | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The new full or relative path including the new name of the object |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | Async callback |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State object |

<a name='M-FluentFTP-FtpClient-BeginSetDataType-FluentFTP-FtpDataType,System-AsyncCallback,System-Object-'></a>
### BeginSetDataType(type,callback,state)

Begins an asynchronous operation to set the data type of information sent over the data stream

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| type | [FluentFTP.FtpDataType](#T-FluentFTP-FtpDataType 'FluentFTP.FtpDataType') | ASCII/Binary |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | Async callback |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State object |

<a name='M-FluentFTP-FtpClient-BeginSetHashAlgorithm-FluentFTP-FtpHashAlgorithm,System-AsyncCallback,System-Object-'></a>
### BeginSetHashAlgorithm(type,callback,state)

Begins an asynchronous operation to set the hash algorithm on the server to use for the HASH command.

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| type | [FluentFTP.FtpHashAlgorithm](#T-FluentFTP-FtpHashAlgorithm 'FluentFTP.FtpHashAlgorithm') | Hash algorithm to use |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | Async Callback |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State object |

##### Remarks

If you specify an algorithm not listed in [HashAlgorithms](#P-FluentFTP-FtpClient-HashAlgorithms 'FluentFTP.FtpClient.HashAlgorithms')
a [NotImplementedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.NotImplementedException 'System.NotImplementedException') will be thrown
so be sure to query that list of Flags before
selecting a hash algorithm. Support for the
HASH command is experimental. Please see
the following link for more details:
http://tools.ietf.org/html/draft-bryan-ftpext-hash-02

<a name='M-FluentFTP-FtpClient-BeginSetModifiedTime-System-String,System-DateTime,FluentFTP-FtpDate,System-AsyncCallback,System-Object-'></a>
### BeginSetModifiedTime(path,date,type,callback,state)

Begins an asynchronous operation to get the modified time of a remote file

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full path to the file |
| date | [System.DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') | The new modified date/time value |
| type | [FluentFTP.FtpDate](#T-FluentFTP-FtpDate 'FluentFTP.FtpDate') | Is the date provided in local timezone or UTC? Use FtpDate.Original to disable timezone conversion. |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | Async callback |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State object |

<a name='M-FluentFTP-FtpClient-BeginSetWorkingDirectory-System-String,System-AsyncCallback,System-Object-'></a>
### BeginSetWorkingDirectory(path,callback,state)

Begins an asynchronous operation to set the working directory on the server

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The directory to change to |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | Async Callback |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State object |

<a name='M-FluentFTP-FtpClient-Chmod-System-String,System-Int32-'></a>
### Chmod(path,permissions)

Modify the permissions of the given file/folder.
Only works on *NIX systems, and not on Windows/IIS servers.
Only works if the FTP server supports the SITE CHMOD command
(requires the CHMOD extension to be installed and enabled).
Throws FtpCommandException if there is an issue.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the item |
| permissions | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The permissions in CHMOD format |

<a name='M-FluentFTP-FtpClient-Chmod-System-String,FluentFTP-FtpPermission,FluentFTP-FtpPermission,FluentFTP-FtpPermission-'></a>
### Chmod(path,owner,group,other)

Modify the permissions of the given file/folder.
Only works on *NIX systems, and not on Windows/IIS servers.
Only works if the FTP server supports the SITE CHMOD command
(requires the CHMOD extension to be installed and enabled).
Throws FtpCommandException if there is an issue.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the item |
| owner | [FluentFTP.FtpPermission](#T-FluentFTP-FtpPermission 'FluentFTP.FtpPermission') | The owner permissions |
| group | [FluentFTP.FtpPermission](#T-FluentFTP-FtpPermission 'FluentFTP.FtpPermission') | The group permissions |
| other | [FluentFTP.FtpPermission](#T-FluentFTP-FtpPermission 'FluentFTP.FtpPermission') | The other permissions |

<a name='M-FluentFTP-FtpClient-ChmodAsync-System-String,System-Int32,System-Threading-CancellationToken-'></a>
### ChmodAsync(path,permissions,token)

Modify the permissions of the given file/folder.
Only works on *NIX systems, and not on Windows/IIS servers.
Only works if the FTP server supports the SITE CHMOD command
(requires the CHMOD extension to be installed and enabled).
Throws FtpCommandException if there is an issue.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the item |
| permissions | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The permissions in CHMOD format |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

<a name='M-FluentFTP-FtpClient-ChmodAsync-System-String,FluentFTP-FtpPermission,FluentFTP-FtpPermission,FluentFTP-FtpPermission,System-Threading-CancellationToken-'></a>
### ChmodAsync(path,owner,group,other,token)

Modify the permissions of the given file/folder.
Only works on *NIX systems, and not on Windows/IIS servers.
Only works if the FTP server supports the SITE CHMOD command
(requires the CHMOD extension to be installed and enabled).
Throws FtpCommandException if there is an issue.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the item |
| owner | [FluentFTP.FtpPermission](#T-FluentFTP-FtpPermission 'FluentFTP.FtpPermission') | The owner permissions |
| group | [FluentFTP.FtpPermission](#T-FluentFTP-FtpPermission 'FluentFTP.FtpPermission') | The group permissions |
| other | [FluentFTP.FtpPermission](#T-FluentFTP-FtpPermission 'FluentFTP.FtpPermission') | The other permissions |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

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

<a name='M-FluentFTP-FtpClient-CopyStateFlags-FluentFTP-FtpClient-'></a>
### CopyStateFlags()

These flags must be copied when we quickly clone the connection.

<a name='M-FluentFTP-FtpClient-Create'></a>
### Create()

Creates a new instance of this class. Useful in FTP proxy classes.

##### Returns



<a name='M-FluentFTP-FtpClient-CreateDirectory-System-String-'></a>
### CreateDirectory(path)

Creates a directory on the server. If the preceding
directories do not exist, then they are created.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the new remote directory |

<a name='M-FluentFTP-FtpClient-CreateDirectory-System-String,System-Boolean-'></a>
### CreateDirectory(path,force)

Creates a directory on the server

##### Returns

True if directory was created, false if it was skipped

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the new remote directory |
| force | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Try to force all non-existent pieces of the path to be created |

<a name='M-FluentFTP-FtpClient-CreateDirectoryAsync-System-String,System-Boolean,System-Threading-CancellationToken-'></a>
### CreateDirectoryAsync(path,force,token)

Creates a remote directory asynchronously

##### Returns

True if directory was created, false if it was skipped

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the new remote directory |
| force | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Try to create the whole path if the preceding directories do not exist |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

<a name='M-FluentFTP-FtpClient-CreateDirectoryAsync-System-String,System-Threading-CancellationToken-'></a>
### CreateDirectoryAsync(path,token)

Creates a remote directory asynchronously. If the preceding
directories do not exist, then they are created.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the new remote directory |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

<a name='M-FluentFTP-FtpClient-DeleteDirInternal-System-String,System-Boolean,FluentFTP-FtpListOption-'></a>
### DeleteDirInternal(path,deleteContents,options)

Deletes the specified directory and all its contents.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path of the directory to delete |
| deleteContents | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | If the directory is not empty, remove its contents |
| options | [FluentFTP.FtpListOption](#T-FluentFTP-FtpListOption 'FluentFTP.FtpListOption') | Useful to delete hidden files or dot-files. |

<a name='M-FluentFTP-FtpClient-DeleteDirInternalAsync-System-String,System-Boolean,FluentFTP-FtpListOption,System-Threading-CancellationToken-'></a>
### DeleteDirInternalAsync(path,deleteContents,options,token)

Asynchronously removes a directory. Used by [](#!-DeleteDirectoryAsync-string- 'DeleteDirectoryAsync(string)') and
[](#!-DeleteDirectoryAsync-string, FtpListOption- 'DeleteDirectoryAsync(string, FtpListOption)').

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path of the directory to delete |
| deleteContents | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Delete the contents before deleting the folder |
| options | [FluentFTP.FtpListOption](#T-FluentFTP-FtpListOption 'FluentFTP.FtpListOption') | Useful to delete hidden files or dot-files. |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

<a name='M-FluentFTP-FtpClient-DeleteDirectory-System-String-'></a>
### DeleteDirectory(path)

Deletes the specified directory and all its contents.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path of the directory to delete |

<a name='M-FluentFTP-FtpClient-DeleteDirectory-System-String,FluentFTP-FtpListOption-'></a>
### DeleteDirectory(path,options)

Deletes the specified directory and all its contents.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path of the directory to delete |
| options | [FluentFTP.FtpListOption](#T-FluentFTP-FtpListOption 'FluentFTP.FtpListOption') | Useful to delete hidden files or dot-files. |

<a name='M-FluentFTP-FtpClient-DeleteDirectoryAsync-System-String,System-Threading-CancellationToken-'></a>
### DeleteDirectoryAsync(path,token)

Asynchronously removes a directory and all its contents.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path of the directory to delete |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

<a name='M-FluentFTP-FtpClient-DeleteDirectoryAsync-System-String,FluentFTP-FtpListOption,System-Threading-CancellationToken-'></a>
### DeleteDirectoryAsync(path,options,token)

Asynchronously removes a directory and all its contents.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path of the directory to delete |
| options | [FluentFTP.FtpListOption](#T-FluentFTP-FtpListOption 'FluentFTP.FtpListOption') | Useful to delete hidden files or dot-files. |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

<a name='M-FluentFTP-FtpClient-DeleteExtraLocalFiles-System-String,FluentFTP-FtpFolderSyncMode,System-Collections-Generic-Dictionary{System-String,System-Boolean}-'></a>
### DeleteExtraLocalFiles()

Delete the extra local files if in mirror mode

<a name='M-FluentFTP-FtpClient-DeleteExtraServerFiles-FluentFTP-FtpFolderSyncMode,System-Collections-Generic-Dictionary{System-String,System-Boolean},FluentFTP-FtpListItem[]-'></a>
### DeleteExtraServerFiles()

Delete the extra remote files if in mirror mode and the directory was pre-existing

<a name='M-FluentFTP-FtpClient-DeleteExtraServerFilesAsync-FluentFTP-FtpFolderSyncMode,System-Collections-Generic-Dictionary{System-String,System-Boolean},FluentFTP-FtpListItem[],System-Threading-CancellationToken-'></a>
### DeleteExtraServerFilesAsync()

Delete the extra remote files if in mirror mode and the directory was pre-existing

<a name='M-FluentFTP-FtpClient-DeleteFile-System-String-'></a>
### DeleteFile(path)

Deletes a file on the server

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the file |

<a name='M-FluentFTP-FtpClient-DeleteFileAsync-System-String,System-Threading-CancellationToken-'></a>
### DeleteFileAsync(path,token)

Deletes a file from the server asynchronously

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the file |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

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

<a name='M-FluentFTP-FtpClient-DisableUTF8'></a>
### DisableUTF8()

Disables UTF8 support and changes the Encoding property
back to ASCII. If the server returns an error when trying
to turn UTF8 off a FtpCommandException will be thrown.

<a name='M-FluentFTP-FtpClient-Disconnect'></a>
### Disconnect()

Disconnects from the server

<a name='M-FluentFTP-FtpClient-DisconnectAsync-System-Threading-CancellationToken-'></a>
### DisconnectAsync()

Disconnects from the server asynchronously

<a name='M-FluentFTP-FtpClient-Dispose'></a>
### Dispose()

Disconnects from the server, releases resources held by this
object.

<a name='M-FluentFTP-FtpClient-Download-System-IO-Stream,System-String,System-Int64,System-Action{FluentFTP-FtpProgress}-'></a>
### Download(outStream,remotePath,restartPosition,progress)

Downloads the specified file into the specified stream.
High-level API that takes care of various edge cases internally.
Supports very large files since it downloads data in chunks.

##### Returns

If true then the file was downloaded, false otherwise.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| outStream | [System.IO.Stream](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.Stream 'System.IO.Stream') | The stream that the file will be written to. Provide a new MemoryStream if you only want to read the file into memory. |
| remotePath | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the file on the server |
| restartPosition | [System.Int64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int64 'System.Int64') | The size of the existing file in bytes, or 0 if unknown. The download restarts from this byte index. |
| progress | [System.Action{FluentFTP.FtpProgress}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Action 'System.Action{FluentFTP.FtpProgress}') | Provide a callback to track download progress. |

<a name='M-FluentFTP-FtpClient-Download-System-Byte[]@,System-String,System-Int64,System-Action{FluentFTP-FtpProgress}-'></a>
### Download(outBytes,remotePath,restartPosition,progress)

Downloads the specified file and return the raw byte array.
High-level API that takes care of various edge cases internally.
Supports very large files since it downloads data in chunks.

##### Returns

If true then the file was downloaded, false otherwise.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| outBytes | [System.Byte[]@](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte[]@ 'System.Byte[]@') | The variable that will receive the bytes. |
| remotePath | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the file on the server |
| restartPosition | [System.Int64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int64 'System.Int64') | The size of the existing file in bytes, or 0 if unknown. The download restarts from this byte index. |
| progress | [System.Action{FluentFTP.FtpProgress}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Action 'System.Action{FluentFTP.FtpProgress}') | Provide a callback to track download progress. |

<a name='M-FluentFTP-FtpClient-DownloadAsync-System-IO-Stream,System-String,System-Int64,System-IProgress{FluentFTP-FtpProgress},System-Threading-CancellationToken-'></a>
### DownloadAsync(outStream,remotePath,restartPosition,token,progress)

Downloads the specified file into the specified stream asynchronously .
High-level API that takes care of various edge cases internally.
Supports very large files since it downloads data in chunks.

##### Returns

If true then the file was downloaded, false otherwise.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| outStream | [System.IO.Stream](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.Stream 'System.IO.Stream') | The stream that the file will be written to. Provide a new MemoryStream if you only want to read the file into memory. |
| remotePath | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the file on the server |
| restartPosition | [System.Int64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int64 'System.Int64') | The size of the existing file in bytes, or 0 if unknown. The download restarts from this byte index. |
| token | [System.IProgress{FluentFTP.FtpProgress}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IProgress 'System.IProgress{FluentFTP.FtpProgress}') | The token to monitor cancellation requests |
| progress | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Provide an implementation of IProgress to track download progress. |

<a name='M-FluentFTP-FtpClient-DownloadAsync-System-String,System-Int64,System-IProgress{FluentFTP-FtpProgress},System-Threading-CancellationToken-'></a>
### DownloadAsync(remotePath,restartPosition,token,progress)

Downloads the specified file and return the raw byte array.
High-level API that takes care of various edge cases internally.
Supports very large files since it downloads data in chunks.

##### Returns

A byte array containing the contents of the downloaded file if successful, otherwise null.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| remotePath | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the file on the server |
| restartPosition | [System.Int64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int64 'System.Int64') | The size of the existing file in bytes, or 0 if unknown. The download restarts from this byte index. |
| token | [System.IProgress{FluentFTP.FtpProgress}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IProgress 'System.IProgress{FluentFTP.FtpProgress}') | The token to monitor cancellation requests |
| progress | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Provide an implementation of IProgress to track download progress. |

<a name='M-FluentFTP-FtpClient-DownloadAsync-System-String,System-Threading-CancellationToken-'></a>
### DownloadAsync(remotePath,token)

Downloads the specified file into the specified stream asynchronously .
High-level API that takes care of various edge cases internally.
Supports very large files since it downloads data in chunks.

##### Returns

A byte array containing the contents of the downloaded file if successful, otherwise null.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| remotePath | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the file on the server |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

<a name='M-FluentFTP-FtpClient-DownloadDirectory-System-String,System-String,FluentFTP-FtpFolderSyncMode,FluentFTP-FtpLocalExists,FluentFTP-FtpVerify,System-Collections-Generic-List{FluentFTP-Rules-FtpRule},System-Action{FluentFTP-FtpProgress}-'></a>
### DownloadDirectory(localFolder,remoteFolder,mode,existsMode,verifyOptions,rules,progress)

Downloads the specified directory onto the local file system.
In Mirror mode, we will download missing files, and delete any extra files from disk that are not present on the server. This is very useful when creating an exact local backup of an FTP directory.
In Update mode, we will only download missing files and preserve any extra files on disk. This is useful when you want to simply download missing files from an FTP directory.
Only downloads the files and folders matching all the rules provided, if any.
All exceptions during downloading are caught, and the exception is stored in the related FtpResult object.

##### Returns

Returns a listing of all the remote files, indicating if they were downloaded, skipped or overwritten.
Returns a blank list if nothing was transfered. Never returns null.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| localFolder | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full path of the local folder on disk to download into. It is created if it does not exist. |
| remoteFolder | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full path of the remote FTP folder that you want to download. If it does not exist, an empty result list is returned. |
| mode | [FluentFTP.FtpFolderSyncMode](#T-FluentFTP-FtpFolderSyncMode 'FluentFTP.FtpFolderSyncMode') | Mirror or Update mode, as explained above |
| existsMode | [FluentFTP.FtpLocalExists](#T-FluentFTP-FtpLocalExists 'FluentFTP.FtpLocalExists') | If the file exists on disk, should we skip it, resume the download or restart the download? |
| verifyOptions | [FluentFTP.FtpVerify](#T-FluentFTP-FtpVerify 'FluentFTP.FtpVerify') | Sets if checksum verification is required for a successful download and what to do if it fails verification (See Remarks) |
| rules | [System.Collections.Generic.List{FluentFTP.Rules.FtpRule}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.List 'System.Collections.Generic.List{FluentFTP.Rules.FtpRule}') | Only files and folders that pass all these rules are downloaded, and the files that don't pass are skipped. In the Mirror mode, the files that fail the rules are also deleted from the local folder. |
| progress | [System.Action{FluentFTP.FtpProgress}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Action 'System.Action{FluentFTP.FtpProgress}') | Provide a callback to track download progress. |

##### Remarks

If verification is enabled (All options other than [None](#F-FluentFTP-FtpVerify-None 'FluentFTP.FtpVerify.None')) the hash will be checked against the server.  If the server does not support
any hash algorithm, then verification is ignored.  If only [OnlyChecksum](#F-FluentFTP-FtpVerify-OnlyChecksum 'FluentFTP.FtpVerify.OnlyChecksum') is set then the return of this method depends on both a successful 
upload & verification.  Additionally, if any verify option is set and a retry is attempted then overwrite will automatically switch to true for subsequent attempts.
If [Throw](#F-FluentFTP-FtpVerify-Throw 'FluentFTP.FtpVerify.Throw') is set and [Throw](#F-FluentFTP-FtpError-Throw 'FluentFTP.FtpError.Throw') is , then individual verification errors will not cause an exception
to propagate from this method.

<a name='M-FluentFTP-FtpClient-DownloadDirectoryAsync-System-String,System-String,FluentFTP-FtpFolderSyncMode,FluentFTP-FtpLocalExists,FluentFTP-FtpVerify,System-Collections-Generic-List{FluentFTP-Rules-FtpRule},System-IProgress{FluentFTP-FtpProgress},System-Threading-CancellationToken-'></a>
### DownloadDirectoryAsync(localFolder,remoteFolder,mode,existsMode,verifyOptions,rules,progress,token)

Downloads the specified directory onto the local file system.
In Mirror mode, we will download missing files, and delete any extra files from disk that are not present on the server. This is very useful when creating an exact local backup of an FTP directory.
In Update mode, we will only download missing files and preserve any extra files on disk. This is useful when you want to simply download missing files from an FTP directory.
Only downloads the files and folders matching all the rules provided, if any.
All exceptions during downloading are caught, and the exception is stored in the related FtpResult object.

##### Returns

Returns a listing of all the remote files, indicating if they were downloaded, skipped or overwritten.
Returns a blank list if nothing was transfered. Never returns null.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| localFolder | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full path of the local folder on disk to download into. It is created if it does not exist. |
| remoteFolder | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full path of the remote FTP folder that you want to download. If it does not exist, an empty result list is returned. |
| mode | [FluentFTP.FtpFolderSyncMode](#T-FluentFTP-FtpFolderSyncMode 'FluentFTP.FtpFolderSyncMode') | Mirror or Update mode, as explained above |
| existsMode | [FluentFTP.FtpLocalExists](#T-FluentFTP-FtpLocalExists 'FluentFTP.FtpLocalExists') | If the file exists on disk, should we skip it, resume the download or restart the download? |
| verifyOptions | [FluentFTP.FtpVerify](#T-FluentFTP-FtpVerify 'FluentFTP.FtpVerify') | Sets if checksum verification is required for a successful download and what to do if it fails verification (See Remarks) |
| rules | [System.Collections.Generic.List{FluentFTP.Rules.FtpRule}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.List 'System.Collections.Generic.List{FluentFTP.Rules.FtpRule}') | Only files and folders that pass all these rules are downloaded, and the files that don't pass are skipped. In the Mirror mode, the files that fail the rules are also deleted from the local folder. |
| progress | [System.IProgress{FluentFTP.FtpProgress}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IProgress 'System.IProgress{FluentFTP.FtpProgress}') | Provide an implementation of IProgress to track upload progress. |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | The token that can be used to cancel the entire process |

##### Remarks

If verification is enabled (All options other than [None](#F-FluentFTP-FtpVerify-None 'FluentFTP.FtpVerify.None')) the hash will be checked against the server.  If the server does not support
any hash algorithm, then verification is ignored.  If only [OnlyChecksum](#F-FluentFTP-FtpVerify-OnlyChecksum 'FluentFTP.FtpVerify.OnlyChecksum') is set then the return of this method depends on both a successful 
upload & verification.  Additionally, if any verify option is set and a retry is attempted then overwrite will automatically switch to true for subsequent attempts.
If [Throw](#F-FluentFTP-FtpVerify-Throw 'FluentFTP.FtpVerify.Throw') is set and [Throw](#F-FluentFTP-FtpError-Throw 'FluentFTP.FtpError.Throw') is , then individual verification errors will not cause an exception
to propagate from this method.

<a name='M-FluentFTP-FtpClient-DownloadFile-System-String,System-String,FluentFTP-FtpLocalExists,FluentFTP-FtpVerify,System-Action{FluentFTP-FtpProgress}-'></a>
### DownloadFile(localPath,remotePath,existsMode,verifyOptions,progress)

Downloads the specified file onto the local file system.
High-level API that takes care of various edge cases internally.
Supports very large files since it downloads data in chunks.

##### Returns

If true then the file was downloaded, false otherwise.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| localPath | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the file on the local file system |
| remotePath | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the file on the server |
| existsMode | [FluentFTP.FtpLocalExists](#T-FluentFTP-FtpLocalExists 'FluentFTP.FtpLocalExists') | If the file exists on disk, should we skip it, resume the download or restart the download? |
| verifyOptions | [FluentFTP.FtpVerify](#T-FluentFTP-FtpVerify 'FluentFTP.FtpVerify') | Sets if checksum verification is required for a successful download and what to do if it fails verification (See Remarks) |
| progress | [System.Action{FluentFTP.FtpProgress}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Action 'System.Action{FluentFTP.FtpProgress}') | Provide a callback to track download progress. |

##### Remarks

If verification is enabled (All options other than [None](#F-FluentFTP-FtpVerify-None 'FluentFTP.FtpVerify.None')) the hash will be checked against the server.  If the server does not support
any hash algorithm, then verification is ignored.  If only [OnlyChecksum](#F-FluentFTP-FtpVerify-OnlyChecksum 'FluentFTP.FtpVerify.OnlyChecksum') is set then the return of this method depends on both a successful 
upload & verification.  Additionally, if any verify option is set and a retry is attempted then overwrite will automatically be set to true for subsequent attempts.

<a name='M-FluentFTP-FtpClient-DownloadFileAsync-System-String,System-String,FluentFTP-FtpLocalExists,FluentFTP-FtpVerify,System-IProgress{FluentFTP-FtpProgress},System-Threading-CancellationToken-'></a>
### DownloadFileAsync(localPath,remotePath,existsMode,verifyOptions,progress,token)

Downloads the specified file onto the local file system asynchronously.
High-level API that takes care of various edge cases internally.
Supports very large files since it downloads data in chunks.

##### Returns

If true then the file was downloaded, false otherwise.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| localPath | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the file on the local file system |
| remotePath | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the file on the server |
| existsMode | [FluentFTP.FtpLocalExists](#T-FluentFTP-FtpLocalExists 'FluentFTP.FtpLocalExists') | Overwrite if you want the local file to be overwritten if it already exists. Append will also create a new file if it dosen't exists |
| verifyOptions | [FluentFTP.FtpVerify](#T-FluentFTP-FtpVerify 'FluentFTP.FtpVerify') | Sets if checksum verification is required for a successful download and what to do if it fails verification (See Remarks) |
| progress | [System.IProgress{FluentFTP.FtpProgress}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IProgress 'System.IProgress{FluentFTP.FtpProgress}') | Provide an implementation of IProgress to track download progress. |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

##### Remarks

If verification is enabled (All options other than [None](#F-FluentFTP-FtpVerify-None 'FluentFTP.FtpVerify.None')) the hash will be checked against the server.  If the server does not support
any hash algorithm, then verification is ignored.  If only [OnlyChecksum](#F-FluentFTP-FtpVerify-OnlyChecksum 'FluentFTP.FtpVerify.OnlyChecksum') is set then the return of this method depends on both a successful 
upload & verification.  Additionally, if any verify option is set and a retry is attempted then overwrite will automatically be set to true for subsequent attempts.

<a name='M-FluentFTP-FtpClient-DownloadFileInternal-System-String,System-IO-Stream,System-Int64,System-Action{FluentFTP-FtpProgress}-'></a>
### DownloadFileInternal()

Download a file from the server and write the data into the given stream.
Reads data in chunks. Retries if server disconnects midway.

<a name='M-FluentFTP-FtpClient-DownloadFileInternalAsync-System-String,System-IO-Stream,System-Int64,System-IProgress{FluentFTP-FtpProgress},System-Threading-CancellationToken-'></a>
### DownloadFileInternalAsync()

Download a file from the server and write the data into the given stream asynchronously.
Reads data in chunks. Retries if server disconnects midway.

<a name='M-FluentFTP-FtpClient-DownloadFiles-System-String,System-Collections-Generic-IEnumerable{System-String},FluentFTP-FtpLocalExists,FluentFTP-FtpVerify,FluentFTP-FtpError-'></a>
### DownloadFiles(localDir,remotePaths,existsMode,verifyOptions,errorHandling)

Downloads the specified files into a local single directory.
High-level API that takes care of various edge cases internally.
Supports very large files since it downloads data in chunks.
Same speed as [](#o-DownloadFile 'DownloadFile').

##### Returns

The count of how many files were downloaded successfully. When existing files are skipped, they are not counted.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| localDir | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the directory that files will be downloaded into. |
| remotePaths | [System.Collections.Generic.IEnumerable{System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{System.String}') | The full or relative paths to the files on the server |
| existsMode | [FluentFTP.FtpLocalExists](#T-FluentFTP-FtpLocalExists 'FluentFTP.FtpLocalExists') | If the file exists on disk, should we skip it, resume the download or restart the download? |
| verifyOptions | [FluentFTP.FtpVerify](#T-FluentFTP-FtpVerify 'FluentFTP.FtpVerify') | Sets if checksum verification is required for a successful download and what to do if it fails verification (See Remarks) |
| errorHandling | [FluentFTP.FtpError](#T-FluentFTP-FtpError 'FluentFTP.FtpError') | Used to determine how errors are handled |

##### Remarks

If verification is enabled (All options other than [None](#F-FluentFTP-FtpVerify-None 'FluentFTP.FtpVerify.None')) the hash will be checked against the server.  If the server does not support
any hash algorithm, then verification is ignored.  If only [OnlyChecksum](#F-FluentFTP-FtpVerify-OnlyChecksum 'FluentFTP.FtpVerify.OnlyChecksum') is set then the return of this method depends on both a successful 
upload & verification.  Additionally, if any verify option is set and a retry is attempted then overwrite will automatically switch to true for subsequent attempts.
If [Throw](#F-FluentFTP-FtpVerify-Throw 'FluentFTP.FtpVerify.Throw') is set and [Throw](#F-FluentFTP-FtpError-Throw 'FluentFTP.FtpError.Throw') is , then individual verification errors will not cause an exception
to propagate from this method.

<a name='M-FluentFTP-FtpClient-DownloadFilesAsync-System-String,System-Collections-Generic-IEnumerable{System-String},FluentFTP-FtpLocalExists,FluentFTP-FtpVerify,FluentFTP-FtpError,System-Threading-CancellationToken-'></a>
### DownloadFilesAsync(localDir,remotePaths,existsMode,verifyOptions,errorHandling,token)

Downloads the specified files into a local single directory.
High-level API that takes care of various edge cases internally.
Supports very large files since it downloads data in chunks.
Same speed as [](#o-DownloadFile 'DownloadFile').

##### Returns

The count of how many files were downloaded successfully. When existing files are skipped, they are not counted.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| localDir | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the directory that files will be downloaded. |
| remotePaths | [System.Collections.Generic.IEnumerable{System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{System.String}') | The full or relative paths to the files on the server |
| existsMode | [FluentFTP.FtpLocalExists](#T-FluentFTP-FtpLocalExists 'FluentFTP.FtpLocalExists') | Overwrite if you want the local file to be overwritten if it already exists. Append will also create a new file if it dosen't exists |
| verifyOptions | [FluentFTP.FtpVerify](#T-FluentFTP-FtpVerify 'FluentFTP.FtpVerify') | Sets if checksum verification is required for a successful download and what to do if it fails verification (See Remarks) |
| errorHandling | [FluentFTP.FtpError](#T-FluentFTP-FtpError 'FluentFTP.FtpError') | Used to determine how errors are handled |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | The token that can be used to cancel the entire process |

##### Remarks

If verification is enabled (All options other than [None](#F-FluentFTP-FtpVerify-None 'FluentFTP.FtpVerify.None')) the hash will be checked against the server.  If the server does not support
any hash algorithm, then verification is ignored.  If only [OnlyChecksum](#F-FluentFTP-FtpVerify-OnlyChecksum 'FluentFTP.FtpVerify.OnlyChecksum') is set then the return of this method depends on both a successful 
upload & verification.  Additionally, if any verify option is set and a retry is attempted then overwrite will automatically be set to true for subsequent attempts.
If [Throw](#F-FluentFTP-FtpVerify-Throw 'FluentFTP.FtpVerify.Throw') is set and [Throw](#F-FluentFTP-FtpError-Throw 'FluentFTP.FtpError.Throw') is , then individual verification errors will not cause an exception
to propagate from this method.

<a name='M-FluentFTP-FtpClient-DownloadServerFiles-System-Collections-Generic-List{FluentFTP-FtpResult},FluentFTP-FtpLocalExists,FluentFTP-FtpVerify,System-Action{FluentFTP-FtpProgress}-'></a>
### DownloadServerFiles()

Download all the listed files and folders from the main directory

<a name='M-FluentFTP-FtpClient-DownloadServerFilesAsync-System-Collections-Generic-List{FluentFTP-FtpResult},FluentFTP-FtpLocalExists,FluentFTP-FtpVerify,System-IProgress{FluentFTP-FtpProgress},System-Threading-CancellationToken-'></a>
### DownloadServerFilesAsync()

Download all the listed files and folders from the main directory

<a name='M-FluentFTP-FtpClient-EndConnect-System-IAsyncResult-'></a>
### EndConnect(ar)

Ends an asynchronous connection attempt to the server from [BeginConnect](#M-FluentFTP-FtpClient-BeginConnect-System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginConnect(System.AsyncCallback,System.Object)')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ar | [System.IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') | [IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') returned from [BeginConnect](#M-FluentFTP-FtpClient-BeginConnect-System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginConnect(System.AsyncCallback,System.Object)') |

<a name='M-FluentFTP-FtpClient-EndCreateDirectory-System-IAsyncResult-'></a>
### EndCreateDirectory(ar)

Ends a call to [](#o-BeginCreateDirectory 'BeginCreateDirectory')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ar | [System.IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') | IAsyncResult returned from [](#o-BeginCreateDirectory 'BeginCreateDirectory') |

<a name='M-FluentFTP-FtpClient-EndDeleteDirectory-System-IAsyncResult-'></a>
### EndDeleteDirectory(ar)

Ends a call to [](#o-BeginDeleteDirectory 'BeginDeleteDirectory')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ar | [System.IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') | IAsyncResult returned from BeginDeleteDirectory |

<a name='M-FluentFTP-FtpClient-EndDeleteFile-System-IAsyncResult-'></a>
### EndDeleteFile(ar)

Ends a call to [BeginDeleteFile](#M-FluentFTP-FtpClient-BeginDeleteFile-System-String,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginDeleteFile(System.String,System.AsyncCallback,System.Object)')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ar | [System.IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') | IAsyncResult returned from BeginDeleteFile |

<a name='M-FluentFTP-FtpClient-EndDereferenceLink-System-IAsyncResult-'></a>
### EndDereferenceLink(ar)

Ends a call to [](#o-BeginDereferenceLink 'BeginDereferenceLink')

##### Returns

A [FtpListItem](#T-FluentFTP-FtpListItem 'FluentFTP.FtpListItem'), or null if the link can't be dereferenced

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ar | [System.IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') | IAsyncResult |

<a name='M-FluentFTP-FtpClient-EndDirectoryExists-System-IAsyncResult-'></a>
### EndDirectoryExists(ar)

Ends a call to [BeginDirectoryExists](#M-FluentFTP-FtpClient-BeginDirectoryExists-System-String,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginDirectoryExists(System.String,System.AsyncCallback,System.Object)')

##### Returns

True if the directory exists. False otherwise.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ar | [System.IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') | IAsyncResult returned from BeginDirectoryExists |

<a name='M-FluentFTP-FtpClient-EndDisconnect-System-IAsyncResult-'></a>
### EndDisconnect(ar)

Ends a call to [BeginDisconnect](#M-FluentFTP-FtpClient-BeginDisconnect-System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginDisconnect(System.AsyncCallback,System.Object)')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ar | [System.IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') | [IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') returned from [BeginDisconnect](#M-FluentFTP-FtpClient-BeginDisconnect-System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginDisconnect(System.AsyncCallback,System.Object)') |

<a name='M-FluentFTP-FtpClient-EndExecute-System-IAsyncResult-'></a>
### EndExecute(ar)

Ends an asynchronous command

##### Returns

FtpReply object (never null).

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ar | [System.IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') | IAsyncResult returned from BeginExecute |

<a name='M-FluentFTP-FtpClient-EndFileExists-System-IAsyncResult-'></a>
### EndFileExists(ar)

Ends a call to [](#o-BeginFileExists 'BeginFileExists')

##### Returns

True if the file exists, false otherwise

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ar | [System.IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') | IAsyncResult returned from [](#o-BeginFileExists 'BeginFileExists') |

<a name='M-FluentFTP-FtpClient-EndGetChecksum-System-IAsyncResult-'></a>
### EndGetChecksum(ar)

Ends an asynchronous call to [BeginGetChecksum](#M-FluentFTP-FtpClient-BeginGetChecksum-System-String,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginGetChecksum(System.String,System.AsyncCallback,System.Object)')

##### Returns

[FtpHash](#T-FluentFTP-FtpHash 'FluentFTP.FtpHash') object containing the value and algorithm. Use the [IsValid](#P-FluentFTP-FtpHash-IsValid 'FluentFTP.FtpHash.IsValid') property to
determine if this command was successful. [FtpCommandException](#T-FluentFTP-FtpCommandException 'FluentFTP.FtpCommandException')s can be thrown from
the underlying calls.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ar | [System.IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') | IAsyncResult returned from [BeginGetChecksum](#M-FluentFTP-FtpClient-BeginGetChecksum-System-String,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginGetChecksum(System.String,System.AsyncCallback,System.Object)') |

<a name='M-FluentFTP-FtpClient-EndGetFileSize-System-IAsyncResult-'></a>
### EndGetFileSize(ar)

Ends a call to [BeginGetFileSize](#M-FluentFTP-FtpClient-BeginGetFileSize-System-String,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginGetFileSize(System.String,System.AsyncCallback,System.Object)')

##### Returns

The size of the file, -1 if there was a problem.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ar | [System.IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') | IAsyncResult returned from [BeginGetFileSize](#M-FluentFTP-FtpClient-BeginGetFileSize-System-String,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginGetFileSize(System.String,System.AsyncCallback,System.Object)') |

<a name='M-FluentFTP-FtpClient-EndGetHash-System-IAsyncResult-'></a>
### EndGetHash(ar)

Ends an asynchronous call to [BeginGetHash](#M-FluentFTP-FtpClient-BeginGetHash-System-String,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginGetHash(System.String,System.AsyncCallback,System.Object)')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ar | [System.IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') | IAsyncResult returned from [BeginGetHash](#M-FluentFTP-FtpClient-BeginGetHash-System-String,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginGetHash(System.String,System.AsyncCallback,System.Object)') |

<a name='M-FluentFTP-FtpClient-EndGetHashAlgorithm-System-IAsyncResult-'></a>
### EndGetHashAlgorithm(ar)

Ends a call to [BeginGetHashAlgorithm](#M-FluentFTP-FtpClient-BeginGetHashAlgorithm-System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginGetHashAlgorithm(System.AsyncCallback,System.Object)')

##### Returns

The [FtpHashAlgorithm](#T-FluentFTP-FtpHashAlgorithm 'FluentFTP.FtpHashAlgorithm') flag or [NONE](#F-FluentFTP-FtpHashAlgorithm-NONE 'FluentFTP.FtpHashAlgorithm.NONE') if there was a problem.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ar | [System.IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') | IAsyncResult returned from [BeginGetHashAlgorithm](#M-FluentFTP-FtpClient-BeginGetHashAlgorithm-System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginGetHashAlgorithm(System.AsyncCallback,System.Object)') |

<a name='M-FluentFTP-FtpClient-EndGetListing-System-IAsyncResult-'></a>
### EndGetListing(ar)

Ends a call to [](#o-BeginGetListing 'BeginGetListing')

##### Returns

An array of items retrieved in the listing

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ar | [System.IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') | IAsyncResult return from [](#o-BeginGetListing 'BeginGetListing') |

<a name='M-FluentFTP-FtpClient-EndGetMD5-System-IAsyncResult-'></a>
### EndGetMD5(ar)

Ends an asynchronous call to [BeginGetMD5](#M-FluentFTP-FtpClient-BeginGetMD5-System-String,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginGetMD5(System.String,System.AsyncCallback,System.Object)')

##### Returns

The MD5 hash of the specified file.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ar | [System.IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') | IAsyncResult returned from [BeginGetMD5](#M-FluentFTP-FtpClient-BeginGetMD5-System-String,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginGetMD5(System.String,System.AsyncCallback,System.Object)') |

<a name='M-FluentFTP-FtpClient-EndGetModifiedTime-System-IAsyncResult-'></a>
### EndGetModifiedTime(ar)

Ends a call to [BeginGetModifiedTime](#M-FluentFTP-FtpClient-BeginGetModifiedTime-System-String,FluentFTP-FtpDate,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginGetModifiedTime(System.String,FluentFTP.FtpDate,System.AsyncCallback,System.Object)')

##### Returns

The modified time, or [MinValue](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime.MinValue 'System.DateTime.MinValue') if there was a problem

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ar | [System.IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') | IAsyncResult returned from [BeginGetModifiedTime](#M-FluentFTP-FtpClient-BeginGetModifiedTime-System-String,FluentFTP-FtpDate,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginGetModifiedTime(System.String,FluentFTP.FtpDate,System.AsyncCallback,System.Object)') |

<a name='M-FluentFTP-FtpClient-EndGetNameListing-System-IAsyncResult-'></a>
### EndGetNameListing(ar)

Ends a call to [](#o-BeginGetNameListing 'BeginGetNameListing')

##### Returns

An array of file and directory names if any were returned.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ar | [System.IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') | IAsyncResult object returned from [](#o-BeginGetNameListing 'BeginGetNameListing') |

<a name='M-FluentFTP-FtpClient-EndGetObjectInfo-System-IAsyncResult-'></a>
### EndGetObjectInfo(ar)

Ends a call to [BeginGetObjectInfo](#M-FluentFTP-FtpClient-BeginGetObjectInfo-System-String,System-Boolean,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginGetObjectInfo(System.String,System.Boolean,System.AsyncCallback,System.Object)')

##### Returns

A [FtpListItem](#T-FluentFTP-FtpListItem 'FluentFTP.FtpListItem') if the command succeeded, or null if there was a problem.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ar | [System.IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') | IAsyncResult returned from [BeginGetObjectInfo](#M-FluentFTP-FtpClient-BeginGetObjectInfo-System-String,System-Boolean,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginGetObjectInfo(System.String,System.Boolean,System.AsyncCallback,System.Object)') |

<a name='M-FluentFTP-FtpClient-EndGetWorkingDirectory-System-IAsyncResult-'></a>
### EndGetWorkingDirectory(ar)

Ends a call to [BeginGetWorkingDirectory](#M-FluentFTP-FtpClient-BeginGetWorkingDirectory-System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginGetWorkingDirectory(System.AsyncCallback,System.Object)')

##### Returns

The current working directory

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ar | [System.IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') | IAsyncResult returned from [BeginGetWorkingDirectory](#M-FluentFTP-FtpClient-BeginGetWorkingDirectory-System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginGetWorkingDirectory(System.AsyncCallback,System.Object)') |

<a name='M-FluentFTP-FtpClient-EndGetXCRC-System-IAsyncResult-'></a>
### EndGetXCRC(ar)

Ends an asynchronous call to [BeginGetXCRC](#M-FluentFTP-FtpClient-BeginGetXCRC-System-String,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginGetXCRC(System.String,System.AsyncCallback,System.Object)')

##### Returns

The CRC hash of the specified file.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ar | [System.IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') | IAsyncResult returned from [BeginGetXCRC](#M-FluentFTP-FtpClient-BeginGetXCRC-System-String,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginGetXCRC(System.String,System.AsyncCallback,System.Object)') |

<a name='M-FluentFTP-FtpClient-EndGetXMD5-System-IAsyncResult-'></a>
### EndGetXMD5(ar)

Ends an asynchronous call to [BeginGetXMD5](#M-FluentFTP-FtpClient-BeginGetXMD5-System-String,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginGetXMD5(System.String,System.AsyncCallback,System.Object)')

##### Returns

The MD5 hash of the specified file.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ar | [System.IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') | IAsyncResult returned from [BeginGetXMD5](#M-FluentFTP-FtpClient-BeginGetXMD5-System-String,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginGetXMD5(System.String,System.AsyncCallback,System.Object)') |

<a name='M-FluentFTP-FtpClient-EndGetXSHA1-System-IAsyncResult-'></a>
### EndGetXSHA1(ar)

Ends an asynchronous call to [BeginGetXSHA1](#M-FluentFTP-FtpClient-BeginGetXSHA1-System-String,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginGetXSHA1(System.String,System.AsyncCallback,System.Object)')

##### Returns

The SHA-1 hash of the specified file.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ar | [System.IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') | IAsyncResult returned from [BeginGetXSHA1](#M-FluentFTP-FtpClient-BeginGetXSHA1-System-String,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginGetXSHA1(System.String,System.AsyncCallback,System.Object)') |

<a name='M-FluentFTP-FtpClient-EndGetXSHA256-System-IAsyncResult-'></a>
### EndGetXSHA256(ar)

Ends an asynchronous call to [BeginGetXSHA256](#M-FluentFTP-FtpClient-BeginGetXSHA256-System-String,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginGetXSHA256(System.String,System.AsyncCallback,System.Object)')

##### Returns

The SHA-256 hash of the specified file.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ar | [System.IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') | IAsyncResult returned from [BeginGetXSHA256](#M-FluentFTP-FtpClient-BeginGetXSHA256-System-String,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginGetXSHA256(System.String,System.AsyncCallback,System.Object)') |

<a name='M-FluentFTP-FtpClient-EndGetXSHA512-System-IAsyncResult-'></a>
### EndGetXSHA512(ar)

Ends an asynchronous call to [BeginGetXSHA512](#M-FluentFTP-FtpClient-BeginGetXSHA512-System-String,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginGetXSHA512(System.String,System.AsyncCallback,System.Object)')

##### Returns

The SHA-512 hash of the specified file.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ar | [System.IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') | IAsyncResult returned from [BeginGetXSHA512](#M-FluentFTP-FtpClient-BeginGetXSHA512-System-String,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginGetXSHA512(System.String,System.AsyncCallback,System.Object)') |

<a name='M-FluentFTP-FtpClient-EndMoveDirectory-System-IAsyncResult-'></a>
### EndMoveDirectory(ar)

Ends a call to [BeginMoveDirectory](#M-FluentFTP-FtpClient-BeginMoveDirectory-System-String,System-String,FluentFTP-FtpRemoteExists,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginMoveDirectory(System.String,System.String,FluentFTP.FtpRemoteExists,System.AsyncCallback,System.Object)')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ar | [System.IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') | IAsyncResult returned from [BeginMoveDirectory](#M-FluentFTP-FtpClient-BeginMoveDirectory-System-String,System-String,FluentFTP-FtpRemoteExists,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginMoveDirectory(System.String,System.String,FluentFTP.FtpRemoteExists,System.AsyncCallback,System.Object)') |

<a name='M-FluentFTP-FtpClient-EndMoveFile-System-IAsyncResult-'></a>
### EndMoveFile(ar)

Ends a call to [BeginMoveFile](#M-FluentFTP-FtpClient-BeginMoveFile-System-String,System-String,FluentFTP-FtpRemoteExists,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginMoveFile(System.String,System.String,FluentFTP.FtpRemoteExists,System.AsyncCallback,System.Object)')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ar | [System.IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') | IAsyncResult returned from [BeginMoveFile](#M-FluentFTP-FtpClient-BeginMoveFile-System-String,System-String,FluentFTP-FtpRemoteExists,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginMoveFile(System.String,System.String,FluentFTP.FtpRemoteExists,System.AsyncCallback,System.Object)') |

<a name='M-FluentFTP-FtpClient-EndOpenAppend-System-IAsyncResult-'></a>
### EndOpenAppend(ar)

Ends a call to [](#o-BeginOpenAppend 'BeginOpenAppend')

##### Returns

A writable stream

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ar | [System.IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') | [IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') returned from [](#o-BeginOpenAppend 'BeginOpenAppend') |

<a name='M-FluentFTP-FtpClient-EndOpenRead-System-IAsyncResult-'></a>
### EndOpenRead(ar)

Ends a call to [](#o-BeginOpenRead 'BeginOpenRead')

##### Returns

A readable stream of the remote file

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ar | [System.IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') | [IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') returned from [](#o-BeginOpenRead 'BeginOpenRead') |

<a name='M-FluentFTP-FtpClient-EndOpenWrite-System-IAsyncResult-'></a>
### EndOpenWrite(ar)

Ends a call to [](#o-BeginOpenWrite 'BeginOpenWrite')

##### Returns

A writable stream

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ar | [System.IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') | [IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') returned from [](#o-BeginOpenWrite 'BeginOpenWrite') |

<a name='M-FluentFTP-FtpClient-EndRename-System-IAsyncResult-'></a>
### EndRename(ar)

Ends a call to [BeginRename](#M-FluentFTP-FtpClient-BeginRename-System-String,System-String,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginRename(System.String,System.String,System.AsyncCallback,System.Object)')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ar | [System.IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') | IAsyncResult returned from [BeginRename](#M-FluentFTP-FtpClient-BeginRename-System-String,System-String,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginRename(System.String,System.String,System.AsyncCallback,System.Object)') |

<a name='M-FluentFTP-FtpClient-EndSetDataType-System-IAsyncResult-'></a>
### EndSetDataType(ar)

Ends a call to [BeginSetDataType](#M-FluentFTP-FtpClient-BeginSetDataType-FluentFTP-FtpDataType,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginSetDataType(FluentFTP.FtpDataType,System.AsyncCallback,System.Object)')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ar | [System.IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') | IAsyncResult returned from [BeginSetDataType](#M-FluentFTP-FtpClient-BeginSetDataType-FluentFTP-FtpDataType,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginSetDataType(FluentFTP.FtpDataType,System.AsyncCallback,System.Object)') |

<a name='M-FluentFTP-FtpClient-EndSetHashAlgorithm-System-IAsyncResult-'></a>
### EndSetHashAlgorithm(ar)

Ends an asynchronous call to [BeginSetHashAlgorithm](#M-FluentFTP-FtpClient-BeginSetHashAlgorithm-FluentFTP-FtpHashAlgorithm,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginSetHashAlgorithm(FluentFTP.FtpHashAlgorithm,System.AsyncCallback,System.Object)')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ar | [System.IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') | IAsyncResult returned from [BeginSetHashAlgorithm](#M-FluentFTP-FtpClient-BeginSetHashAlgorithm-FluentFTP-FtpHashAlgorithm,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginSetHashAlgorithm(FluentFTP.FtpHashAlgorithm,System.AsyncCallback,System.Object)') |

<a name='M-FluentFTP-FtpClient-EndSetModifiedTime-System-IAsyncResult-'></a>
### EndSetModifiedTime(ar)

Ends a call to [BeginSetModifiedTime](#M-FluentFTP-FtpClient-BeginSetModifiedTime-System-String,System-DateTime,FluentFTP-FtpDate,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginSetModifiedTime(System.String,System.DateTime,FluentFTP.FtpDate,System.AsyncCallback,System.Object)')

##### Returns

The modified time, or [MinValue](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime.MinValue 'System.DateTime.MinValue') if there was a problem

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ar | [System.IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') | IAsyncResult returned from [BeginSetModifiedTime](#M-FluentFTP-FtpClient-BeginSetModifiedTime-System-String,System-DateTime,FluentFTP-FtpDate,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginSetModifiedTime(System.String,System.DateTime,FluentFTP.FtpDate,System.AsyncCallback,System.Object)') |

<a name='M-FluentFTP-FtpClient-EndSetWorkingDirectory-System-IAsyncResult-'></a>
### EndSetWorkingDirectory(ar)

Ends a call to [BeginSetWorkingDirectory](#M-FluentFTP-FtpClient-BeginSetWorkingDirectory-System-String,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginSetWorkingDirectory(System.String,System.AsyncCallback,System.Object)')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ar | [System.IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') | IAsyncResult returned from [BeginSetWorkingDirectory](#M-FluentFTP-FtpClient-BeginSetWorkingDirectory-System-String,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginSetWorkingDirectory(System.String,System.AsyncCallback,System.Object)') |

<a name='M-FluentFTP-FtpClient-Execute-System-String-'></a>
### Execute(command)

Executes a command

##### Returns

The servers reply to the command

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| command | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The command to execute |

<a name='M-FluentFTP-FtpClient-ExecuteAsync-System-String,System-Threading-CancellationToken-'></a>
### ExecuteAsync(command,token)

Performs an asynchronous execution of the specified command

##### Returns

The servers reply to the command

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| command | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The command to execute |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

<a name='M-FluentFTP-FtpClient-FileExists-System-String-'></a>
### FileExists(path)

Checks if a file exists on the server.

##### Returns

True if the file exists

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the file |

<a name='M-FluentFTP-FtpClient-FileExistsAsync-System-String,System-Threading-CancellationToken-'></a>
### FileExistsAsync(path,token)

Checks if a file exists on the server asynchronously.

##### Returns

True if the file exists, false otherwise

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the file |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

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

<a name='M-FluentFTP-FtpClient-GetChecksum-System-String-'></a>
### GetChecksum(path)

Retrieves a checksum of the given file using a checksum method that the server supports, if any.

##### Returns

[FtpHash](#T-FluentFTP-FtpHash 'FluentFTP.FtpHash') object containing the value and algorithm. Use the [IsValid](#P-FluentFTP-FtpHash-IsValid 'FluentFTP.FtpHash.IsValid') property to
determine if this command was successful. [FtpCommandException](#T-FluentFTP-FtpCommandException 'FluentFTP.FtpCommandException')s can be thrown from
the underlying calls.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Full or relative path of the file to checksum |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [FluentFTP.FtpCommandException](#T-FluentFTP-FtpCommandException 'FluentFTP.FtpCommandException') | The command fails |

##### Remarks

The algorithm used goes in this order:
1. HASH command; server preferred algorithm. See [SetHashAlgorithm](#M-FluentFTP-FtpClient-SetHashAlgorithm-FluentFTP-FtpHashAlgorithm- 'FluentFTP.FtpClient.SetHashAlgorithm(FluentFTP.FtpHashAlgorithm)')
2. MD5 / XMD5 commands
3. XSHA1 command
4. XSHA256 command
5. XSHA512 command
6. XCRC command

<a name='M-FluentFTP-FtpClient-GetChecksumAsync-System-String,System-Threading-CancellationToken-'></a>
### GetChecksumAsync(path,token)

Retrieves a checksum of the given file using a checksum method that the server supports, if any.

##### Returns

[FtpHash](#T-FluentFTP-FtpHash 'FluentFTP.FtpHash') object containing the value and algorithm. Use the [IsValid](#P-FluentFTP-FtpHash-IsValid 'FluentFTP.FtpHash.IsValid') property to
determine if this command was successful. [FtpCommandException](#T-FluentFTP-FtpCommandException 'FluentFTP.FtpCommandException')s can be thrown from
the underlying calls.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Full or relative path of the file to checksum |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [FluentFTP.FtpCommandException](#T-FluentFTP-FtpCommandException 'FluentFTP.FtpCommandException') | The command fails |

##### Remarks

The algorithm used goes in this order:
1. HASH command; server preferred algorithm. See [SetHashAlgorithm](#M-FluentFTP-FtpClient-SetHashAlgorithm-FluentFTP-FtpHashAlgorithm- 'FluentFTP.FtpClient.SetHashAlgorithm(FluentFTP.FtpHashAlgorithm)')
2. MD5 / XMD5 commands
3. XSHA1 command
4. XSHA256 command
5. XSHA512 command
6. XCRC command

<a name='M-FluentFTP-FtpClient-GetChmod-System-String-'></a>
### GetChmod(path)

Retrieve the permissions of the given file/folder as an integer in the CHMOD format.
Throws FtpCommandException if there is an issue.
Returns 0 if the server did not specify a permission value.
Use \`GetFilePermissions\` if you required the permissions in the FtpPermission format.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the item |

<a name='M-FluentFTP-FtpClient-GetChmodAsync-System-String,System-Threading-CancellationToken-'></a>
### GetChmodAsync(path,token)

Retrieve the permissions of the given file/folder as an integer in the CHMOD format.
Throws FtpCommandException if there is an issue.
Returns 0 if the server did not specify a permission value.
Use \`GetFilePermissions\` if you required the permissions in the FtpPermission format.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the item |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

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

<a name='M-FluentFTP-FtpClient-GetFilePermissions-System-String-'></a>
### GetFilePermissions(path)

Retrieve the permissions of the given file/folder as an FtpListItem object with all "Permission" properties set.
Throws FtpCommandException if there is an issue.
Returns null if the server did not specify a permission value.
Use \`GetChmod\` if you required the integer value instead.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the item |

<a name='M-FluentFTP-FtpClient-GetFilePermissionsAsync-System-String,System-Threading-CancellationToken-'></a>
### GetFilePermissionsAsync(path,token)

Retrieve the permissions of the given file/folder as an FtpListItem object with all "Permission" properties set.
Throws FtpCommandException if there is an issue.
Returns null if the server did not specify a permission value.
Use \`GetChmod\` if you required the integer value instead.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the item |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

<a name='M-FluentFTP-FtpClient-GetFileSize-System-String-'></a>
### GetFileSize(path)

Gets the size of a remote file, in bytes.

##### Returns

-1 if the command fails, otherwise the file size

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path of the file |

<a name='M-FluentFTP-FtpClient-GetFileSizeAsync-System-String,System-Threading-CancellationToken-'></a>
### GetFileSizeAsync(path,token)

Asynchronously gets the size of a remote file, in bytes.

##### Returns

The size of the file, -1 if there was a problem.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path of the file |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

<a name='M-FluentFTP-FtpClient-GetFileSizeInternal-System-String,FluentFTP-FtpSizeReply-'></a>
### GetFileSizeInternal()

Gets the file size of an object, without locking

<a name='M-FluentFTP-FtpClient-GetFileSizeInternalAsync-System-String,System-Threading-CancellationToken,FluentFTP-FtpSizeReply-'></a>
### GetFileSizeInternalAsync()

Gets the file size of an object, without locking

<a name='M-FluentFTP-FtpClient-GetFilesToDownload-System-String,System-String,System-Collections-Generic-List{FluentFTP-Rules-FtpRule},System-Collections-Generic-List{FluentFTP-FtpResult},FluentFTP-FtpListItem[],System-Collections-Generic-Dictionary{System-String,System-Boolean}-'></a>
### GetFilesToDownload()

Get a list of all the files and folders that need to be downloaded

<a name='M-FluentFTP-FtpClient-GetFilesToUpload-System-String,System-String,System-Collections-Generic-List{FluentFTP-Rules-FtpRule},System-Collections-Generic-List{FluentFTP-FtpResult},System-Collections-Generic-Dictionary{System-String,System-Boolean},System-String[]-'></a>
### GetFilesToUpload()

Get a list of all the files that need to be uploaded within the main directory

<a name='M-FluentFTP-FtpClient-GetHash-System-String-'></a>
### GetHash(path)

Gets the hash of an object on the server using the currently selected hash algorithm.

##### Returns

The hash of the file.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Full or relative path of the object to compute the hash for. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [FluentFTP.FtpCommandException](#T-FluentFTP-FtpCommandException 'FluentFTP.FtpCommandException') | Thrown if the [HashAlgorithms](#P-FluentFTP-FtpClient-HashAlgorithms 'FluentFTP.FtpClient.HashAlgorithms') property is [NONE](#F-FluentFTP-FtpHashAlgorithm-NONE 'FluentFTP.FtpHashAlgorithm.NONE'), 
the remote path does not exist, or the command cannot be executed. |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | Path argument is null |
| [System.NotImplementedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.NotImplementedException 'System.NotImplementedException') | Thrown when an unknown hash algorithm type is returned by the server |

##### Remarks

Supported algorithms, if any, are available in the [HashAlgorithms](#P-FluentFTP-FtpClient-HashAlgorithms 'FluentFTP.FtpClient.HashAlgorithms')
property. You should confirm that it's not equal
to [NONE](#F-FluentFTP-FtpHashAlgorithm-NONE 'FluentFTP.FtpHashAlgorithm.NONE') before calling this method
otherwise the server trigger a [FtpCommandException](#T-FluentFTP-FtpCommandException 'FluentFTP.FtpCommandException')
due to a lack of support for the HASH command. You can
set the algorithm using the [SetHashAlgorithm](#M-FluentFTP-FtpClient-SetHashAlgorithm-FluentFTP-FtpHashAlgorithm- 'FluentFTP.FtpClient.SetHashAlgorithm(FluentFTP.FtpHashAlgorithm)') method and
you can query the server for the current hash algorithm
using the [GetHashAlgorithm](#M-FluentFTP-FtpClient-GetHashAlgorithm 'FluentFTP.FtpClient.GetHashAlgorithm') method.

This feature is experimental and based on the following draft:
http://tools.ietf.org/html/draft-bryan-ftpext-hash-02

<a name='M-FluentFTP-FtpClient-GetHashAlgorithm'></a>
### GetHashAlgorithm()

Gets the currently selected hash algorithm for the HASH command.

##### Returns

The [FtpHashAlgorithm](#T-FluentFTP-FtpHashAlgorithm 'FluentFTP.FtpHashAlgorithm') flag or [NONE](#F-FluentFTP-FtpHashAlgorithm-NONE 'FluentFTP.FtpHashAlgorithm.NONE') if there was a problem.

##### Remarks

This feature is experimental. See this link for details:
http://tools.ietf.org/html/draft-bryan-ftpext-hash-02

<a name='M-FluentFTP-FtpClient-GetHashAlgorithmAsync'></a>
### GetHashAlgorithmAsync()

Gets the currently selected hash algorithm for the HASH command asynchronously.

##### Returns

The [FtpHashAlgorithm](#T-FluentFTP-FtpHashAlgorithm 'FluentFTP.FtpHashAlgorithm') flag or [NONE](#F-FluentFTP-FtpHashAlgorithm-NONE 'FluentFTP.FtpHashAlgorithm.NONE') if there was a problem.

##### Remarks

This feature is experimental. See this link for details:
http://tools.ietf.org/html/draft-bryan-ftpext-hash-02

<a name='M-FluentFTP-FtpClient-GetHashAsync-System-String,System-Threading-CancellationToken-'></a>
### GetHashAsync(path,token)

Gets the hash of an object on the server using the currently selected hash algorithm asynchronously.

##### Returns

The hash of the file.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The file you want the server to compute the hash for |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [FluentFTP.FtpCommandException](#T-FluentFTP-FtpCommandException 'FluentFTP.FtpCommandException') | Thrown if the [HashAlgorithms](#P-FluentFTP-FtpClient-HashAlgorithms 'FluentFTP.FtpClient.HashAlgorithms') property is [NONE](#F-FluentFTP-FtpHashAlgorithm-NONE 'FluentFTP.FtpHashAlgorithm.NONE'), 
the remote path does not exist, or the command cannot be executed. |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | Path argument is null |
| [System.NotImplementedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.NotImplementedException 'System.NotImplementedException') | Thrown when an unknown hash algorithm type is returned by the server |

##### Remarks

Supported algorithms, if any, are available in the [HashAlgorithms](#P-FluentFTP-FtpClient-HashAlgorithms 'FluentFTP.FtpClient.HashAlgorithms')
property. You should confirm that it's not equal
to [NONE](#F-FluentFTP-FtpHashAlgorithm-NONE 'FluentFTP.FtpHashAlgorithm.NONE') before calling this method
otherwise the server trigger a [FtpCommandException](#T-FluentFTP-FtpCommandException 'FluentFTP.FtpCommandException')
due to a lack of support for the HASH command. You can
set the algorithm using the [SetHashAlgorithm](#M-FluentFTP-FtpClient-SetHashAlgorithm-FluentFTP-FtpHashAlgorithm- 'FluentFTP.FtpClient.SetHashAlgorithm(FluentFTP.FtpHashAlgorithm)') method and
you can query the server for the current hash algorithm
using the [GetHashAlgorithm](#M-FluentFTP-FtpClient-GetHashAlgorithm 'FluentFTP.FtpClient.GetHashAlgorithm') method.

This feature is experimental and based on the following draft:
http://tools.ietf.org/html/draft-bryan-ftpext-hash-02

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
| options | [FluentFTP.FtpListOption](#T-FluentFTP-FtpListOption 'FluentFTP.FtpListOption') | Options that dictate how a list is performed and what information is gathered. |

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
| options | [FluentFTP.FtpListOption](#T-FluentFTP-FtpListOption 'FluentFTP.FtpListOption') | Options that dictate how the list operation is performed |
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

<a name='M-FluentFTP-FtpClient-GetListingInternal-System-String,FluentFTP-FtpListOption,System-Boolean-'></a>
### GetListingInternal()

Get the records of a file listing and retry if temporary failure.

<a name='M-FluentFTP-FtpClient-GetListingInternalAsync-System-String,FluentFTP-FtpListOption,System-Boolean,System-Threading-CancellationToken-'></a>
### GetListingInternalAsync()

Get the records of a file listing and retry if temporary failure.

<a name='M-FluentFTP-FtpClient-GetListingRecursive-System-String,FluentFTP-FtpListOption-'></a>
### GetListingRecursive(path,options)

Recursive method of GetListing, to recurse through directories on servers that do not natively support recursion.
Automatically called by GetListing where required.
Uses flat recursion instead of head recursion.

##### Returns

An array of FtpListItem objects

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The path of the directory to list |
| options | [FluentFTP.FtpListOption](#T-FluentFTP-FtpListOption 'FluentFTP.FtpListOption') | Options that dictate how a list is performed and what information is gathered. |

<a name='M-FluentFTP-FtpClient-GetListingRecursiveAsync-System-String,FluentFTP-FtpListOption-'></a>
### GetListingRecursiveAsync(path,options)

Recursive method of GetListingAsync, to recurse through directories on servers that do not natively support recursion.
Automatically called by GetListingAsync where required.
Uses flat recursion instead of head recursion.

##### Returns

An array of FtpListItem objects

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The path of the directory to list |
| options | [FluentFTP.FtpListOption](#T-FluentFTP-FtpListOption 'FluentFTP.FtpListOption') | Options that dictate how a list is performed and what information is gathered. |

<a name='M-FluentFTP-FtpClient-GetLocalAddress-System-Net-IPAddress-'></a>
### GetLocalAddress(ip)

Returns the ip address to be sent to the server for the active connection

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ip | [System.Net.IPAddress](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Net.IPAddress 'System.Net.IPAddress') |  |

<a name='M-FluentFTP-FtpClient-GetMD5-System-String-'></a>
### GetMD5(path)

Gets the MD5 hash of the specified file using MD5. This is a non-standard extension
to the protocol and may or may not work. A FtpCommandException will be
thrown if the command fails.

##### Returns

Server response, presumably the MD5 hash.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Full or relative path to remote file |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [FluentFTP.FtpCommandException](#T-FluentFTP-FtpCommandException 'FluentFTP.FtpCommandException') | The command fails |

<a name='M-FluentFTP-FtpClient-GetMD5Async-System-String,System-Threading-CancellationToken-'></a>
### GetMD5Async(path,token)

Gets the MD5 hash of the specified file using MD5 asynchronously. This is a non-standard extension
to the protocol and may or may not work. A FtpCommandException will be
thrown if the command fails.

##### Returns

Server response, presumably the MD5 hash.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Full or relative path to remote file |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [FluentFTP.FtpCommandException](#T-FluentFTP-FtpCommandException 'FluentFTP.FtpCommandException') | The command fails |

<a name='M-FluentFTP-FtpClient-GetModifiedTime-System-String,FluentFTP-FtpDate-'></a>
### GetModifiedTime(path,type)

Gets the modified time of a remote file

##### Returns

The modified time, or [MinValue](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime.MinValue 'System.DateTime.MinValue') if there was a problem

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full path to the file |
| type | [FluentFTP.FtpDate](#T-FluentFTP-FtpDate 'FluentFTP.FtpDate') | Return the date in local timezone or UTC?  Use FtpDate.Original to disable timezone conversion. |

<a name='M-FluentFTP-FtpClient-GetModifiedTimeAsync-System-String,FluentFTP-FtpDate,System-Threading-CancellationToken-'></a>
### GetModifiedTimeAsync(path,type,token)

Gets the modified time of a remote file asynchronously

##### Returns

The modified time, or [MinValue](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime.MinValue 'System.DateTime.MinValue') if there was a problem

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full path to the file |
| type | [FluentFTP.FtpDate](#T-FluentFTP-FtpDate 'FluentFTP.FtpDate') | Return the date in local timezone or UTC?  Use FtpDate.Original to disable timezone conversion. |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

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

<a name='M-FluentFTP-FtpClient-GetObjectInfo-System-String,System-Boolean-'></a>
### GetObjectInfo(path,dateModified)

Returns information about a file system object. Returns null if the server response can't
be parsed or the server returns a failure completion code. The error for a failure
is logged with FtpTrace. No exception is thrown on error because that would negate
the usefulness of this method for checking for the existence of an object.

##### Returns

A FtpListItem object

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The path of the file or folder |
| dateModified | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Get the accurate modified date using another MDTM command |

<a name='M-FluentFTP-FtpClient-GetObjectInfoAsync-System-String,System-Boolean-'></a>
### GetObjectInfoAsync(path,dateModified)

Return information about a remote file system object asynchronously.

##### Returns

A [FtpListItem](#T-FluentFTP-FtpListItem 'FluentFTP.FtpListItem') if the command succeeded, or null if there was a problem.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Path of the item to retrieve information about |
| dateModified | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Get the accurate modified date using another MDTM command |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.InvalidOperationException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.InvalidOperationException 'System.InvalidOperationException') | Thrown if the server does not support this Capability |

##### Remarks

You should check the [Capabilities](#P-FluentFTP-FtpClient-Capabilities 'FluentFTP.FtpClient.Capabilities') property for the [MLSD](#F-FluentFTP-FtpCapability-MLSD 'FluentFTP.FtpCapability.MLSD') 
flag before calling this method. Failing to do so will result in an InvalidOperationException
being thrown when the server does not support machine listings. Returns null if the server response can't
be parsed or the server returns a failure completion code. The error for a failure
is logged with FtpTrace. No exception is thrown on error because that would negate
the usefulness of this method for checking for the existence of an object.

<a name='M-FluentFTP-FtpClient-GetPublicIP'></a>
### GetPublicIP()

Calculate you public internet IP using the ipify service. Returns null if cannot be calculated.

##### Returns

Public IP Address

<a name='M-FluentFTP-FtpClient-GetReply'></a>
### GetReply()

Retrieves a reply from the server. Do not execute this method
unless you are sure that a reply has been sent, i.e., you
executed a command. Doing so will cause the code to hang
indefinitely waiting for a server reply that is never coming.

##### Returns

FtpReply representing the response from the server

<a name='M-FluentFTP-FtpClient-GetReplyAsync-System-Threading-CancellationToken-'></a>
### GetReplyAsync()

Retrieves a reply from the server. Do not execute this method
unless you are sure that a reply has been sent, i.e., you
executed a command. Doing so will cause the code to hang
indefinitely waiting for a server reply that is never coming.

##### Returns

FtpReply representing the response from the server

<a name='M-FluentFTP-FtpClient-GetSubDirectoriesToUpload-System-String,System-String,System-Collections-Generic-List{FluentFTP-Rules-FtpRule},System-Collections-Generic-List{FluentFTP-FtpResult},System-String[]-'></a>
### GetSubDirectoriesToUpload()

Get a list of all the sub directories that need to be created within the main directory

<a name='M-FluentFTP-FtpClient-GetWorkingDirectory'></a>
### GetWorkingDirectory()

Gets the current working directory

##### Returns

The current working directory, ./ if the response couldn't be parsed.

<a name='M-FluentFTP-FtpClient-GetWorkingDirectoryAsync-System-Threading-CancellationToken-'></a>
### GetWorkingDirectoryAsync()

Gets the current working directory asynchronously

##### Returns

The current working directory, ./ if the response couldn't be parsed.

<a name='M-FluentFTP-FtpClient-GetXCRC-System-String-'></a>
### GetXCRC(path)

Get the CRC value of the specified file. This is a non-standard extension of the protocol 
and may throw a FtpCommandException if the server does not support it.

##### Returns

The response from the server, typically the XCRC value. FtpCommandException thrown on error

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The path of the file you'd like the server to compute the CRC value for. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [FluentFTP.FtpCommandException](#T-FluentFTP-FtpCommandException 'FluentFTP.FtpCommandException') | The command fails |

<a name='M-FluentFTP-FtpClient-GetXCRCAsync-System-String,System-Threading-CancellationToken-'></a>
### GetXCRCAsync(path,token)

Gets the CRC hash of the specified file using XCRC asynchronously. This is a non-standard extension
to the protocol and may or may not work. A FtpCommandException will be
thrown if the command fails.

##### Returns

Server response, presumably the CRC hash.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Full or relative path to remote file |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [FluentFTP.FtpCommandException](#T-FluentFTP-FtpCommandException 'FluentFTP.FtpCommandException') | The command fails |

<a name='M-FluentFTP-FtpClient-GetXMD5-System-String-'></a>
### GetXMD5(path)

Gets the MD5 hash of the specified file using XMD5. This is a non-standard extension
to the protocol and may or may not work. A FtpCommandException will be
thrown if the command fails.

##### Returns

Server response, presumably the MD5 hash.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Full or relative path to remote file |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [FluentFTP.FtpCommandException](#T-FluentFTP-FtpCommandException 'FluentFTP.FtpCommandException') | The command fails |

<a name='M-FluentFTP-FtpClient-GetXMD5Async-System-String,System-Threading-CancellationToken-'></a>
### GetXMD5Async(path,token)

Gets the MD5 hash of the specified file using XMD5 asynchronously. This is a non-standard extension
to the protocol and may or may not work. A FtpCommandException will be
thrown if the command fails.

##### Returns

Server response, presumably the MD5 hash.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Full or relative path to remote file |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [FluentFTP.FtpCommandException](#T-FluentFTP-FtpCommandException 'FluentFTP.FtpCommandException') | The command fails |

<a name='M-FluentFTP-FtpClient-GetXSHA1-System-String-'></a>
### GetXSHA1(path)

Gets the SHA-1 hash of the specified file using XSHA1. This is a non-standard extension
to the protocol and may or may not work. A FtpCommandException will be
thrown if the command fails.

##### Returns

Server response, presumably the SHA-1 hash.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Full or relative path to remote file |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [FluentFTP.FtpCommandException](#T-FluentFTP-FtpCommandException 'FluentFTP.FtpCommandException') | The command fails |

<a name='M-FluentFTP-FtpClient-GetXSHA1Async-System-String,System-Threading-CancellationToken-'></a>
### GetXSHA1Async(path,token)

Gets the SHA-1 hash of the specified file using XSHA1 asynchronously. This is a non-standard extension
to the protocol and may or may not work. A FtpCommandException will be
thrown if the command fails.

##### Returns

Server response, presumably the SHA-1 hash.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Full or relative path to remote file |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [FluentFTP.FtpCommandException](#T-FluentFTP-FtpCommandException 'FluentFTP.FtpCommandException') | The command fails |

<a name='M-FluentFTP-FtpClient-GetXSHA256-System-String-'></a>
### GetXSHA256(path)

Gets the SHA-256 hash of the specified file using XSHA256. This is a non-standard extension
to the protocol and may or may not work. A FtpCommandException will be
thrown if the command fails.

##### Returns

Server response, presumably the SHA-256 hash.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Full or relative path to remote file |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [FluentFTP.FtpCommandException](#T-FluentFTP-FtpCommandException 'FluentFTP.FtpCommandException') | The command fails |

<a name='M-FluentFTP-FtpClient-GetXSHA256Async-System-String,System-Threading-CancellationToken-'></a>
### GetXSHA256Async(path,token)

Gets the SHA-256 hash of the specified file using XSHA256 asynchronously. This is a non-standard extension
to the protocol and may or may not work. A FtpCommandException will be
thrown if the command fails.

##### Returns

Server response, presumably the SHA-256 hash.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Full or relative path to remote file |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [FluentFTP.FtpCommandException](#T-FluentFTP-FtpCommandException 'FluentFTP.FtpCommandException') | The command fails |

<a name='M-FluentFTP-FtpClient-GetXSHA512-System-String-'></a>
### GetXSHA512(path)

Gets the SHA-512 hash of the specified file using XSHA512. This is a non-standard extension
to the protocol and may or may not work. A FtpCommandException will be
thrown if the command fails.

##### Returns

Server response, presumably the SHA-512 hash.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Full or relative path to remote file |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [FluentFTP.FtpCommandException](#T-FluentFTP-FtpCommandException 'FluentFTP.FtpCommandException') | The command fails |

<a name='M-FluentFTP-FtpClient-GetXSHA512Async-System-String,System-Threading-CancellationToken-'></a>
### GetXSHA512Async(path,token)

Gets the SHA-512 hash of the specified file using XSHA512 asynchronously. This is a non-standard extension
to the protocol and may or may not work. A FtpCommandException will be
thrown if the command fails.

##### Returns

Server response, presumably the SHA-512 hash.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Full or relative path to remote file |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [FluentFTP.FtpCommandException](#T-FluentFTP-FtpCommandException 'FluentFTP.FtpCommandException') | The command fails |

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

<a name='M-FluentFTP-FtpClient-LogFunc-System-String,System-Object[]-'></a>
### LogFunc(function,args)

Log a function call with relevant arguments

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| function | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The name of the API function |
| args | [System.Object[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object[] 'System.Object[]') | The args passed to the function |

<a name='M-FluentFTP-FtpClient-LogLine-FluentFTP-FtpTraceLevel,System-String-'></a>
### LogLine(eventType,message)

Log a message

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| eventType | [FluentFTP.FtpTraceLevel](#T-FluentFTP-FtpTraceLevel 'FluentFTP.FtpTraceLevel') | The type of tracing event |
| message | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The message to write |

<a name='M-FluentFTP-FtpClient-LogStatus-FluentFTP-FtpTraceLevel,System-String-'></a>
### LogStatus(eventType,message)

Log a message, adding an automatic prefix to the message based on the \`eventType\`

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| eventType | [FluentFTP.FtpTraceLevel](#T-FluentFTP-FtpTraceLevel 'FluentFTP.FtpTraceLevel') | The type of tracing event |
| message | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The message to write |

<a name='M-FluentFTP-FtpClient-MoveDirectory-System-String,System-String,FluentFTP-FtpRemoteExists-'></a>
### MoveDirectory(path,dest,existsMode)

Moves a directory on the remote file system from one directory to another.
Always checks if the source directory exists. Checks if the dest directory exists based on the \`existsMode\` parameter.
Only throws exceptions for critical errors.

##### Returns

Whether the directory was moved

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the object |
| dest | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The new full or relative path including the new name of the object |
| existsMode | [FluentFTP.FtpRemoteExists](#T-FluentFTP-FtpRemoteExists 'FluentFTP.FtpRemoteExists') | Should we check if the dest directory exists? And if it does should we overwrite/skip the operation? |

<a name='M-FluentFTP-FtpClient-MoveDirectoryAsync-System-String,System-String,FluentFTP-FtpRemoteExists,System-Threading-CancellationToken-'></a>
### MoveDirectoryAsync(path,dest,existsMode,token)

Moves a directory asynchronously on the remote file system from one directory to another.
Always checks if the source directory exists. Checks if the dest directory exists based on the \`existsMode\` parameter.
Only throws exceptions for critical errors.

##### Returns

Whether the directory was moved

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the object |
| dest | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The new full or relative path including the new name of the object |
| existsMode | [FluentFTP.FtpRemoteExists](#T-FluentFTP-FtpRemoteExists 'FluentFTP.FtpRemoteExists') | Should we check if the dest directory exists? And if it does should we overwrite/skip the operation? |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

<a name='M-FluentFTP-FtpClient-MoveFile-System-String,System-String,FluentFTP-FtpRemoteExists-'></a>
### MoveFile(path,dest,existsMode)

Moves a file on the remote file system from one directory to another.
Always checks if the source file exists. Checks if the dest file exists based on the \`existsMode\` parameter.
Only throws exceptions for critical errors.

##### Returns

Whether the file was moved

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the object |
| dest | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The new full or relative path including the new name of the object |
| existsMode | [FluentFTP.FtpRemoteExists](#T-FluentFTP-FtpRemoteExists 'FluentFTP.FtpRemoteExists') | Should we check if the dest file exists? And if it does should we overwrite/skip the operation? |

<a name='M-FluentFTP-FtpClient-MoveFileAsync-System-String,System-String,FluentFTP-FtpRemoteExists,System-Threading-CancellationToken-'></a>
### MoveFileAsync(path,dest,existsMode,token)

Moves a file asynchronously on the remote file system from one directory to another.
Always checks if the source file exists. Checks if the dest file exists based on the \`existsMode\` parameter.
Only throws exceptions for critical errors.

##### Returns

Whether the file was moved

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the object |
| dest | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The new full or relative path including the new name of the object |
| existsMode | [FluentFTP.FtpRemoteExists](#T-FluentFTP-FtpRemoteExists 'FluentFTP.FtpRemoteExists') | Should we check if the dest file exists? And if it does should we overwrite/skip the operation? |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

<a name='M-FluentFTP-FtpClient-Noop'></a>
### Noop()

Sends the NOOP command according to [NoopInterval](#P-FluentFTP-FtpClient-NoopInterval 'FluentFTP.FtpClient.NoopInterval') (effectively a no-op if 0).
Please call [GetReply](#M-FluentFTP-FtpClient-GetReply 'FluentFTP.FtpClient.GetReply') as needed to read the "OK" command sent by the server and prevent stale data on the socket.
Note that response is not guaranteed by all FTP servers when sent during file transfers.

##### Returns

true if NOOP command was sent

<a name='M-FluentFTP-FtpClient-NoopAsync-System-Threading-CancellationToken-'></a>
### NoopAsync(token)

Sends the NOOP command according to [NoopInterval](#P-FluentFTP-FtpClient-NoopInterval 'FluentFTP.FtpClient.NoopInterval') (effectively a no-op if 0).
Please call [GetReplyAsync](#M-FluentFTP-FtpClient-GetReplyAsync-System-Threading-CancellationToken- 'FluentFTP.FtpClient.GetReplyAsync(System.Threading.CancellationToken)') as needed to read the "OK" command sent by the server and prevent stale data on the socket.
Note that response is not guaranteed by all FTP servers when sent during file transfers.

##### Returns

true if NOOP command was sent

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') |  |

<a name='M-FluentFTP-FtpClient-OnValidateCertficate-FluentFTP-FtpSslValidationEventArgs-'></a>
### OnValidateCertficate(e)

Fires the SSL validation event

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| e | [FluentFTP.FtpSslValidationEventArgs](#T-FluentFTP-FtpSslValidationEventArgs 'FluentFTP.FtpSslValidationEventArgs') | Event Args |

<a name='M-FluentFTP-FtpClient-OpenActiveDataStream-FluentFTP-FtpDataConnectionType,System-String,System-Int64-'></a>
### OpenActiveDataStream(type,command,restart)

Opens the specified type of active data stream

##### Returns

A data stream ready to be used

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| type | [FluentFTP.FtpDataConnectionType](#T-FluentFTP-FtpDataConnectionType 'FluentFTP.FtpDataConnectionType') | Type of passive data stream to open |
| command | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The command to execute that requires a data stream |
| restart | [System.Int64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int64 'System.Int64') | Restart location in bytes for file transfer |

<a name='M-FluentFTP-FtpClient-OpenActiveDataStreamAsync-FluentFTP-FtpDataConnectionType,System-String,System-Int64,System-Threading-CancellationToken-'></a>
### OpenActiveDataStreamAsync(type,command,restart,token)

Opens the specified type of active data stream

##### Returns

A data stream ready to be used

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| type | [FluentFTP.FtpDataConnectionType](#T-FluentFTP-FtpDataConnectionType 'FluentFTP.FtpDataConnectionType') | Type of passive data stream to open |
| command | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The command to execute that requires a data stream |
| restart | [System.Int64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int64 'System.Int64') | Restart location in bytes for file transfer |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

<a name='M-FluentFTP-FtpClient-OpenAppend-System-String-'></a>
### OpenAppend(path)

Opens the specified file for appending. Please call GetReply() after you have successfully transfered the file to read the "OK" command sent by the server and prevent stale data on the socket.

##### Returns

A stream for writing to the file on the server

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the file to be opened |

<a name='M-FluentFTP-FtpClient-OpenAppend-System-String,FluentFTP-FtpDataType-'></a>
### OpenAppend(path,type)

Opens the specified file for appending. Please call GetReply() after you have successfully transfered the file to read the "OK" command sent by the server and prevent stale data on the socket.

##### Returns

A stream for writing to the file on the server

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the file to be opened |
| type | [FluentFTP.FtpDataType](#T-FluentFTP-FtpDataType 'FluentFTP.FtpDataType') | ASCII/Binary |

<a name='M-FluentFTP-FtpClient-OpenAppend-System-String,FluentFTP-FtpDataType,System-Boolean-'></a>
### OpenAppend(path,type,checkIfFileExists)

Opens the specified file for appending. Please call GetReply() after you have successfully transfered the file to read the "OK" command sent by the server and prevent stale data on the socket.

##### Returns

A stream for writing to the file on the server

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the file to be opened |
| type | [FluentFTP.FtpDataType](#T-FluentFTP-FtpDataType 'FluentFTP.FtpDataType') | ASCII/Binary |
| checkIfFileExists | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Only set this to false if you are SURE that the file does not exist. If true, it reads the file size and saves it into the stream length. |

<a name='M-FluentFTP-FtpClient-OpenAppendAsync-System-String,FluentFTP-FtpDataType,System-Boolean,System-Threading-CancellationToken-'></a>
### OpenAppendAsync(path,type,checkIfFileExists,token)

Opens the specified file to be appended asynchronously

##### Returns

A stream for writing to the file on the server

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Full or relative path of the file |
| type | [FluentFTP.FtpDataType](#T-FluentFTP-FtpDataType 'FluentFTP.FtpDataType') | ASCII/Binary |
| checkIfFileExists | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Only set this to false if you are SURE that the file does not exist. If true, it reads the file size and saves it into the stream length. |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

<a name='M-FluentFTP-FtpClient-OpenAppendAsync-System-String,FluentFTP-FtpDataType,System-Threading-CancellationToken-'></a>
### OpenAppendAsync(path,type,token)

Opens the specified file to be appended asynchronously

##### Returns

A stream for writing to the file on the server

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Full or relative path of the file |
| type | [FluentFTP.FtpDataType](#T-FluentFTP-FtpDataType 'FluentFTP.FtpDataType') | ASCII/Binary |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

<a name='M-FluentFTP-FtpClient-OpenAppendAsync-System-String,System-Threading-CancellationToken-'></a>
### OpenAppendAsync(path,token)

Opens the specified file to be appended asynchronously

##### Returns

A stream for writing to the file on the server

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Full or relative path of the file |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

<a name='M-FluentFTP-FtpClient-OpenDataStream-System-String,System-Int64-'></a>
### OpenDataStream(command,restart)

Opens a data stream.

##### Returns

The data stream.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| command | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The command to execute that requires a data stream |
| restart | [System.Int64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int64 'System.Int64') | Restart location in bytes for file transfer |

<a name='M-FluentFTP-FtpClient-OpenDataStreamAsync-System-String,System-Int64,System-Threading-CancellationToken-'></a>
### OpenDataStreamAsync(command,restart,token)

Opens a data stream.

##### Returns

The data stream.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| command | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The command to execute that requires a data stream |
| restart | [System.Int64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int64 'System.Int64') | Restart location in bytes for file transfer |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

<a name='M-FluentFTP-FtpClient-OpenPassiveDataStream-FluentFTP-FtpDataConnectionType,System-String,System-Int64-'></a>
### OpenPassiveDataStream(type,command,restart)

Opens the specified type of passive data stream

##### Returns

A data stream ready to be used

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| type | [FluentFTP.FtpDataConnectionType](#T-FluentFTP-FtpDataConnectionType 'FluentFTP.FtpDataConnectionType') | Type of passive data stream to open |
| command | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The command to execute that requires a data stream |
| restart | [System.Int64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int64 'System.Int64') | Restart location in bytes for file transfer |

<a name='M-FluentFTP-FtpClient-OpenPassiveDataStreamAsync-FluentFTP-FtpDataConnectionType,System-String,System-Int64,System-Threading-CancellationToken-'></a>
### OpenPassiveDataStreamAsync(type,command,restart)

Opens the specified type of passive data stream

##### Returns

A data stream ready to be used

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| type | [FluentFTP.FtpDataConnectionType](#T-FluentFTP-FtpDataConnectionType 'FluentFTP.FtpDataConnectionType') | Type of passive data stream to open |
| command | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The command to execute that requires a data stream |
| restart | [System.Int64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int64 'System.Int64') | Restart location in bytes for file transfer |

<a name='M-FluentFTP-FtpClient-OpenRead-System-String-'></a>
### OpenRead(path)

Opens the specified file for reading

##### Returns

A stream for reading the file on the server

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path of the file |

<a name='M-FluentFTP-FtpClient-OpenRead-System-String,FluentFTP-FtpDataType-'></a>
### OpenRead(path,type)

Opens the specified file for reading

##### Returns

A stream for reading the file on the server

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path of the file |
| type | [FluentFTP.FtpDataType](#T-FluentFTP-FtpDataType 'FluentFTP.FtpDataType') | ASCII/Binary |

<a name='M-FluentFTP-FtpClient-OpenRead-System-String,FluentFTP-FtpDataType,System-Boolean-'></a>
### OpenRead(path,type,checkIfFileExists)

Opens the specified file for reading

##### Returns

A stream for reading the file on the server

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path of the file |
| type | [FluentFTP.FtpDataType](#T-FluentFTP-FtpDataType 'FluentFTP.FtpDataType') | ASCII/Binary |
| checkIfFileExists | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Only set this to false if you are SURE that the file does not exist. If true, it reads the file size and saves it into the stream length. |

<a name='M-FluentFTP-FtpClient-OpenRead-System-String,FluentFTP-FtpDataType,System-Int64-'></a>
### OpenRead(path,type,restart)

Opens the specified file for reading

##### Returns

A stream for reading the file on the server

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path of the file |
| type | [FluentFTP.FtpDataType](#T-FluentFTP-FtpDataType 'FluentFTP.FtpDataType') | ASCII/Binary |
| restart | [System.Int64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int64 'System.Int64') | Resume location |

<a name='M-FluentFTP-FtpClient-OpenRead-System-String,System-Int64-'></a>
### OpenRead(path,restart)

Opens the specified file for reading

##### Returns

A stream for reading the file on the server

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path of the file |
| restart | [System.Int64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int64 'System.Int64') | Resume location |

<a name='M-FluentFTP-FtpClient-OpenRead-System-String,System-Int64,System-Boolean-'></a>
### OpenRead(path,restart,checkIfFileExists)

Opens the specified file for reading

##### Returns

A stream for reading the file on the server

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path of the file |
| restart | [System.Int64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int64 'System.Int64') | Resume location |
| checkIfFileExists | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Only set this to false if you are SURE that the file does not exist. If true, it reads the file size and saves it into the stream length. |

<a name='M-FluentFTP-FtpClient-OpenRead-System-String,FluentFTP-FtpDataType,System-Int64,System-Boolean-'></a>
### OpenRead(path,type,restart,checkIfFileExists)

Opens the specified file for reading

##### Returns

A stream for reading the file on the server

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path of the file |
| type | [FluentFTP.FtpDataType](#T-FluentFTP-FtpDataType 'FluentFTP.FtpDataType') | ASCII/Binary |
| restart | [System.Int64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int64 'System.Int64') | Resume location |
| checkIfFileExists | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Only set this to false if you are SURE that the file does not exist. If true, it reads the file size and saves it into the stream length. |

<a name='M-FluentFTP-FtpClient-OpenReadAsync-System-String,FluentFTP-FtpDataType,System-Int64,System-Boolean,System-Threading-CancellationToken-'></a>
### OpenReadAsync(path,type,restart,checkIfFileExists,token)

Opens the specified file for reading asynchronously

##### Returns

A stream for reading the file on the server

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path of the file |
| type | [FluentFTP.FtpDataType](#T-FluentFTP-FtpDataType 'FluentFTP.FtpDataType') | ASCII/Binary |
| restart | [System.Int64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int64 'System.Int64') | Resume location |
| checkIfFileExists | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Only set this to false if you are SURE that the file does not exist. If true, it reads the file size and saves it into the stream length. |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

<a name='M-FluentFTP-FtpClient-OpenReadAsync-System-String,FluentFTP-FtpDataType,System-Int64,System-Threading-CancellationToken-'></a>
### OpenReadAsync(path,type,restart,token)

Opens the specified file for reading asynchronously

##### Returns

A readable stream of the remote file

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path of the file |
| type | [FluentFTP.FtpDataType](#T-FluentFTP-FtpDataType 'FluentFTP.FtpDataType') | ASCII/Binary |
| restart | [System.Int64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int64 'System.Int64') | Resume location |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

<a name='M-FluentFTP-FtpClient-OpenReadAsync-System-String,FluentFTP-FtpDataType,System-Threading-CancellationToken-'></a>
### OpenReadAsync(path,type,token)

Opens the specified file for reading asynchronously

##### Returns

A readable stream of the remote file

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path of the file |
| type | [FluentFTP.FtpDataType](#T-FluentFTP-FtpDataType 'FluentFTP.FtpDataType') | ASCII/Binary |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

<a name='M-FluentFTP-FtpClient-OpenReadAsync-System-String,System-Int64,System-Threading-CancellationToken-'></a>
### OpenReadAsync(path,restart,token)

Opens the specified file for reading asynchronously

##### Returns

A readable stream of the remote file

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path of the file |
| restart | [System.Int64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int64 'System.Int64') | Resume location |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

<a name='M-FluentFTP-FtpClient-OpenReadAsync-System-String,System-Threading-CancellationToken-'></a>
### OpenReadAsync(path,token,token)

Opens the specified file for reading asynchronously

##### Returns

A readable stream of the remote file

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path of the file |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

<a name='M-FluentFTP-FtpClient-OpenWrite-System-String-'></a>
### OpenWrite(path)

Opens the specified file for writing. Please call GetReply() after you have successfully transfered the file to read the "OK" command sent by the server and prevent stale data on the socket.

##### Returns

A stream for writing to the file on the server

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Full or relative path of the file |

<a name='M-FluentFTP-FtpClient-OpenWrite-System-String,FluentFTP-FtpDataType-'></a>
### OpenWrite(path,type)

Opens the specified file for writing. Please call GetReply() after you have successfully transfered the file to read the "OK" command sent by the server and prevent stale data on the socket.

##### Returns

A stream for writing to the file on the server

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Full or relative path of the file |
| type | [FluentFTP.FtpDataType](#T-FluentFTP-FtpDataType 'FluentFTP.FtpDataType') | ASCII/Binary |

<a name='M-FluentFTP-FtpClient-OpenWrite-System-String,FluentFTP-FtpDataType,System-Boolean-'></a>
### OpenWrite(path,type,checkIfFileExists)

Opens the specified file for writing. Please call GetReply() after you have successfully transfered the file to read the "OK" command sent by the server and prevent stale data on the socket.

##### Returns

A stream for writing to the file on the server

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Full or relative path of the file |
| type | [FluentFTP.FtpDataType](#T-FluentFTP-FtpDataType 'FluentFTP.FtpDataType') | ASCII/Binary |
| checkIfFileExists | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Only set this to false if you are SURE that the file does not exist. If true, it reads the file size and saves it into the stream length. |

<a name='M-FluentFTP-FtpClient-OpenWriteAsync-System-String,FluentFTP-FtpDataType,System-Boolean,System-Threading-CancellationToken-'></a>
### OpenWriteAsync(path,type,checkIfFileExists,token)

Opens the specified file for writing. Please call GetReply() after you have successfully transfered the file to read the "OK" command sent by the server and prevent stale data on the socket.

##### Returns

A stream for writing to the file on the server

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Full or relative path of the file |
| type | [FluentFTP.FtpDataType](#T-FluentFTP-FtpDataType 'FluentFTP.FtpDataType') | ASCII/Binary |
| checkIfFileExists | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Only set this to false if you are SURE that the file does not exist. If true, it reads the file size and saves it into the stream length. |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

<a name='M-FluentFTP-FtpClient-OpenWriteAsync-System-String,FluentFTP-FtpDataType,System-Threading-CancellationToken-'></a>
### OpenWriteAsync(path,type,token)

Opens the specified file for writing. Please call GetReply() after you have successfully transfered the file to read the "OK" command sent by the server and prevent stale data on the socket. asynchronously

##### Returns

A stream for writing to the file on the server

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Full or relative path of the file |
| type | [FluentFTP.FtpDataType](#T-FluentFTP-FtpDataType 'FluentFTP.FtpDataType') | ASCII/Binary |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

<a name='M-FluentFTP-FtpClient-OpenWriteAsync-System-String,System-Threading-CancellationToken-'></a>
### OpenWriteAsync(path,token,token)

Opens the specified file for writing. Please call GetReply() after you have successfully transfered the file to read the "OK" command sent by the server and prevent stale data on the socket. asynchronously

##### Returns

A stream for writing to the file on the server

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Full or relative path of the file |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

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

<a name='M-FluentFTP-FtpClient-Rename-System-String,System-String-'></a>
### Rename(path,dest)

Renames an object on the remote file system.
Low level method that should NOT be used in most cases. Prefer MoveFile() and MoveDirectory().
Throws exceptions if the file does not exist, or if the destination file already exists.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the object |
| dest | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The new full or relative path including the new name of the object |

<a name='M-FluentFTP-FtpClient-RenameAsync-System-String,System-String,System-Threading-CancellationToken-'></a>
### RenameAsync(path,dest,token)

Renames an object on the remote file system asynchronously.
Low level method that should NOT be used in most cases. Prefer MoveFile() and MoveDirectory().
Throws exceptions if the file does not exist, or if the destination file already exists.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the object |
| dest | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The new full or relative path including the new name of the object |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

<a name='M-FluentFTP-FtpClient-ReportProgress-System-IProgress{FluentFTP-FtpProgress},System-Int64,System-Int64,System-Int64,System-TimeSpan-'></a>
### ReportProgress()

Sends progress to the user, either a value between 0-100 indicating percentage complete, or -1 for indeterminate.

<a name='M-FluentFTP-FtpClient-ReportProgress-System-Action{FluentFTP-FtpProgress},System-Int64,System-Int64,System-Int64,System-TimeSpan-'></a>
### ReportProgress()

Sends progress to the user, either a value between 0-100 indicating percentage complete, or -1 for indeterminate.

<a name='M-FluentFTP-FtpClient-ResetStateFlags'></a>
### ResetStateFlags()

These flags must be reset every time we connect, to allow for users to connect to
different FTP servers with the same client object.

<a name='M-FluentFTP-FtpClient-SetDataType-FluentFTP-FtpDataType-'></a>
### SetDataType(type)

Sets the data type of information sent over the data stream

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| type | [FluentFTP.FtpDataType](#T-FluentFTP-FtpDataType 'FluentFTP.FtpDataType') | ASCII/Binary |

<a name='M-FluentFTP-FtpClient-SetDataTypeAsync-FluentFTP-FtpDataType,System-Threading-CancellationToken-'></a>
### SetDataTypeAsync(type,token)

Sets the data type of information sent over the data stream asynchronously

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| type | [FluentFTP.FtpDataType](#T-FluentFTP-FtpDataType 'FluentFTP.FtpDataType') | ASCII/Binary |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

<a name='M-FluentFTP-FtpClient-SetDataTypeNoLock-FluentFTP-FtpDataType-'></a>
### SetDataTypeNoLock(type)

Internal method that handles actually setting the data type.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| type | [FluentFTP.FtpDataType](#T-FluentFTP-FtpDataType 'FluentFTP.FtpDataType') | ASCII/Binary. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [FluentFTP.FtpCommandException](#T-FluentFTP-FtpCommandException 'FluentFTP.FtpCommandException') | Thrown when a FTP Command error condition occurs. |
| [FluentFTP.FtpException](#T-FluentFTP-FtpException 'FluentFTP.FtpException') | Thrown when a FTP error condition occurs. |

##### Remarks

This method doesn't do any locking to prevent recursive lock scenarios.  Callers must do their own locking.

<a name='M-FluentFTP-FtpClient-SetDataTypeNoLockAsync-FluentFTP-FtpDataType,System-Threading-CancellationToken-'></a>
### SetDataTypeNoLockAsync(type,token)

Sets the data type of information sent over the data stream asynchronously

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| type | [FluentFTP.FtpDataType](#T-FluentFTP-FtpDataType 'FluentFTP.FtpDataType') | ASCII/Binary |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

<a name='M-FluentFTP-FtpClient-SetFilePermissions-System-String,System-Int32-'></a>
### SetFilePermissions(path,permissions)

Modify the permissions of the given file/folder.
Only works on *NIX systems, and not on Windows/IIS servers.
Only works if the FTP server supports the SITE CHMOD command
(requires the CHMOD extension to be installed and enabled).
Throws FtpCommandException if there is an issue.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the item |
| permissions | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The permissions in CHMOD format |

<a name='M-FluentFTP-FtpClient-SetFilePermissions-System-String,FluentFTP-FtpPermission,FluentFTP-FtpPermission,FluentFTP-FtpPermission-'></a>
### SetFilePermissions(path,owner,group,other)

Modify the permissions of the given file/folder.
Only works on *NIX systems, and not on Windows/IIS servers.
Only works if the FTP server supports the SITE CHMOD command
(requires the CHMOD extension to be installed and enabled).
Throws FtpCommandException if there is an issue.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the item |
| owner | [FluentFTP.FtpPermission](#T-FluentFTP-FtpPermission 'FluentFTP.FtpPermission') | The owner permissions |
| group | [FluentFTP.FtpPermission](#T-FluentFTP-FtpPermission 'FluentFTP.FtpPermission') | The group permissions |
| other | [FluentFTP.FtpPermission](#T-FluentFTP-FtpPermission 'FluentFTP.FtpPermission') | The other permissions |

<a name='M-FluentFTP-FtpClient-SetFilePermissionsAsync-System-String,System-Int32,System-Threading-CancellationToken-'></a>
### SetFilePermissionsAsync(path,permissions,token)

Modify the permissions of the given file/folder.
Only works on *NIX systems, and not on Windows/IIS servers.
Only works if the FTP server supports the SITE CHMOD command
(requires the CHMOD extension to be installed and enabled).
Throws FtpCommandException if there is an issue.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the item |
| permissions | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The permissions in CHMOD format |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

<a name='M-FluentFTP-FtpClient-SetFilePermissionsAsync-System-String,FluentFTP-FtpPermission,FluentFTP-FtpPermission,FluentFTP-FtpPermission,System-Threading-CancellationToken-'></a>
### SetFilePermissionsAsync(path,owner,group,other,token)

Modify the permissions of the given file/folder.
Only works on *NIX systems, and not on Windows/IIS servers.
Only works if the FTP server supports the SITE CHMOD command
(requires the CHMOD extension to be installed and enabled).
Throws FtpCommandException if there is an issue.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the item |
| owner | [FluentFTP.FtpPermission](#T-FluentFTP-FtpPermission 'FluentFTP.FtpPermission') | The owner permissions |
| group | [FluentFTP.FtpPermission](#T-FluentFTP-FtpPermission 'FluentFTP.FtpPermission') | The group permissions |
| other | [FluentFTP.FtpPermission](#T-FluentFTP-FtpPermission 'FluentFTP.FtpPermission') | The other permissions |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

<a name='M-FluentFTP-FtpClient-SetHashAlgorithm-FluentFTP-FtpHashAlgorithm-'></a>
### SetHashAlgorithm(type)

Sets the hash algorithm on the server to use for the HASH command.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| type | [FluentFTP.FtpHashAlgorithm](#T-FluentFTP-FtpHashAlgorithm 'FluentFTP.FtpHashAlgorithm') | Hash Algorithm |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.NotImplementedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.NotImplementedException 'System.NotImplementedException') | Thrown if the selected algorithm is not available on the server |

##### Remarks

If you specify an algorithm not listed in [HashAlgorithms](#P-FluentFTP-FtpClient-HashAlgorithms 'FluentFTP.FtpClient.HashAlgorithms')
a [NotImplementedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.NotImplementedException 'System.NotImplementedException') will be thrown
so be sure to query that list of Flags before
selecting a hash algorithm. Support for the
HASH command is experimental. Please see
the following link for more details:
http://tools.ietf.org/html/draft-bryan-ftpext-hash-02

<a name='M-FluentFTP-FtpClient-SetHashAlgorithmAsync-FluentFTP-FtpHashAlgorithm-'></a>
### SetHashAlgorithmAsync(type)

Sets the hash algorithm on the server to be used with the HASH command asynchronously.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| type | [FluentFTP.FtpHashAlgorithm](#T-FluentFTP-FtpHashAlgorithm 'FluentFTP.FtpHashAlgorithm') | Hash algorithm to use |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.NotImplementedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.NotImplementedException 'System.NotImplementedException') | Thrown if the selected algorithm is not available on the server |

<a name='M-FluentFTP-FtpClient-SetModifiedTime-System-String,System-DateTime,FluentFTP-FtpDate-'></a>
### SetModifiedTime(path,date,type)

Changes the modified time of a remote file

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full path to the file |
| date | [System.DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') | The new modified date/time value |
| type | [FluentFTP.FtpDate](#T-FluentFTP-FtpDate 'FluentFTP.FtpDate') | Is the date provided in local timezone or UTC? Use FtpDate.Original to disable timezone conversion. |

<a name='M-FluentFTP-FtpClient-SetModifiedTimeAsync-System-String,System-DateTime,FluentFTP-FtpDate,System-Threading-CancellationToken-'></a>
### SetModifiedTimeAsync(path,date,type,token)

Gets the modified time of a remote file asynchronously

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full path to the file |
| date | [System.DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') | The new modified date/time value |
| type | [FluentFTP.FtpDate](#T-FluentFTP-FtpDate 'FluentFTP.FtpDate') | Is the date provided in local timezone or UTC? Use FtpDate.Original to disable timezone conversion. |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

<a name='M-FluentFTP-FtpClient-SetWorkingDirectory-System-String-'></a>
### SetWorkingDirectory(path)

Sets the work directory on the server

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The path of the directory to change to |

<a name='M-FluentFTP-FtpClient-SetWorkingDirectoryAsync-System-String,System-Threading-CancellationToken-'></a>
### SetWorkingDirectoryAsync(path,token)

Sets the working directory on the server asynchronously

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The directory to change to |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

<a name='M-FluentFTP-FtpClient-StartListeningOnPort-FluentFTP-FtpDataStream-'></a>
### StartListeningOnPort(stream)

Open a local port on the given ActivePort or a random port.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| stream | [FluentFTP.FtpDataStream](#T-FluentFTP-FtpDataStream 'FluentFTP.FtpDataStream') |  |

<a name='M-FluentFTP-FtpClient-Upload-System-IO-Stream,System-String,FluentFTP-FtpRemoteExists,System-Boolean,System-Action{FluentFTP-FtpProgress}-'></a>
### Upload(fileStream,remotePath,existsMode,createRemoteDir,progress)

Uploads the specified stream as a file onto the server.
High-level API that takes care of various edge cases internally.
Supports very large files since it uploads data in chunks.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| fileStream | [System.IO.Stream](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.Stream 'System.IO.Stream') | The full data of the file, as a stream |
| remotePath | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the file on the server |
| existsMode | [FluentFTP.FtpRemoteExists](#T-FluentFTP-FtpRemoteExists 'FluentFTP.FtpRemoteExists') | What to do if the file already exists? Skip, overwrite or append? Set this to [NoCheck](#F-FluentFTP-FtpRemoteExists-NoCheck 'FluentFTP.FtpRemoteExists.NoCheck') for fastest performance
but only if you are SURE that the files do not exist on the server. |
| createRemoteDir | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Create the remote directory if it does not exist. Slows down upload due to additional checks required. |
| progress | [System.Action{FluentFTP.FtpProgress}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Action 'System.Action{FluentFTP.FtpProgress}') | Provide a callback to track upload progress. |

<a name='M-FluentFTP-FtpClient-Upload-System-Byte[],System-String,FluentFTP-FtpRemoteExists,System-Boolean,System-Action{FluentFTP-FtpProgress}-'></a>
### Upload(fileData,remotePath,existsMode,createRemoteDir,progress)

Uploads the specified byte array as a file onto the server.
High-level API that takes care of various edge cases internally.
Supports very large files since it uploads data in chunks.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| fileData | [System.Byte[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte[] 'System.Byte[]') | The full data of the file, as a byte array |
| remotePath | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the file on the server |
| existsMode | [FluentFTP.FtpRemoteExists](#T-FluentFTP-FtpRemoteExists 'FluentFTP.FtpRemoteExists') | What to do if the file already exists? Skip, overwrite or append? Set this to [NoCheck](#F-FluentFTP-FtpRemoteExists-NoCheck 'FluentFTP.FtpRemoteExists.NoCheck') for fastest performance 
but only if you are SURE that the files do not exist on the server. |
| createRemoteDir | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Create the remote directory if it does not exist. Slows down upload due to additional checks required. |
| progress | [System.Action{FluentFTP.FtpProgress}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Action 'System.Action{FluentFTP.FtpProgress}') | Provide a callback to track upload progress. |

<a name='M-FluentFTP-FtpClient-UploadAsync-System-IO-Stream,System-String,FluentFTP-FtpRemoteExists,System-Boolean,System-IProgress{FluentFTP-FtpProgress},System-Threading-CancellationToken-'></a>
### UploadAsync(fileStream,remotePath,existsMode,createRemoteDir,token,progress)

Uploads the specified stream as a file onto the server asynchronously.
High-level API that takes care of various edge cases internally.
Supports very large files since it uploads data in chunks.

##### Returns

If true then the file was uploaded, false otherwise.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| fileStream | [System.IO.Stream](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.Stream 'System.IO.Stream') | The full data of the file, as a stream |
| remotePath | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the file on the server |
| existsMode | [FluentFTP.FtpRemoteExists](#T-FluentFTP-FtpRemoteExists 'FluentFTP.FtpRemoteExists') | What to do if the file already exists? Skip, overwrite or append? Set this to [NoCheck](#F-FluentFTP-FtpRemoteExists-NoCheck 'FluentFTP.FtpRemoteExists.NoCheck') for fastest performance,
 but only if you are SURE that the files do not exist on the server. |
| createRemoteDir | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Create the remote directory if it does not exist. Slows down upload due to additional checks required. |
| token | [System.IProgress{FluentFTP.FtpProgress}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IProgress 'System.IProgress{FluentFTP.FtpProgress}') | The token that can be used to cancel the entire process. |
| progress | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Provide an implementation of IProgress to track upload progress. |

<a name='M-FluentFTP-FtpClient-UploadAsync-System-Byte[],System-String,FluentFTP-FtpRemoteExists,System-Boolean,System-IProgress{FluentFTP-FtpProgress},System-Threading-CancellationToken-'></a>
### UploadAsync(fileData,remotePath,existsMode,createRemoteDir,token,progress)

Uploads the specified byte array as a file onto the server asynchronously.
High-level API that takes care of various edge cases internally.
Supports very large files since it uploads data in chunks.

##### Returns

If true then the file was uploaded, false otherwise.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| fileData | [System.Byte[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte[] 'System.Byte[]') | The full data of the file, as a byte array |
| remotePath | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the file on the server |
| existsMode | [FluentFTP.FtpRemoteExists](#T-FluentFTP-FtpRemoteExists 'FluentFTP.FtpRemoteExists') | What to do if the file already exists? Skip, overwrite or append? Set this to [NoCheck](#F-FluentFTP-FtpRemoteExists-NoCheck 'FluentFTP.FtpRemoteExists.NoCheck') for fastest performance,
 but only if you are SURE that the files do not exist on the server. |
| createRemoteDir | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Create the remote directory if it does not exist. Slows down upload due to additional checks required. |
| token | [System.IProgress{FluentFTP.FtpProgress}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IProgress 'System.IProgress{FluentFTP.FtpProgress}') | The token that can be used to cancel the entire process. |
| progress | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Provide an implementation of IProgress to track upload progress. |

<a name='M-FluentFTP-FtpClient-UploadDirectory-System-String,System-String,FluentFTP-FtpFolderSyncMode,FluentFTP-FtpRemoteExists,FluentFTP-FtpVerify,System-Collections-Generic-List{FluentFTP-Rules-FtpRule},System-Action{FluentFTP-FtpProgress}-'></a>
### UploadDirectory(localFolder,remoteFolder,mode,existsMode,verifyOptions,rules,progress)

Uploads the specified directory onto the server.
In Mirror mode, we will upload missing files, and delete any extra files from the server that are not present on disk. This is very useful when publishing an exact copy of a local folder onto an FTP server.
In Update mode, we will only upload missing files and preserve any extra files on the server. This is useful when you want to simply upload missing files to a server.
Only uploads the files and folders matching all the rules provided, if any.
All exceptions during uploading are caught, and the exception is stored in the related FtpResult object.

##### Returns

Returns a listing of all the remote files, indicating if they were downloaded, skipped or overwritten.
Returns a blank list if nothing was transfered. Never returns null.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| localFolder | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full path of the local folder on disk that you want to upload. If it does not exist, an empty result list is returned. |
| remoteFolder | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full path of the remote FTP folder to upload into. It is created if it does not exist. |
| mode | [FluentFTP.FtpFolderSyncMode](#T-FluentFTP-FtpFolderSyncMode 'FluentFTP.FtpFolderSyncMode') | Mirror or Update mode, as explained above |
| existsMode | [FluentFTP.FtpRemoteExists](#T-FluentFTP-FtpRemoteExists 'FluentFTP.FtpRemoteExists') | If the file exists on disk, should we skip it, resume the upload or restart the upload? |
| verifyOptions | [FluentFTP.FtpVerify](#T-FluentFTP-FtpVerify 'FluentFTP.FtpVerify') | Sets if checksum verification is required for a successful upload and what to do if it fails verification (See Remarks) |
| rules | [System.Collections.Generic.List{FluentFTP.Rules.FtpRule}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.List 'System.Collections.Generic.List{FluentFTP.Rules.FtpRule}') | Only files and folders that pass all these rules are downloaded, and the files that don't pass are skipped. In the Mirror mode, the files that fail the rules are also deleted from the local folder. |
| progress | [System.Action{FluentFTP.FtpProgress}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Action 'System.Action{FluentFTP.FtpProgress}') | Provide a callback to track upload progress. |

##### Remarks

If verification is enabled (All options other than [None](#F-FluentFTP-FtpVerify-None 'FluentFTP.FtpVerify.None')) the hash will be checked against the server.  If the server does not support
any hash algorithm, then verification is ignored.  If only [OnlyChecksum](#F-FluentFTP-FtpVerify-OnlyChecksum 'FluentFTP.FtpVerify.OnlyChecksum') is set then the return of this method depends on both a successful 
upload & verification.  Additionally, if any verify option is set and a retry is attempted then overwrite will automatically switch to true for subsequent attempts.
If [Throw](#F-FluentFTP-FtpVerify-Throw 'FluentFTP.FtpVerify.Throw') is set and [Throw](#F-FluentFTP-FtpError-Throw 'FluentFTP.FtpError.Throw') is , then individual verification errors will not cause an exception
to propagate from this method.

<a name='M-FluentFTP-FtpClient-UploadDirectoryAsync-System-String,System-String,FluentFTP-FtpFolderSyncMode,FluentFTP-FtpRemoteExists,FluentFTP-FtpVerify,System-Collections-Generic-List{FluentFTP-Rules-FtpRule},System-IProgress{FluentFTP-FtpProgress},System-Threading-CancellationToken-'></a>
### UploadDirectoryAsync(localFolder,remoteFolder,mode,existsMode,verifyOptions,rules,progress,token)

Uploads the specified directory onto the server.
In Mirror mode, we will upload missing files, and delete any extra files from the server that are not present on disk. This is very useful when publishing an exact copy of a local folder onto an FTP server.
In Update mode, we will only upload missing files and preserve any extra files on the server. This is useful when you want to simply upload missing files to a server.
Only uploads the files and folders matching all the rules provided, if any.
All exceptions during uploading are caught, and the exception is stored in the related FtpResult object.

##### Returns

Returns a listing of all the remote files, indicating if they were downloaded, skipped or overwritten.
Returns a blank list if nothing was transfered. Never returns null.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| localFolder | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full path of the local folder on disk that you want to upload. If it does not exist, an empty result list is returned. |
| remoteFolder | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full path of the remote FTP folder to upload into. It is created if it does not exist. |
| mode | [FluentFTP.FtpFolderSyncMode](#T-FluentFTP-FtpFolderSyncMode 'FluentFTP.FtpFolderSyncMode') | Mirror or Update mode, as explained above |
| existsMode | [FluentFTP.FtpRemoteExists](#T-FluentFTP-FtpRemoteExists 'FluentFTP.FtpRemoteExists') | If the file exists on disk, should we skip it, resume the upload or restart the upload? |
| verifyOptions | [FluentFTP.FtpVerify](#T-FluentFTP-FtpVerify 'FluentFTP.FtpVerify') | Sets if checksum verification is required for a successful upload and what to do if it fails verification (See Remarks) |
| rules | [System.Collections.Generic.List{FluentFTP.Rules.FtpRule}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.List 'System.Collections.Generic.List{FluentFTP.Rules.FtpRule}') | Only files and folders that pass all these rules are downloaded, and the files that don't pass are skipped. In the Mirror mode, the files that fail the rules are also deleted from the local folder. |
| progress | [System.IProgress{FluentFTP.FtpProgress}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IProgress 'System.IProgress{FluentFTP.FtpProgress}') | Provide an implementation of IProgress to track upload progress. |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | The token that can be used to cancel the entire process |

##### Remarks

If verification is enabled (All options other than [None](#F-FluentFTP-FtpVerify-None 'FluentFTP.FtpVerify.None')) the hash will be checked against the server.  If the server does not support
any hash algorithm, then verification is ignored.  If only [OnlyChecksum](#F-FluentFTP-FtpVerify-OnlyChecksum 'FluentFTP.FtpVerify.OnlyChecksum') is set then the return of this method depends on both a successful 
upload & verification.  Additionally, if any verify option is set and a retry is attempted then overwrite will automatically switch to true for subsequent attempts.
If [Throw](#F-FluentFTP-FtpVerify-Throw 'FluentFTP.FtpVerify.Throw') is set and [Throw](#F-FluentFTP-FtpError-Throw 'FluentFTP.FtpError.Throw') is , then individual verification errors will not cause an exception
to propagate from this method.

<a name='M-FluentFTP-FtpClient-UploadDirectoryFiles-System-Collections-Generic-List{FluentFTP-FtpResult},FluentFTP-FtpRemoteExists,FluentFTP-FtpVerify,System-Action{FluentFTP-FtpProgress},FluentFTP-FtpListItem[]-'></a>
### UploadDirectoryFiles()

Upload all the files within the main directory

<a name='M-FluentFTP-FtpClient-UploadDirectoryFilesAsync-System-Collections-Generic-List{FluentFTP-FtpResult},FluentFTP-FtpRemoteExists,FluentFTP-FtpVerify,System-IProgress{FluentFTP-FtpProgress},FluentFTP-FtpListItem[],System-Threading-CancellationToken-'></a>
### UploadDirectoryFilesAsync()

Upload all the files within the main directory

<a name='M-FluentFTP-FtpClient-UploadFile-System-String,System-String,FluentFTP-FtpRemoteExists,System-Boolean,FluentFTP-FtpVerify,System-Action{FluentFTP-FtpProgress}-'></a>
### UploadFile(localPath,remotePath,existsMode,createRemoteDir,verifyOptions,progress)

Uploads the specified file directly onto the server.
High-level API that takes care of various edge cases internally.
Supports very large files since it uploads data in chunks.

##### Returns

If true then the file was uploaded, false otherwise.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| localPath | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the file on the local file system |
| remotePath | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the file on the server |
| existsMode | [FluentFTP.FtpRemoteExists](#T-FluentFTP-FtpRemoteExists 'FluentFTP.FtpRemoteExists') | What to do if the file already exists? Skip, overwrite or append? Set this to  [NoCheck](#F-FluentFTP-FtpRemoteExists-NoCheck 'FluentFTP.FtpRemoteExists.NoCheck') for fastest performance 
but only if you are SURE that the files do not exist on the server. |
| createRemoteDir | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Create the remote directory if it does not exist. Slows down upload due to additional checks required. |
| verifyOptions | [FluentFTP.FtpVerify](#T-FluentFTP-FtpVerify 'FluentFTP.FtpVerify') | Sets if checksum verification is required for a successful upload and what to do if it fails verification (See Remarks) |
| progress | [System.Action{FluentFTP.FtpProgress}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Action 'System.Action{FluentFTP.FtpProgress}') | Provide a callback to track download progress. |

##### Remarks

If verification is enabled (All options other than [None](#F-FluentFTP-FtpVerify-None 'FluentFTP.FtpVerify.None')) the hash will be checked against the server.  If the server does not support
any hash algorithm, then verification is ignored.  If only [OnlyChecksum](#F-FluentFTP-FtpVerify-OnlyChecksum 'FluentFTP.FtpVerify.OnlyChecksum') is set then the return of this method depends on both a successful 
upload & verification.  Additionally, if any verify option is set and a retry is attempted the existsMode will automatically be set to [Overwrite](#F-FluentFTP-FtpRemoteExists-Overwrite 'FluentFTP.FtpRemoteExists.Overwrite').

<a name='M-FluentFTP-FtpClient-UploadFileAsync-System-String,System-String,FluentFTP-FtpRemoteExists,System-Boolean,FluentFTP-FtpVerify,System-IProgress{FluentFTP-FtpProgress},System-Threading-CancellationToken-'></a>
### UploadFileAsync(localPath,remotePath,existsMode,createRemoteDir,verifyOptions,token,progress)

Uploads the specified file directly onto the server asynchronously.
High-level API that takes care of various edge cases internally.
Supports very large files since it uploads data in chunks.

##### Returns

If true then the file was uploaded, false otherwise.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| localPath | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the file on the local file system |
| remotePath | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the file on the server |
| existsMode | [FluentFTP.FtpRemoteExists](#T-FluentFTP-FtpRemoteExists 'FluentFTP.FtpRemoteExists') | What to do if the file already exists? Skip, overwrite or append? Set this to  [NoCheck](#F-FluentFTP-FtpRemoteExists-NoCheck 'FluentFTP.FtpRemoteExists.NoCheck') for fastest performance
 but only if you are SURE that the files do not exist on the server. |
| createRemoteDir | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Create the remote directory if it does not exist. Slows down upload due to additional checks required. |
| verifyOptions | [FluentFTP.FtpVerify](#T-FluentFTP-FtpVerify 'FluentFTP.FtpVerify') | Sets if checksum verification is required for a successful upload and what to do if it fails verification (See Remarks) |
| token | [System.IProgress{FluentFTP.FtpProgress}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IProgress 'System.IProgress{FluentFTP.FtpProgress}') | The token that can be used to cancel the entire process. |
| progress | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Provide an implementation of IProgress to track upload progress. |

##### Remarks

If verification is enabled (All options other than [None](#F-FluentFTP-FtpVerify-None 'FluentFTP.FtpVerify.None')) the hash will be checked against the server.  If the server does not support
any hash algorithm, then verification is ignored.  If only [OnlyChecksum](#F-FluentFTP-FtpVerify-OnlyChecksum 'FluentFTP.FtpVerify.OnlyChecksum') is set then the return of this method depends on both a successful 
upload & verification.  Additionally, if any verify option is set and a retry is attempted the existsMode will automatically be set to [Overwrite](#F-FluentFTP-FtpRemoteExists-Overwrite 'FluentFTP.FtpRemoteExists.Overwrite').

<a name='M-FluentFTP-FtpClient-UploadFileInternal-System-IO-Stream,System-String,System-Boolean,FluentFTP-FtpRemoteExists,System-Boolean,System-Boolean,System-Action{FluentFTP-FtpProgress}-'></a>
### UploadFileInternal()

Upload the given stream to the server as a new file. Overwrites the file if it exists.
Writes data in chunks. Retries if server disconnects midway.

<a name='M-FluentFTP-FtpClient-UploadFileInternalAsync-System-IO-Stream,System-String,System-Boolean,FluentFTP-FtpRemoteExists,System-Boolean,System-Boolean,System-IProgress{FluentFTP-FtpProgress},System-Threading-CancellationToken-'></a>
### UploadFileInternalAsync()

Upload the given stream to the server as a new file asynchronously. Overwrites the file if it exists.
Writes data in chunks. Retries if server disconnects midway.

<a name='M-FluentFTP-FtpClient-UploadFiles-System-Collections-Generic-IEnumerable{System-String},System-String,FluentFTP-FtpRemoteExists,System-Boolean,FluentFTP-FtpVerify,FluentFTP-FtpError-'></a>
### UploadFiles(localPaths,remoteDir,existsMode,createRemoteDir,verifyOptions,errorHandling)

Uploads the given file paths to a single folder on the server.
All files are placed directly into the given folder regardless of their path on the local filesystem.
High-level API that takes care of various edge cases internally.
Supports very large files since it uploads data in chunks.
Faster than uploading single files with [](#o-UploadFile 'UploadFile') since it performs a single "file exists" check rather than one check per file.

##### Returns

The count of how many files were uploaded successfully. Affected when files are skipped when they already exist.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| localPaths | [System.Collections.Generic.IEnumerable{System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{System.String}') | The full or relative paths to the files on the local file system. Files can be from multiple folders. |
| remoteDir | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the directory that files will be uploaded on the server |
| existsMode | [FluentFTP.FtpRemoteExists](#T-FluentFTP-FtpRemoteExists 'FluentFTP.FtpRemoteExists') | What to do if the file already exists? Skip, overwrite or append? Set this to [NoCheck](#F-FluentFTP-FtpRemoteExists-NoCheck 'FluentFTP.FtpRemoteExists.NoCheck') for fastest performance,
 but only if you are SURE that the files do not exist on the server. |
| createRemoteDir | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Create the remote directory if it does not exist. |
| verifyOptions | [FluentFTP.FtpVerify](#T-FluentFTP-FtpVerify 'FluentFTP.FtpVerify') | Sets if checksum verification is required for a successful upload and what to do if it fails verification (See Remarks) |
| errorHandling | [FluentFTP.FtpError](#T-FluentFTP-FtpError 'FluentFTP.FtpError') | Used to determine how errors are handled |

##### Remarks

If verification is enabled (All options other than [None](#F-FluentFTP-FtpVerify-None 'FluentFTP.FtpVerify.None')) the hash will be checked against the server.  If the server does not support
any hash algorithm, then verification is ignored.  If only [OnlyChecksum](#F-FluentFTP-FtpVerify-OnlyChecksum 'FluentFTP.FtpVerify.OnlyChecksum') is set then the return of this method depends on both a successful 
upload & verification.  Additionally, if any verify option is set and a retry is attempted the existsMode will automatically be set to [Overwrite](#F-FluentFTP-FtpRemoteExists-Overwrite 'FluentFTP.FtpRemoteExists.Overwrite').
If [Throw](#F-FluentFTP-FtpVerify-Throw 'FluentFTP.FtpVerify.Throw') is set and [Throw](#F-FluentFTP-FtpError-Throw 'FluentFTP.FtpError.Throw') is , then individual verification errors will not cause an exception
to propagate from this method.

<a name='M-FluentFTP-FtpClient-UploadFiles-System-Collections-Generic-IEnumerable{System-IO-FileInfo},System-String,FluentFTP-FtpRemoteExists,System-Boolean,FluentFTP-FtpVerify,FluentFTP-FtpError-'></a>
### UploadFiles(localFiles,remoteDir,existsMode,createRemoteDir,verifyOptions,errorHandling)

Uploads the given file paths to a single folder on the server.
All files are placed directly into the given folder regardless of their path on the local filesystem.
High-level API that takes care of various edge cases internally.
Supports very large files since it uploads data in chunks.
Faster than uploading single files with [](#o-UploadFile 'UploadFile') since it performs a single "file exists" check rather than one check per file.

##### Returns

The count of how many files were downloaded successfully. When existing files are skipped, they are not counted.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| localFiles | [System.Collections.Generic.IEnumerable{System.IO.FileInfo}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{System.IO.FileInfo}') | Files to be uploaded |
| remoteDir | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the directory that files will be uploaded on the server |
| existsMode | [FluentFTP.FtpRemoteExists](#T-FluentFTP-FtpRemoteExists 'FluentFTP.FtpRemoteExists') | What to do if the file already exists? Skip, overwrite or append? Set this to FtpExists.None for fastest performance but only if you are SURE that the files do not exist on the server. |
| createRemoteDir | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Create the remote directory if it does not exist. |
| verifyOptions | [FluentFTP.FtpVerify](#T-FluentFTP-FtpVerify 'FluentFTP.FtpVerify') | Sets if checksum verification is required for a successful upload and what to do if it fails verification (See Remarks) |
| errorHandling | [FluentFTP.FtpError](#T-FluentFTP-FtpError 'FluentFTP.FtpError') | Used to determine how errors are handled |

##### Remarks

If verification is enabled (All options other than [None](#F-FluentFTP-FtpVerify-None 'FluentFTP.FtpVerify.None')) the hash will be checked against the server.  If the server does not support
any hash algorithm, then verification is ignored.  If only [OnlyChecksum](#F-FluentFTP-FtpVerify-OnlyChecksum 'FluentFTP.FtpVerify.OnlyChecksum') is set then the return of this method depends on both a successful 
upload & verification.  Additionally, if any verify option is set and a retry is attempted the existsMode will automatically be set to [Overwrite](#F-FluentFTP-FtpRemoteExists-Overwrite 'FluentFTP.FtpRemoteExists.Overwrite').
If [Throw](#F-FluentFTP-FtpVerify-Throw 'FluentFTP.FtpVerify.Throw') is set and [Throw](#F-FluentFTP-FtpError-Throw 'FluentFTP.FtpError.Throw') is , then individual verification errors will not cause an exception
to propagate from this method.

<a name='M-FluentFTP-FtpClient-UploadFilesAsync-System-Collections-Generic-IEnumerable{System-String},System-String,FluentFTP-FtpRemoteExists,System-Boolean,FluentFTP-FtpVerify,FluentFTP-FtpError,System-Threading-CancellationToken-'></a>
### UploadFilesAsync(localPaths,remoteDir,existsMode,createRemoteDir,verifyOptions,errorHandling,token)

Uploads the given file paths to a single folder on the server asynchronously.
All files are placed directly into the given folder regardless of their path on the local filesystem.
High-level API that takes care of various edge cases internally.
Supports very large files since it uploads data in chunks.
Faster than uploading single files with [](#o-UploadFile 'UploadFile') since it performs a single "file exists" check rather than one check per file.

##### Returns

The count of how many files were uploaded successfully. Affected when files are skipped when they already exist.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| localPaths | [System.Collections.Generic.IEnumerable{System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{System.String}') | The full or relative paths to the files on the local file system. Files can be from multiple folders. |
| remoteDir | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the directory that files will be uploaded on the server |
| existsMode | [FluentFTP.FtpRemoteExists](#T-FluentFTP-FtpRemoteExists 'FluentFTP.FtpRemoteExists') | What to do if the file already exists? Skip, overwrite or append? Set this to FtpExists.None for fastest performance but only if you are SURE that the files do not exist on the server. |
| createRemoteDir | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Create the remote directory if it does not exist. |
| verifyOptions | [FluentFTP.FtpVerify](#T-FluentFTP-FtpVerify 'FluentFTP.FtpVerify') | Sets if checksum verification is required for a successful upload and what to do if it fails verification (See Remarks) |
| errorHandling | [FluentFTP.FtpError](#T-FluentFTP-FtpError 'FluentFTP.FtpError') | Used to determine how errors are handled |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | The token that can be used to cancel the entire process |

##### Remarks

If verification is enabled (All options other than [None](#F-FluentFTP-FtpVerify-None 'FluentFTP.FtpVerify.None')) the hash will be checked against the server.  If the server does not support
any hash algorithm, then verification is ignored.  If only [OnlyChecksum](#F-FluentFTP-FtpVerify-OnlyChecksum 'FluentFTP.FtpVerify.OnlyChecksum') is set then the return of this method depends on both a successful 
upload & verification.  Additionally, if any verify option is set and a retry is attempted the existsMode will automatically be set to [Overwrite](#F-FluentFTP-FtpRemoteExists-Overwrite 'FluentFTP.FtpRemoteExists.Overwrite').
If [Throw](#F-FluentFTP-FtpVerify-Throw 'FluentFTP.FtpVerify.Throw') is set and [Throw](#F-FluentFTP-FtpError-Throw 'FluentFTP.FtpError.Throw') is , then individual verification errors will not cause an exception
to propagate from this method.

<a name='M-FluentFTP-FtpClient-UploadSubDirectories-System-Collections-Generic-List{FluentFTP-FtpResult}-'></a>
### UploadSubDirectories()

Create all the sub directories within the main directory

<a name='M-FluentFTP-FtpClient-UploadSubDirectoriesAsync-System-Collections-Generic-List{FluentFTP-FtpResult},System-Threading-CancellationToken-'></a>
### UploadSubDirectoriesAsync()

Create all the sub directories within the main directory

<a name='M-FluentFTP-FtpClient-ValidateHost-System-Uri-'></a>
### ValidateHost(host)

Check if the host parameter is valid

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| host | [System.Uri](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Uri 'System.Uri') |  |

<a name='M-FluentFTP-FtpClient-WasGetListingRecursive-FluentFTP-FtpListOption-'></a>
### WasGetListingRecursive(options)

Checks whether [](#o-GetListing 'GetListing') will be called recursively or not.

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| options | [FluentFTP.FtpListOption](#T-FluentFTP-FtpListOption 'FluentFTP.FtpListOption') |  |
