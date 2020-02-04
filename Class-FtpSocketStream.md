## FtpSocketStream

Stream class used for talking. Used by FtpClient, extended by FtpDataStream

<a name='F-FluentFTP-FtpSocketStream-m_lastActivity'></a>
### m_lastActivity

Used for tacking read/write activity on the socket
to determine if Poll() should be used to test for
socket connectivity. The socket in this class will
not know it has been disconnected if the remote host
closes the connection first. Using Poll() avoids 
the exception that would be thrown when trying to
read or write to the disconnected socket.

<a name='P-FluentFTP-FtpSocketStream-BaseStream'></a>
### BaseStream

Gets the underlying stream, could be a NetworkStream or SslStream

<a name='P-FluentFTP-FtpSocketStream-CanRead'></a>
### CanRead

Gets a value indicating if this stream can be read

<a name='P-FluentFTP-FtpSocketStream-CanSeek'></a>
### CanSeek

Gets a value indicating if this stream if seekable

<a name='P-FluentFTP-FtpSocketStream-CanWrite'></a>
### CanWrite

Gets a value indicating if this stream can be written to

<a name='P-FluentFTP-FtpSocketStream-ConnectTimeout'></a>
### ConnectTimeout

Gets or sets the length of time milliseconds to wait
for a connection succeed before giving up. The default
is 30000 (30 seconds).

<a name='P-FluentFTP-FtpSocketStream-IsConnected'></a>
### IsConnected

Gets a value indicating if this socket stream is connected

<a name='P-FluentFTP-FtpSocketStream-IsEncrypted'></a>
### IsEncrypted

Gets a value indicating if encryption is being used

<a name='P-FluentFTP-FtpSocketStream-Length'></a>
### Length

Gets the length of the stream

<a name='P-FluentFTP-FtpSocketStream-LocalEndPoint'></a>
### LocalEndPoint

Gets the local end point of the socket

<a name='P-FluentFTP-FtpSocketStream-NetworkStream'></a>
### NetworkStream

The non-encrypted stream

<a name='P-FluentFTP-FtpSocketStream-Position'></a>
### Position

Gets the current position of the stream. Trying to
set this property throws an InvalidOperationException()

<a name='P-FluentFTP-FtpSocketStream-ReadTimeout'></a>
### ReadTimeout

Gets or sets the amount of time to wait for a read operation to complete. Default
value is Timeout.Infinite.

<a name='P-FluentFTP-FtpSocketStream-RemoteEndPoint'></a>
### RemoteEndPoint

Gets the remote end point of the socket

<a name='P-FluentFTP-FtpSocketStream-Socket'></a>
### Socket

The socket used for talking

<a name='P-FluentFTP-FtpSocketStream-SocketDataAvailable'></a>
### SocketDataAvailable

Gets the number of available bytes on the socket, 0 if the
socket has not been initialized. This property is used internally
by FtpClient in an effort to detect disconnections and gracefully
reconnect the control connection.

<a name='P-FluentFTP-FtpSocketStream-SocketPollInterval'></a>
### SocketPollInterval

Gets or sets the length of time in milliseconds
that must pass since the last socket activity
before calling Poll() on the socket to test for
connectivity. Setting this interval too low will
have a negative impact on performance. Setting this
interval to 0 disables Poll()'ing all together.
The default value is 15 seconds.

<a name='P-FluentFTP-FtpSocketStream-SslStream'></a>
### SslStream

The encrypted stream

<a name='M-FluentFTP-FtpSocketStream-Accept'></a>
### Accept()

Accepts a connection from a listening socket

<a name='M-FluentFTP-FtpSocketStream-AcceptAsync'></a>
### AcceptAsync()

Accepts a connection from a listening socket

<a name='M-FluentFTP-FtpSocketStream-ActivateEncryption-System-String-'></a>
### ActivateEncryption(targethost)

Activates SSL on this stream using default protocols. Fires the ValidateCertificate event. 
If this event is not handled and there are SslPolicyErrors present, the certificate will 
not be accepted.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| targethost | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The host to authenticate the certificate against |

<a name='M-FluentFTP-FtpSocketStream-ActivateEncryption-System-String,System-Security-Cryptography-X509Certificates-X509CertificateCollection-'></a>
### ActivateEncryption(targethost,clientCerts)

Activates SSL on this stream using default protocols. Fires the ValidateCertificate event.
If this event is not handled and there are SslPolicyErrors present, the certificate will 
not be accepted.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| targethost | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The host to authenticate the certificate against |
| clientCerts | [System.Security.Cryptography.X509Certificates.X509CertificateCollection](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Security.Cryptography.X509Certificates.X509CertificateCollection 'System.Security.Cryptography.X509Certificates.X509CertificateCollection') | A collection of client certificates to use when authenticating the SSL stream |

<a name='M-FluentFTP-FtpSocketStream-ActivateEncryption-System-String,System-Security-Cryptography-X509Certificates-X509CertificateCollection,System-Security-Authentication-SslProtocols-'></a>
### ActivateEncryption(targethost,clientCerts,sslProtocols)

Activates SSL on this stream using the specified protocols. Fires the ValidateCertificate event.
If this event is not handled and there are SslPolicyErrors present, the certificate will 
not be accepted.

##### Parameters

| Name | Type | Description |
| -