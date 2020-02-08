## FtpClientBlueCoatProxy

A FTP client with a user@host proxy identification, that works with Blue Coat FTP Service servers.

The 'blue coat variant' forces the client to wait for a 220 FTP response code in 
the handshake phase.

<a name='M-FluentFTP-Proxy-FtpClientBlueCoatProxy-#ctor-FluentFTP-Proxy-ProxyInfo-'></a>
### new FtpClientBlueCoatProxy(proxy)

A FTP client with a user@host proxy identification.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| proxy | [FluentFTP.Proxy.ProxyInfo](#T-FluentFTP-Proxy-ProxyInfo 'FluentFTP.Proxy.ProxyInfo') | Proxy information |

<a name='M-FluentFTP-Proxy-FtpClientBlueCoatProxy-Create'></a>
### Create()

Creates a new instance of this class. Useful in FTP proxy classes.

<a name='M-FluentFTP-Proxy-FtpClientBlueCoatProxy-Handshake'></a>
### Handshake()

Redefine the first dialog: auth with proxy information
