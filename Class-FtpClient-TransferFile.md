## FtpClient.TransferFile()

<a name='M-FluentFTP-FtpClient-TransferFile'></a>
### TransferFile(sourcePath,remoteClient,remotePath,createRemoteDir,existsMode,verifyOptions,progress)

Transfer the specified file from the source FTP Server to the destination FTP Server using the FXP protocol.
High-level API that takes care of various edge cases internally.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| sourcePath | [String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the file on the source FTP Server |
| remoteClient | [FluentFTP.FtpClient](https://github.com/robinrodricks/FluentFTP/wiki/Class-FtpClient) | Valid FTP connection to the destination FTP Server |
| remotePath | [String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to destination file on the remote FTP Server |
| createRemoteDir | [Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Indicates if the folder should be created on the remote FTP Server |
| existsMode | [FluentFTP.FtpRemoteExists](#T-FluentFTP-FtpRemoteExists 'FluentFTP.FtpRemoteExists') | If the file exists on disk, should we skip it, resume the download or restart the download? |
| verifyOptions | [FluentFTP.FtpVerify](#T-FluentFTP-FtpVerify 'FluentFTP.FtpVerify') | Sets if checksum verification is required for a successful download and what to do if it fails verification (See Remarks) |
| progress | [Action{FluentFTP.FtpProgress}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Action 'System.Action{FluentFTP.FtpProgress}') | Provide a callback to track download progress. |

##### Remarks

If verification is enabled (All options other than [None](#F-FluentFTP-FtpVerify-None 'FluentFTP.FtpVerify.None')) the hash will be checked against the server.  If the server does not support
any hash algorithm, then verification is ignored.  If only [OnlyChecksum](#F-FluentFTP-FtpVerify-OnlyChecksum 'FluentFTP.FtpVerify.OnlyChecksum') is set then the return of this method depends on both a successful 
upload & verification.  Additionally, if any verify option is set and a retry is attempted then overwrite will automatically be set to true for subsequent attempts.




<a name='M-FluentFTP-FtpClient-TransferFileAsync'></a>
### TransferFileAsync(sourcePath,remoteClient,remotePath,createRemoteDir,existsMode,verifyOptions,progress,token)

Transfer the specified file from the source FTP Server to the destination FTP Server asynchronously using the FXP protocol.
High-level API that takes care of various edge cases internally.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| sourcePath | [String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the file on the source FTP Server |
| remoteClient | [FluentFTP.FtpClient](https://github.com/robinrodricks/FluentFTP/wiki/Class-FtpClient) | Valid FTP connection to the destination FTP Server |
| remotePath | [String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to destination file on the remote FTP Server |
| createRemoteDir | [Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Indicates if the folder should be created on the remote FTP Server |
| existsMode | [FluentFTP.FtpRemoteExists](#T-FluentFTP-FtpRemoteExists 'FluentFTP.FtpRemoteExists') | If the file exists on disk, should we skip it, resume the download or restart the download? |
| verifyOptions | [FluentFTP.FtpVerify](#T-FluentFTP-FtpVerify 'FluentFTP.FtpVerify') | Sets if checksum verification is required for a successful download and what to do if it fails verification (See Remarks) |
| progress | [IProgress{FluentFTP.FtpProgress}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IProgress 'System.IProgress{FluentFTP.FtpProgress}') | Provide a callback to track download progress. |
| token | [FluentFTP.FtpProgress](https://github.com/robinrodricks/FluentFTP/wiki/Class-FtpProgress) | The token that can be used to cancel the entire process |

##### Remarks

If verification is enabled (All options other than [None](#F-FluentFTP-FtpVerify-None 'FluentFTP.FtpVerify.None')) the hash will be checked against the server.  If the server does not support
any hash algorithm, then verification is ignored.  If only [OnlyChecksum](#F-FluentFTP-FtpVerify-OnlyChecksum 'FluentFTP.FtpVerify.OnlyChecksum') is set then the return of this method depends on both a successful 
upload & verification.  Additionally, if any verify option is set and a retry is attempted then overwrite will automatically be set to true for subsequent attempts.
