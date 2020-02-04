## FtpServerSpecificHandler

<a name='M-FluentFTP-Servers-FtpServerSpecificHandler-AssumeCapabilities-FluentFTP-FtpClient,System-Collections-Generic-List{FluentFTP-FtpCapability},FluentFTP-FtpHashAlgorithm@-'></a>
### AssumeCapabilities()

Assume the FTP Server's capabilities if it does not support the FEAT command.

<a name='M-FluentFTP-Servers-FtpServerSpecificHandler-DetectFtpOSBySyst-FluentFTP-FtpClient-'></a>
### DetectFtpOSBySyst()

Detect the FTP Server based on the response to the SYST connection command.
Its a fallback method if the server did not send an identifying welcome message.

<a name='M-FluentFTP-Servers-FtpServerSpecificHandler-DetectFtpServer-FluentFTP-FtpClient,FluentFTP-FtpReply-'></a>
### DetectFtpServer()

Detect the FTP Server based on the welcome message sent by the server after getting the 220 connection command.
Its the primary method.

<a name='M-FluentFTP-Servers-FtpServerSpecificHandler-DetectFtpServerBySyst-FluentFTP-FtpClient-'></a>
### DetectFtpServerBySyst()

Detect the FTP Server based on the response to the SYST connection command.
Its a fallback method if the server did not send an identifying welcome message.

<a name='M-FluentFTP-Servers-FtpServerSpecificHandler-GetFeatures-FluentFTP-FtpClient,System-Collections-Generic-List{FluentFTP-FtpCapability},FluentFTP-FtpHashAlgorithm@,System-String[]-'></a>
### GetFeatures()

Populates the capabilities flags based on capabilities given in the list of strings.

<a name='M-FluentFTP-Servers-FtpServerSpecificHandler-IsAbsolutePath-FluentFTP-FtpClient,System-String-'></a>
### IsAbsolutePath()

Checks for server-specific absolute paths

<a name='M-FluentFTP-Servers-FtpServerSpecificHandler-SupportsRecursiveList-FluentFTP-FtpClient-'></a>
### SupportsRecursiveList()

Detect if your FTP server supports the recursive LIST command (LIST -R).
If you know for sure that this is supported, return true here.