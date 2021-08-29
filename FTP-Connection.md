## API

  - **[new FtpClient](https://github.com/robinrodricks/FluentFTP/wiki/Class-FtpClient)**() - Creates and returns a new FTP client instance.
  
  - **Host** - The FTP server IP or hostname. Required.
  
  - **Port** - The FTP port to connect to. **Default:** Auto (21 or 990 depending on FTPS config)
  
  - **Credentials** - The FTP username & password to use. Must be a valid user account registered with the server. **Default:** `anonymous/anonymous`
  
  - **[Connect](https://github.com/robinrodricks/FluentFTP/wiki/Class-FtpClient-Connect)**() - Connects to an FTP server (uses TLS/SSL if configured).
  
  - **[Disconnect](https://github.com/robinrodricks/FluentFTP/wiki/Class-FtpClient-Disconnect)**() - Closes the connection to the server immediately.
  
  - **[Execute](https://github.com/robinrodricks/FluentFTP/wiki/Class-FtpClient-Execute)**() - Execute a custom or unsupported command.
  
  - **IsConnected** - Checks if the connection to the FTP server is still open.
  
  - **IsAuthenticated** - Checks if the connection to the FTP server is still open and we have successfully logged in.
  
  - **IsClone** - Checks if this control connection is a clone. **Default:** false.
  
  - **LastReply** - Returns the last `FtpReply` received from the server.


## FTP Settings

*You can [automatically detect FTP connection settings](https://github.com/robinrodricks/FluentFTP/wiki/Automatic-Connection#faq_autoconnect) that work with your server.*

  - **DataConnectionType** - Active or Passive connection. **Default:** FtpDataConnectionType.AutoPassive (tries EPSV then PASV then gives up)
  
  - **Encoding** - Text encoding (ASCII or UTF8) used when talking with the server. ASCII is default, but upon connection, we switch to UTF8 if supported by the server. Manually setting this value overrides automatic detection. **Default:** Auto.
  
  - **InternetProtocolVersions** - Whether to use IPV4 and/or IPV6 when making a connection. All addresses returned during name resolution are tried until a successful connection is made. **Default:** Any.
  
  - **UngracefullDisconnection** - Disconnect from the server without sending QUIT. **Default:** false.
  
  
### Shared Hosting settings
  
  - **SendHost** - Send the HOST command immediately after the handshake. Useful when you are using shared hosting and you need to inform the FTP server which domain you want to connect to. **Default:** false.
  
  - **SendHostDomain** - Controls which domain is sent with the HOST command. If this is null, then the Host parameter of the FTP client is sent. **Default:** null.
  
  
### Active FTP settings

  - **ActivePorts** - List of ports to try using for Active FTP data connections, or null to automatically select a port. **Default:** null.
  
  - **AddressResolver** - Delegate used for resolving local address, used for active data connections. This can be used in case you're behind a router, but port forwarding is configured to forward the ports from your router to your internal IP. In that case, we need to send the router's IP instead of our internal IP.


### Passive FTP settings

  - **PassiveBlockedPorts** - List of ports blocked for Passive FTP data connections (PASV and EPSV), or null if all ports are allowed. Useful when your FTP server has certain ports that are blocked or used for other purposes. **Default:** null.
  
  - **PassiveMaxAttempts** - Maximum number of passive connections made in order to find a working port for Passive Data Connection (PASV and EPSV). Only used if `PassiveBlockedPorts` is non-null. **Default:** 100.
  

### Socket settings

  - **SocketLocalIp** - The local socket will be bound to the given local IP/interface. This is useful if you have several usable public IP addresses and want to use a particular one to connect to the remote FTP server. Meaning that the FTP server would see you coming from the interface you choose, instead of the interface holding the default route that is selected by the OS. **Default:** null.

  - **SocketLocalEndPoint** - _Read-only._ Returns the local client `EndPoint` used to make the FTP connection. **Default:** null.

  - **SocketRemoteEndPoint** - _Read-only._ Returns the remote server `EndPoint` used to receive the FTP connection. **Default:** null.
  
  - **SocketKeepAlive** - Set `SocketOption.KeepAlive` on all future stream sockets. **Default:** false.
  
  - **StaleDataCheck** - Check if there is stale (unrequested data) sitting on the socket or not. In some cases the control connection may time out but before the server closes the connection it might send a 4xx response that was unexpected and can cause synchronization errors with transactions. To avoid this problem the Execute() method checks to see if there is any data available on the socket before executing a command. **Default:** true.
  

  

<a name="faq_loginanon"></a>
## How do I login with an anonymous FTP account? / I'm getting login errors but I can login fine in Firefox/Filezilla

Do NOT set the `Credentials` property, so we can login anonymously. Or you can manually specify the following:
```cs
client.Credentials = new NetworkCredential("anonymous", "anonymous");
```
