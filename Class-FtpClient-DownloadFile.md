## FtpClient.DownloadFile()


<a name='M-FluentFTP-FtpClient-DownloadFile-System-String,System-String,FluentFTP-FtpLocalExists,FluentFTP-FtpVerify,System-Action{FluentFTP-FtpProgress}-'></a>
### DownloadFile(localPath,remotePath,existsMode,verifyOptions,progress)

Downloads the specified file onto the local file system.
High-level API that takes care of various edge cases internally.
Supports very large files since it downloads data in chunks.

##### Returns

If true then the file was downloaded, false otherwise.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| localPath | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the file on the local file system |
| remotePath | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the file on the server |
| existsMode | [FluentFTP.FtpLocalExists](#T-FluentFTP-FtpLocalExists 'FluentFTP.FtpLocalExists') | If the file exists on disk, should we skip it, resume the download or restart the download? |
| verifyOptions | [FluentFTP.FtpVerify](#T-FluentFTP-FtpVerify 'FluentFTP.FtpVerify') | Sets if checksum verification is required for a successful download and what to do if it fails verification (See Remarks) |
| progress | [System.Action{FluentFTP.FtpProgress}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Action 'System.Action{FluentFTP.FtpProgress}') | Provide a callback to track download progress. |

##### Remarks

If verification is enabled (All options other than [None](#F-FluentFTP-FtpVerify-None 'FluentFTP.FtpVerify.None')) the hash will be checked against the server.  If the server does not support
any hash algorithm, then verification is ignored.  If only [OnlyChecksum](#F-FluentFTP-FtpVerify-OnlyChecksum 'FluentFTP.FtpVerify.OnlyChecksum') is set then the return of this method depends on both a successful 
upload & verification.  Additionally, if any verify option is set and a retry is attempted then overwrite will automatically be set to true for subsequent attempts.




<a name='M-FluentFTP-FtpClient-DownloadFileAsync-System-String,System-String,FluentFTP-FtpLocalExists,FluentFTP-FtpVerify,System-IProgress{FluentFTP-FtpProgress},System-Threading-CancellationToken-'></a>
### DownloadFileAsync(localPath,remotePath,existsMode,verifyOptions,progress,token)

Downloads the specified file onto the local file system asynchronously.
High-level API that takes care of various edge cases internally.
Supports very large files since it downloads data in chunks.

##### Returns

If true then the file was downloaded, false otherwise.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| localPath | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the file on the local file system |
| remotePath | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the file on the server |
| existsMode | [FluentFTP.FtpLocalExists](#T-FluentFTP-FtpLocalExists 'FluentFTP.FtpLocalExists') | Overwrite if you want the local file to be overwritten if it already exists. Append will also create a new file if it dosen't exists |
| verifyOptions | [FluentFTP.FtpVerify](#T-FluentFTP-FtpVerify 'FluentFTP.FtpVerify') | Sets if checksum verification is required for a successful download and what to do if it fails verification (See Remarks) |
| progress | [System.IProgress{FluentFTP.FtpProgress}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IProgress 'System.IProgress{FluentFTP.FtpProgress}') | Provide an implementation of IProgress to track download progress. |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

##### Remarks

If verification is enabled (All options other than [None](#F-FluentFTP-FtpVerify-None 'FluentFTP.FtpVerify.None')) the hash will be checked against the server.  If the server does not support
any hash algorithm, then verification is ignored.  If only [OnlyChecksum](#F-FluentFTP-FtpVerify-OnlyChecksum 'FluentFTP.FtpVerify.OnlyChecksum') is set then the return of this method depends on both a successful 
upload & verification.  Additionally, if any verify option is set and a retry is attempted then overwrite will automatically be set to true for subsequent attempts.
