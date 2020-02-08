## FtpClientHttp11Proxy

A FTP client with a HTTP 1.1 proxy implementation.

<a name='M-FluentFTP-Proxy-FtpClientHttp11Proxy-#ctor-FluentFTP-Proxy-ProxyInfo-'></a>
### new FtpClientHttp11Proxy(proxy)

A FTP client with a HTTP 1.1 proxy implementation

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| proxy | [FluentFTP.Proxy.ProxyInfo](#T-FluentFTP-Proxy-ProxyInfo 'FluentFTP.Proxy.ProxyInfo') | Proxy information |

<a name='M-FluentFTP-Proxy-FtpClientHttp11Proxy-Connect-FluentFTP-FtpSocketStream-'></a>
### Connect(stream)

Connects to the server using an existing [FtpSocketStream](#T-FluentFTP-FtpSocketStream 'FluentFTP.FtpSocketStream')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| stream | [FluentFTP.FtpSocketStream](#T-FluentFTP-FtpSocketStream 'FluentFTP.FtpSocketStream') | The existing socket stream |

<a name='M-FluentFTP-Proxy-FtpClientHttp11Proxy-Connect-FluentFTP-FtpSocketStream,System-String,System-Int32,FluentFTP-FtpIpVersion-'></a>
### Connect(stream,host,port,ipVersions)

Connects to the server using an existing [FtpSocketStream](#T-FluentFTP-FtpSocketStream 'FluentFTP.FtpSocketStream')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| stream | [FluentFTP.FtpSocketStream](#T-FluentFTP-FtpSocketStream 'FluentFTP.FtpSocketStream') | The existing socket stream |
| host | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Host name |
| port | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Port number |
| ipVersions | [FluentFTP.FtpIpVersion](#T-FluentFTP-FtpIpVersion 'FluentFTP.FtpIpVersion') | IP version to use |

<a name='M-FluentFTP-Proxy-FtpClientHttp11Proxy-ConnectAsync-FluentFTP-FtpSocketStream,System-Threading-CancellationToken-'></a>
### ConnectAsync(stream)

Connects to the server using an existing [FtpSocketStream](#T-FluentFTP-FtpSocketStream 'FluentFTP.FtpSocketStream')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| stream | [FluentFTP.FtpSocketStream](#T-FluentFTP-FtpSocketStream 'FluentFTP.FtpSocketStream') | The existing socket stream |

<a name='M-FluentFTP-Proxy-FtpClientHttp11Proxy-ConnectAsync-FluentFTP-FtpSocketStream,System-String,System-Int32,FluentFTP-FtpIpVersion,System-Threading-CancellationToken-'></a>
### ConnectAsync(stream,host,port,ipVersions,token)

Connects to the server using an existing [FtpSocketStream](#T-FluentFTP-FtpSocketStream 'FluentFTP.FtpSocketStream')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| stream | [FluentFTP.FtpSocketStream](#T-FluentFTP-FtpSocketStream 'FluentFTP.FtpSocketStream') | The existing socket stream |
| host | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Host name |
| port | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Port number |
| ipVersions | [FluentFTP.FtpIpVersion](#T-FluentFTP-FtpIpVersion 'FluentFTP.FtpIpVersion') | IP version to use |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | IP version to use |

<a name='M-FluentFTP-Proxy-FtpClientHttp11Proxy-Create'></a>
### Create()

Creates a new instance of this class. Useful in FTP proxy classes.

<a name='M-FluentFTP-Proxy-FtpClientHttp11Proxy-Handshake'></a>
### Handshake()

Redefine the first dialog: HTTP Frame for the HTTP 1.1 Proxy

<a name='T-FluentFTP-Proxy-FtpClientProxy'></a>
## FtpClientProxy

Abstraction of an FtpClient with a proxy

<a name='M-FluentFTP-Proxy-FtpClientProxy-#ctor-FluentFTP-Proxy-ProxyInfo-'></a>
### #ctor(proxy)

A FTP client with a HTTP 1.1 proxy implementation

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| proxy | [FluentFTP.Proxy.ProxyInfo](#T-FluentFTP-Proxy-ProxyInfo 'FluentFTP.Proxy.ProxyInfo') | Proxy information |

<a name='P-FluentFTP-Proxy-FtpClientProxy-Proxy'></a>
### Proxy

The proxy connection info.

<a name='M-FluentFTP-Proxy-FtpClientProxy-Connect-FluentFTP-FtpSocketStream-'></a>
### Connect(stream)

Redefine connect for FtpClient : authentication on the Proxy

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| stream | [FluentFTP.FtpSocketStream](#T-FluentFTP-FtpSocketStream 'FluentFTP.FtpSocketStream') | The socket stream. |

<a name='M-FluentFTP-Proxy-FtpClientProxy-ConnectAsync-FluentFTP-FtpSocketStream,System-Threading-CancellationToken-'></a>
### ConnectAsync(stream,token)

Redefine connect for FtpClient : authentication on the Proxy

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| stream | [FluentFTP.FtpSocketStream](#T-FluentFTP-FtpSocketStream 'FluentFTP.FtpSocketStream') | The socket stream. |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation token. |
