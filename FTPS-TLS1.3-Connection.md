## API

- client.CustomStream 

- client.CustomStreamConfig 


## Settings

- **FtpGnuConfig.LogLevel** - GnuTLS will add its own log messages to the FluentFTP log. Select the maximum verbosity of the GnuTLS messages, which are all added to the FluentFTP log with severity "verbose". Allowed values are 0-99. **Default:** 1

Value | Effect
-----------|--------
0 | to suppress GnuTls related messages entirely
1 | to see messages originating in the GnuTls wrapper, (labelled "Interop"). If you use a value of 1 or higher, you can further filter log messages of severity 1 (from the GnuTls wrapper, labelled "interop") by using the `DebugInformation` enum described next.
3 to 99 | to add messages from GnuTls processes (labelled "Internal").

- **FtpGnuConfig.LogDebugInformation** - Additional debug information. This is a bitwise flags value, so you can combine multiple values using the OR `|` operator. **Default:** `None`

- **FtpGnuConfig.LogBuffSize** - In case of a catastrophic failure, how many messages at maximum verbosity should be output prior to termination. **Default:** 150

- **FtpGnuConfig.HandshakeTimeout** - Set the GnuTLS handshake timeout in milliseconds. Set to zero to disable. **Default:** 5000

- **FtpGnuConfig.Priority** - Priority string to be used for FTPS connections. This is a special value honored by GnuTLS. See [this section](#faq_priority) for more details. **Default:** empty string (uses automatic config).


<a name="faq_what"></a>
## What is GnuTLS and why is it used?

FluentFTP by default is powered by the [.NET SslStream](https://learn.microsoft.com/en-us/dotnet/api/system.net.security.sslstream?view=net-7.0), which does not support TLS 1.3.

Therefore we included support for GnuTLS, a C++ library that supports TLS.13 and also supports much more secure authentication methods.

This also fixes long-standing issues like [session resume failures](https://github.com/robinrodricks/FluentFTP/issues?q=+label%3A%22SSL+Session+Resume%22) on TLS1.2, and other things.


<a name="faq_how"></a>
## How do I connect with TLS 1.3?
To use GnuTLS to connect to your FTP server:

1. Add the `FluentFTP` and `FluentFTP.GnuTLS` Nuget packages to your project.
2. Add this code where you create your `FtpClient`:

```cs
using FluentFTP.GnuTLS;
using FluentFTP.GnuTLS.Core;
...
client.Config.CustomStream = typeof(FtpGnuTlsStream);
client.Config.CustomStreamConfig = new FtpGnuConfig(){
   LogLevel = 1,
   Priority = "NORMAL:-VERS-ALL:+VERS-TLS1.3:%NO_TICKETS_TLS12",
   HandshakeTimeout = 5000,
};
```

All further code then transparently uses `GnuTlsStream` instead of `SslStream` for FTPS communications.

All FTPS operations and API can be used as usual with no further changes to your code.


<a name="faq_package"></a>
## Why is GnuTLS packaged seperately?

We publish GnuTLS as a separate Nuget because it adds dependencies on C++ library DLLs:

- libgnutls-30.dll
- libgcc_s_seh-1.dll
- libgmp-10.dll
- libhogweed-6.dll
- libnettle-8.dll
- libwinpthread-1.dll
- zlib1.dll


<a name="faq_priority"></a>
## How do I set the GnuTLS priority?

Value | Effect
-----------|--------
`""` | uses GnuTLS default settings
String that starts with `+` or `-` | GnuTLS default ciphers will be modified by your entry.
Any other string | GnuTLS default settings are overridden by your configuration

Example Value | Effect
-----------|--------
`-VERS-TLS1.3` or add `:-VERS-TLS1.3` | To disable TLS 1.3
`NORMAL:-VERS-ALL:+VERS-TLS1.3` | To be documented
`NORMAL:-VERS-ALL:+VERS-TLS1.3:%NO_TICKETS` | To be documented
`NORMAL:-VERS-ALL:+VERS-TLS1.3:%NO_TICKETS_TLS12` | To be documented
`NORMAL:-VERS-ALL:+VERS-TLS1.3:%NO_SESSION_HASH` | To be documented
`SECURE256:+SECURE128:-ARCFOUR-128:-3DES-CBC:-MD5:+SIGN-ALL:-SIGN-RSA-MD5:+CTYPE-X509:-VERS-SSL3.0` | To be documented

 To learn more about this, you can read the section on "priority strings" in the GnuTLS documentation (currently chapter 6.10 for GnuTLS 3.7.7).
