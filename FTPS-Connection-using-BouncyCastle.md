## Overview

FluentFTP normally uses [.NET SslStream/SChannel](https://learn.microsoft.com/en-us/dotnet/api/system.net.security.sslstream?view=net-7.0) for secure encrypted connections. This combination unfortunately currently does not support [TLS 1.3](https://www.cloudflare.com/learning/ssl/why-use-tls-1.3/) on MS Windows systems.

Therefore we integrated the powerful [BouncyCastle](https://www.bouncycastle.org/documentation/documentation-c/) networking library, a .NET library ported from Java, which contains a bulletproof implementation of TLS 1.3, and also supports much more secure authentication methods, as an alternative secure and encrypted transport medium.

We developed a FluentFTP adapter wrapper for BouncyCastle called [FluentFTP.BouncyCastle](__), which works on Windows, Unix and Mac OSX.

## Packaging

It is published as an independent Nuget [`FluentFTP.BouncyCastle`](https://www.nuget.org/packages/FluentFTP.BouncyCastle), and integrates with the FluentFTP client object. See the diagram below for a visual explanation. 

TODO


## Features
### Benefits

Using BouncyCastle FTP streams gives many benefits:

- ??

### Known limitations

- ??


## Settings

_All these settings are properties of the `FtpClient` object._

- **Config.CustomStream** - Set this option to `typeof(BouncyCastleFtpStream)` to activate the BouncyCastle package in your FTP client.

- **Config.CustomStreamConfig** - Set this to an instance of `BouncyCastleFtpConfig` to configure the GnuTLS connection settings.


## BouncyCastle Settings

_All these settings are properties of the `BouncyCastleFtpConfig` object._

### ?? Settings

- xx
- xx

### ?? Settings

- xx
- xx

## Examples

### C#

- [ConnectFTPSBouncyCastle.cs](https://github.com/robinrodricks/FluentFTP/blob/master/FluentFTP.CSharpExamples/ConnectFTPSBouncyCastle.cs)

<a name="faq_how"></a>
## How do I connect with TLS 1.3?

TODO