## FtpClient.FilePermissions



<a name='M-FluentFTP-FtpClient-GetFilePermissions-System-String-'></a>
### GetFilePermissions(path)

Retrieve the permissions of the given file/folder as an FtpListItem object with all "Permission" properties set.
Throws FtpCommandException if there is an issue.
Returns null if the server did not specify a permission value.
Use \`GetChmod\` if you required the integer value instead.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the item |




<a name='M-FluentFTP-FtpClient-GetFilePermissionsAsync-System-String,System-Threading-CancellationToken-'></a>
### GetFilePermissionsAsync(path,token)

Retrieve the permissions of the given file/folder as an FtpListItem object with all "Permission" properties set.
Throws FtpCommandException if there is an issue.
Returns null if the server did not specify a permission value.
Use \`GetChmod\` if you required the integer value instead.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the item |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |




<a name='M-FluentFTP-FtpClient-SetFilePermissions-System-String,System-Int32-'></a>
### SetFilePermissions(path,permissions)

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




<a name='M-FluentFTP-FtpClient-SetFilePermissions-System-String,FluentFTP-FtpPermission,FluentFTP-FtpPermission,FluentFTP-FtpPermission-'></a>
### SetFilePermissions(path,owner,group,other)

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




<a name='M-FluentFTP-FtpClient-SetFilePermissionsAsync-System-String,System-Int32,System-Threading-CancellationToken-'></a>
### SetFilePermissionsAsync(path,permissions,token)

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




<a name='M-FluentFTP-FtpClient-SetFilePermissionsAsync-System-String,FluentFTP-FtpPermission,FluentFTP-FtpPermission,FluentFTP-FtpPermission,System-Threading-CancellationToken-'></a>
### SetFilePermissionsAsync(path,owner,group,other,token)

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
