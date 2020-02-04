## FtpDate

Defines if additional verification and actions upon failure that 
should be performed when uploading/downloading files using the high-level APIs.  Ignored if the 
FTP server does not support any hashing algorithms.

<a name='F-FluentFTP-FtpDate-Local'></a>
### Local

The date is converted to the local timezone, based on the TimeOffset property in FtpClient.

<a name='F-FluentFTP-FtpDate-Original'></a>
### Original

The date is whatever the server returns, with no conversion performed.

<a name='F-FluentFTP-FtpDate-UTC'></a>
### UTC

The date is converted to UTC, based on the TimeOffset property in FtpClient.

<a name='T-FluentFTP-FtpEncryptionMode'></a>
## FtpEncryptionMode

Defines the type of encryption to use

<a name='F-FluentFTP-FtpEncryptionMode-Explicit'></a>
### Explicit

Connection starts in plain text and FTPS encryption is enabled
with the AUTH command immediately after the server greeting.

<a name='F-FluentFTP-FtpEncryptionMode-Implicit'></a>
### Implicit

FTPS encryption is used from the start of the connection, port 990.

<a name='F-FluentFTP-FtpEncryptionMode-None'></a>
### None

Plain text.