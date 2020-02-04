## FtpClient.DownloadFiles()


<a name='M-FluentFTP-FtpClient-DownloadFiles-System-String,System-Collections-Generic-IEnumerable{System-String},FluentFTP-FtpLocalExists,FluentFTP-FtpVerify,FluentFTP-FtpError-'></a>
### DownloadFiles(localDir,remotePaths,existsMode,verifyOptions,errorHandling)

Downloads the specified files into a local single directory.
High-level API that takes care of various edge cases internally.
Supports very large files since it downloads data in chunks.
Same speed as [](#o-DownloadFile 'DownloadFile').

##### Returns

The count of how many files were downloaded successfully. When existing files are skipped, they are not counted.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| localDir | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the directory that files will be downloaded into. |
| remotePaths | [System.Collections.Generic.IEnumerable{System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{System.String}') | The full or relative paths to the files on the server |
| existsMode | [FluentFTP.FtpLocalExists](#T-FluentFTP-FtpLocalExists 'FluentFTP.FtpLocalExists') | If the file exists on disk, should we skip it, resume the download or restart the download? |
| verifyOptions | [FluentFTP.FtpVerify](#T-FluentFTP-FtpVerify 'FluentFTP.FtpVerify') | Sets if checksum verification is required for a successful download and what to do if it fails verification (See Remarks) |
| errorHandling | [FluentFTP.FtpError](#T-FluentFTP-FtpError 'FluentFTP.FtpError') | Used to determine how errors are handled |

##### Remarks

If verification is enabled (All options other than [None](#F-FluentFTP-FtpVerify-None 'FluentFTP.FtpVerify.None')) the hash will be checked against the server.  If the server does not support
any hash algorithm, then verification is ignored.  If only [OnlyChecksum](#F-FluentFTP-FtpVerify-OnlyChecksum 'FluentFTP.FtpVerify.OnlyChecksum') is set then the return of this method depends on both a successful 
upload & verification.  Additionally, if any verify option is set and a retry is attempted then overwrite will automatically switch to true for subsequent attempts.
If [Throw](#F-FluentFTP-FtpVerify-Throw 'FluentFTP.FtpVerify.Throw') is set and [Throw](#F-FluentFTP-FtpError-Throw 'FluentFTP.FtpError.Throw') is , then individual verification errors will not cause an exception
to propagate from this method.




<a name='M-FluentFTP-FtpClient-DownloadFilesAsync-System-String,System-Collections-Generic-IEnumerable{System-String},FluentFTP-FtpLocalExists,FluentFTP-FtpVerify,FluentFTP-FtpError,System-Threading-CancellationToken-'></a>
### DownloadFilesAsync(localDir,remotePaths,existsMode,verifyOptions,errorHandling,token)

Downloads the specified files into a local single directory.
High-level API that takes care of various edge cases internally.
Supports very large files since it downloads data in chunks.
Same speed as [](#o-DownloadFile 'DownloadFile').

##### Returns

The count of how many files were downloaded successfully. When existing files are skipped, they are not counted.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| localDir | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the directory that files will be downloaded. |
| remotePaths | [System.Collections.Generic.IEnumerable{System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{System.String}') | The full or relative paths to the files on the server |
| existsMode | [FluentFTP.FtpLocalExists](#T-FluentFTP-FtpLocalExists 'FluentFTP.FtpLocalExists') | Overwrite if you want the local file to be overwritten if it already exists. Append will also create a new file if it dosen't exists |
| verifyOptions | [FluentFTP.FtpVerify](#T-FluentFTP-FtpVerify 'FluentFTP.FtpVerify') | Sets if checksum verification is required for a successful download and what to do if it fails verification (See Remarks) |
| errorHandling | [FluentFTP.FtpError](#T-FluentFTP-FtpError 'FluentFTP.FtpError') | Used to determine how errors are handled |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | The token that can be used to cancel the entire process |

##### Remarks

If verification is enabled (All options other than [None](#F-FluentFTP-FtpVerify-None 'FluentFTP.FtpVerify.None')) the hash will be checked against the server.  If the server does not support
any hash algorithm, then verification is ignored.  If only [OnlyChecksum](#F-FluentFTP-FtpVerify-OnlyChecksum 'FluentFTP.FtpVerify.OnlyChecksum') is set then the return of this method depends on both a successful 
upload & verification.  Additionally, if any verify option is set and a retry is attempted then overwrite will automatically be set to true for subsequent attempts.
If [Throw](#F-FluentFTP-FtpVerify-Throw 'FluentFTP.FtpVerify.Throw') is set and [Throw](#F-FluentFTP-FtpError-Throw 'FluentFTP.FtpError.Throw') is , then individual verification errors will not cause an exception
to propagate from this method.




