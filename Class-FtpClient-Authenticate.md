## FtpClient.Authenticate()

<a name='M-FluentFTP-FtpClient-Authenticate'></a>
### Authenticate()

Performs a login on the server. This method is overridable so
that the login procedure can be changed to support, for example,
a FTP proxy.

<a name='M-FluentFTP-FtpClient-Authenticate-System-String,System-String-'></a>
### Authenticate()

Performs a login on the server. This method is overridable so
that the login procedure can be changed to support, for example,
a FTP proxy.

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [FluentFTP.FtpAuthenticationException](https://github.com/robinrodricks/FluentFTP/wiki/Class-FtpAuthenticationException) | On authentication failures |

##### Remarks

To handle authentication failures without retries, catch FtpAuthenticationException.

<a name='M-FluentFTP-FtpClient-AuthenticateAsync-System-Threading-CancellationToken-'></a>
### AuthenticateAsync()

Performs a login on the server. This method is overridable so
that the login procedure can be changed to support, for example,
a FTP proxy.

<a name='M-FluentFTP-FtpClient-AuthenticateAsync-System-String,System-String,System-Threading-CancellationToken-'></a>
### AuthenticateAsync()

Performs a login on the server. This method is overridable so
that the login procedure can be changed to support, for example,
a FTP proxy.

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [FluentFTP.FtpAuthenticationException](https://github.com/robinrodricks/FluentFTP/wiki/Class-FtpAuthenticationException) | On authentication failures |

##### Remarks

To handle authentication failures without retries, catch FtpAuthenticationException.
