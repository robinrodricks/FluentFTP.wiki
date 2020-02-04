## FtpClient.UploadFiles()



<a name='M-FluentFTP-FtpClient-UploadFiles-System-Collections-Generic-IEnumerable{System-String},System-String,FluentFTP-FtpRemoteExists,System-Boolean,FluentFTP-FtpVerify,FluentFTP-FtpError-'></a>
### UploadFiles(localPaths,remoteDir,existsMode,createRemoteDir,verifyOptions,errorHandling)

Uploads the given file paths to a single folder on the server.
All files are placed directly into the given folder regardless of their path on the local filesystem.
High-level API that takes care of various edge cases internally.
Supports very large files since it uploads data in chunks.
Faster than uploading single files with [](#o-UploadFile 'UploadFile') since it performs a single "file exists" check rather than one check per file.

##### Returns

The count of how many files were uploaded successfully. Affected when files are skipped when they already exist.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| localPaths | [System.Collections.Generic.IEnumerable{System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{System.String}') | The full or relative paths to the files on the local file system. Files can be from multiple folders. |
| remoteDir | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the directory that files will be uploaded on the server |
| existsMode | [FluentFTP.FtpRemoteExists](#T-FluentFTP-FtpRemoteExists 'FluentFTP.FtpRemoteExists') | What to do if the file already exists? Skip, overwrite or append? Set this to [NoCheck](#F-FluentFTP-FtpRemoteExists-NoCheck 'FluentFTP.FtpRemoteExists.NoCheck') for fastest performance,
 but only if you are SURE that the files do not exist on the server. |
| createRemoteDir | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Create the remote directory if it does not exist. |
| verifyOptions | [FluentFTP.FtpVerify](#T-FluentFTP-FtpVerify 'FluentFTP.FtpVerify') | Sets if checksum verification is required for a successful upload and what to do if it fails verification (See Remarks) |
| errorHandling | [FluentFTP.FtpError](#T-FluentFTP-FtpError 'FluentFTP.FtpError') | Used to determine how errors are handled |

##### Remarks

If verification is enabled (All options other than [None](#F-FluentFTP-FtpVerify-None 'FluentFTP.FtpVerify.None')) the hash will be checked against the server.  If the server does not support
any hash algorithm, then verification is ignored.  If only [OnlyChecksum](#F-FluentFTP-FtpVerify-OnlyChecksum 'FluentFTP.FtpVerify.OnlyChecksum') is set then the return of this method depends on both a successful 
upload & verification.  Additionally, if any verify option is set and a retry is attempted the existsMode will automatically be set to [Overwrite](#F-FluentFTP-FtpRemoteExists-Overwrite 'FluentFTP.FtpRemoteExists.Overwrite').
If [Throw](#F-FluentFTP-FtpVerify-Throw 'FluentFTP.FtpVerify.Throw') is set and [Throw](#F-FluentFTP-FtpError-Throw 'FluentFTP.FtpError.Throw') is , then individual verification errors will not cause an exception
to propagate from this method.




<a name='M-FluentFTP-FtpClient-UploadFiles-System-Collections-Generic-IEnumerable{System-IO-FileInfo},System-String,FluentFTP-FtpRemoteExists,System-Boolean,FluentFTP-FtpVerify,FluentFTP-FtpError-'></a>
### UploadFiles(localFiles,remoteDir,existsMode,createRemoteDir,verifyOptions,errorHandling)

Uploads the given file paths to a single folder on the server.
All files are placed directly into the given folder regardless of their path on the local filesystem.
High-level API that takes care of various edge cases internally.
Supports very large files since it uploads data in chunks.
Faster than uploading single files with [](#o-UploadFile 'UploadFile') since it performs a single "file exists" check rather than one check per file.

##### Returns

The count of how many files were downloaded successfully. When existing files are skipped, they are not counted.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| localFiles | [System.Collections.Generic.IEnumerable{System.IO.FileInfo}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{System.IO.FileInfo}') | Files to be uploaded |
| remoteDir | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the directory that files will be uploaded on the server |
| existsMode | [FluentFTP.FtpRemoteExists](#T-FluentFTP-FtpRemoteExists 'FluentFTP.FtpRemoteExists') | What to do if the file already exists? Skip, overwrite or append? Set this to FtpExists.None for fastest performance but only if you are SURE that the files do not exist on the server. |
| createRemoteDir | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Create the remote directory if it does not exist. |
| verifyOptions | [FluentFTP.FtpVerify](#T-FluentFTP-FtpVerify 'FluentFTP.FtpVerify') | Sets if checksum verification is required for a successful upload and what to do if it fails verification (See Remarks) |
| errorHandling | [FluentFTP.FtpError](#T-FluentFTP-FtpError 'FluentFTP.FtpError') | Used to determine how errors are handled |

##### Remarks

If verification is enabled (All options other than [None](#F-FluentFTP-FtpVerify-None 'FluentFTP.FtpVerify.None')) the hash will be checked against the server.  If the server does not support
any hash algorithm, then verification is ignored.  If only [OnlyChecksum](#F-FluentFTP-FtpVerify-OnlyChecksum 'FluentFTP.FtpVerify.OnlyChecksum') is set then the return of this method depends on both a successful 
upload & verification.  Additionally, if any verify option is set and a retry is attempted the existsMode will automatically be set to [Overwrite](#F-FluentFTP-FtpRemoteExists-Overwrite 'FluentFTP.FtpRemoteExists.Overwrite').
If [Throw](#F-FluentFTP-FtpVerify-Throw 'FluentFTP.FtpVerify.Throw') is set and [Throw](#F-FluentFTP-FtpError-Throw 'FluentFTP.FtpError.Throw') is , then individual verification errors will not cause an exception
to propagate from this method.




<a name='M-FluentFTP-FtpClient-UploadFilesAsync-System-Collections-Generic-IEnumerable{System-String},System-String,FluentFTP-FtpRemoteExists,System-Boolean,FluentFTP-FtpVerify,FluentFTP-FtpError,System-Threading-CancellationToken-'></a>
### UploadFilesAsync(localPaths,remoteDir,existsMode,createRemoteDir,verifyOptions,errorHandling,token)

Uploads the given file paths to a single folder on the server asynchronously.
All files are placed directly into the given folder regardless of their path on the local filesystem.
High-level API that takes care of various edge cases internally.
Supports very large files since it uploads data in chunks.
Faster than uploading single files with [](#o-UploadFile 'UploadFile') since it performs a single "file exists" check rather than one check per file.

##### Returns

The count of how many files were uploaded successfully. Affected when files are skipped when they already exist.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| localPaths | [System.Collections.Generic.IEnumerable{System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{System.String}') | The full or relative paths to the files on the local file system. Files can be from multiple folders. |
| remoteDir | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the directory that files will be uploaded on the server |
| existsMode | [FluentFTP.FtpRemoteExists](#T-FluentFTP-FtpRemoteExists 'FluentFTP.FtpRemoteExists') | What to do if the file already exists? Skip, overwrite or append? Set this to FtpExists.None for fastest performance but only if you are SURE that the files do not exist on the server. |
| createRemoteDir | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Create the remote directory if it does not exist. |
| verifyOptions | [FluentFTP.FtpVerify](#T-FluentFTP-FtpVerify 'FluentFTP.FtpVerify') | Sets if checksum verification is required for a successful upload and what to do if it fails verification (See Remarks) |
| errorHandling | [FluentFTP.FtpError](#T-FluentFTP-FtpError 'FluentFTP.FtpError') | Used to determine how errors are handled |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | The token that can be used to cancel the entire process |

##### Remarks

If verification is enabled (All options other than [None](#F-FluentFTP-FtpVerify-None 'FluentFTP.FtpVerify.None')) the hash will be checked against the server.  If the server does not support
any hash algorithm, then verification is ignored.  If only [OnlyChecksum](#F-FluentFTP-FtpVerify-OnlyChecksum 'FluentFTP.FtpVerify.OnlyChecksum') is set then the return of this method depends on both a successful 
upload & verification.  Additionally, if any verify option is set and a retry is attempted the existsMode will automatically be set to [Overwrite](#F-FluentFTP-FtpRemoteExists-Overwrite 'FluentFTP.FtpRemoteExists.Overwrite').
If [Throw](#F-FluentFTP-FtpVerify-Throw 'FluentFTP.FtpVerify.Throw') is set and [Throw](#F-FluentFTP-FtpError-Throw 'FluentFTP.FtpError.Throw') is , then individual verification errors will not cause an exception
to propagate from this method.
