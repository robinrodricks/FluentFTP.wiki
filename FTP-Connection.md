## API

  - **new FtpClient**() - Creates and returns a new FTP client instance.
  
  - **Host** - The FTP server IP or hostname. Required.
  
  - **Port** - The FTP port to connect to. **Default:** Auto (21 or 990 depending on FTPS config)
  
  - **Credentials** - The FTP username & password to use. Must be a valid user account registered with the server. **Default:** `anonymous/anonymous`
  
  - **Connect**() - Connects to an FTP server (uses TLS/SSL if configured).
  
  - **Disconnect**() - Closes the connection to the server immediately.
  
  - **Execute**() - Execute a custom or unsupported command.
  
  - **IsConnected** - Checks if the connection is still alive.
  
  - **IsClone** - Checks if this control connection is a clone. **Default:** false.
  
  - **LastReply** - Returns the last `FtpReply` received from the server.


## FTP Settings

*You can [automatically detect FTP connection settings](https://github.com/robinrodricks/FluentFTP/wiki/Automatic-Connection#faq_autodetect) that work with your server.*

  - **DataConnectionType** - Active or Passive connection. **Default:** FtpDataConnectionType.AutoPassive (tries EPSV then PASV then gives up)
  
  - **Encoding** - Text encoding (ASCII or UTF8) used when talking with the server. ASCII is default, but upon connection, we switch to UTF8 if supported by the server. Manually setting this value overrides automatic detection. **Default:** Auto.
  
  - **InternetProtocolVersions** - Whether to use IPV4 and/or IPV6 when making a connection. All addresses returned during name resolution are tried until a successful connection is made. **Default:** Any.
  
  - **UngracefullDisconnection** - Disconnect from the server without sending QUIT. **Default:** false.
  
  - **SendHost** - Send the HOST command immediately after the handshake. Useful when you are using shared hosting and you need to inform the FTP server which domain you want to connect to. **Default:** false.
  
  - **SendHostDomain** - Controls which domain is sent with the HOST command. If this is null, then the Host parameter of the FTP client is sent. **Default:** null.
  
  
## Active FTP Settings

  - **ActivePorts** - List of ports to try using for Active FTP connections, or null to automatically select a port. **Default:** null.
  
  - **AddressResolver** - Delegate used for resolving local address, used for active data connections. This can be used in case you're behind a router, but port forwarding is configured to forward the ports from your router to your internal IP. In that case, we need to send the router's IP instead of our internal IP.
  

## FAQs

  - [How do I login with an anonymous FTP account?](#faq_loginanon)
  - [How do I login with an FTP proxy?](#faq_loginproxy)



--------------------------------------------------------
<a name="faq_loginanon"></a>
**How do I login with an anonymous FTP account? / I'm getting login errors but I can login fine in Firefox/Filezilla**

Do NOT set the `Credentials` property, so we can login anonymously. Or you can manually specify the following:
```cs
client.Credentials = new NetworkCredential("anonymous", "anonymous");
```

--------------------------------------------------------
<a name="faq_loginproxy"></a>
**How do I login with an FTP proxy?**

Create a new instance of `FtpClientHttp11Proxy` or `FtpClientUserAtHostProxy` and use FTP properties/methods like normal.

