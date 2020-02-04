## FtpClient.Chmod()


<a name='M-FluentFTP-FtpClient-Chmod-System-String,System-Int32-'></a>
### Chmod(path,permissions)

Modify the permissions of the given file/folder.
Only works on *NIX systems, and not on Windows/IIS servers.
Only works if the FTP server supports the SITE CHMOD command
(requires the CHMOD extension to be installed and enabled).
Throws FtpCommandException if there is an issue.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the item |
| permissions | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The permissions in CHMOD format |




<a name='M-FluentFTP-FtpClient-Chmod-System-String,FluentFTP-FtpPermission,FluentFTP-FtpPermission,FluentFTP-FtpPermission-'></a>
### Chmod(path,owner,group,other)

Modify the permissions of the given file/folder.
Only works on *NIX systems, and not on Windows/IIS servers.
Only works if the FTP server supports the SITE CHMOD command
(requires the CHMOD extension to be installed and enabled).
Throws FtpCommandException if there is an issue.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the item |
| owner | [FluentFTP.FtpPermission](#T-FluentFTP-FtpPermission 'FluentFTP.FtpPermission') | The owner permissions |
| group | [FluentFTP.FtpPermission](#T-FluentFTP-FtpPermission 'FluentFTP.FtpPermission') | The group permissions |
| other | [FluentFTP.FtpPermission](#T-FluentFTP-FtpPermission 'FluentFTP.FtpPermission') | The other permissions |




<a name='M-FluentFTP-FtpClient-ChmodAsync-System-String,System-Int32,System-Threading-CancellationToken-'></a>
### ChmodAsync(path,permissions,token)

Modify the permissions of the given file/folder.
Only works on *NIX systems, and not on Windows/IIS servers.
Only works if the FTP server supports the SITE CHMOD command
(requires the CHMOD extension to be installed and enabled).
Throws FtpCommandException if there is an issue.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the item |
| permissions | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The permissions in CHMOD format |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |




<a name='M-FluentFTP-FtpClient-ChmodAsync-System-String,FluentFTP-FtpPermission,FluentFTP-FtpPermission,FluentFTP-FtpPermission,System-Threading-CancellationToken-'></a>
### ChmodAsync(path,owner,group,other,token)

Modify the permissions of the given file/folder.
Only works on *NIX systems, and not on Windows/IIS servers.
Only works if the FTP server supports the SITE CHMOD command
(requires the CHMOD extension to be installed and enabled).
Throws FtpCommandException if there is an issue.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the item |
| owner | [FluentFTP.FtpPermission](#T-FluentFTP-FtpPermission 'FluentFTP.FtpPermission') | The owner permissions |
| group | [FluentFTP.FtpPermission](#T-FluentFTP-FtpPermission 'FluentFTP.FtpPermission') | The group permissions |
| other | [FluentFTP.FtpPermission](#T-FluentFTP-FtpPermission 'FluentFTP.FtpPermission') | The other permissions |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |






<a name='M-FluentFTP-FtpClient-GetChmod-System-String-'></a>
### GetChmod(path)

Retrieve the permissions of the given file/folder as an integer in the CHMOD format.
Throws FtpCommandException if there is an issue.
Returns 0 if the server did not specify a permission value.
Use \`GetFilePermissions\` if you required the permissions in the FtpPermission format.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the item |




<a name='M-FluentFTP-FtpClient-GetChmodAsync-System-String,System-Threading-CancellationToken-'></a>
### GetChmodAsync(path,token)

Retrieve the permissions of the given file/folder as an integer in the CHMOD format.
Throws FtpCommandException if there is an issue.
Returns 0 if the server did not specify a permission value.
Use \`GetFilePermissions\` if you required the permissions in the FtpPermission format.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the item |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |



