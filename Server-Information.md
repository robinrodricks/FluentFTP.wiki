## API

  - **ServerType** - Gets the type of the FTP server software that we're connected to, using the `FtpServer` enum. See the list of [supported FTP servers](#faq_servertype). **Default:** `FtpServer.Unknown`
  
  - **ServerOS** - Gets the operating system of the FTP server software that we're connected to, using the `FtpOS` enum. See the list of [supported operating systems](#faq_servertype). **Default:** `FtpOS.Unknown`
  
  - **SystemType** - Gets the type of system/server that we're connected to.
  
  - **Capabilities** - Gets the server capabilities (represented by flags).
  
  - **HasFeature**() - Checks if a specific feature (`FtpCapability`) is supported by the server.


## FAQs

<a name="faq_servertype"></a>
### How do I detect the type of server I'm connecting to?

You can read `ServerType` to get the exact type of FTP server software that you've connected to. We dynamically detect the FTP server software based on the welcome message it sends when you've just connected to it. We can currently detect:

- PureFTPd
- VsFTPd
- ProFTPD
- WuFTPd
- FileZilla Server
- OpenVMS
- Windows Server/IIS
- Windows CE
- GlobalScape EFT
- HP NonStop/Tandem
- Serv-U
- Cerberus
- CrushFTP
- glFTPd
- Homegate FTP
- BFTPd
- FTP2S3 Gateway
- XLight
- Solaris FTP
- [IBM z/OS](https://github.com/robinrodricks/FluentFTP/wiki/IBM-zOS-and-OS-400-Support)
- FritzBox
- WS_FTP
- PyFtpdLib
- Titan FTP
- ABB IDAL
- Rumpus
- Apache FTP

You can also read `ServerOS` to get the operating system of the FTP server you've connected to. We can detect:

- Windows
- Unix
- VMS
- IBM OS/400
- IBM z/OS
- SunOS

<a name="faq_serverspecific"></a>
### What kinds of server-specific commands are supported?

FluentFTP has a flexible server system. Each server type internally implements `FtpBaseServer` and provides all the server-specific functionality to fine-tune FluentFTP for that type of server.

We have already implemented server-specific functionality for all of the server types given above, but if you feel some functionality is missing or lacking, feel free to modify the server's file in the `FluentFTP.Servers` namespace (folder) and submit a pull request.

Server-specific functionality supported:

1. [Directory listing parser](https://github.com/robinrodricks/FluentFTP/wiki/Directory-Listing#faq_listings) to be used for that server. This enables `FtpParser.Auto` to work correctly.

1. [Recursive file listings](https://github.com/robinrodricks/FluentFTP/wiki/Directory-Listing#faq_recursivelist) (`LIST -R`) on server-side.

2. [Recursively creating a new directory](https://github.com/robinrodricks/FluentFTP/wiki/FTP-Support) by creating all the path segments leading up to the directory.

3. [Recursively deleting a directory](https://github.com/robinrodricks/FluentFTP/wiki/FTP-Support) and all its contents.

4. Determining if a path is an [absolute path or relative path](https://github.com/robinrodricks/FluentFTP/wiki/Custom-Servers), in order to generate FTP paths correctly.
