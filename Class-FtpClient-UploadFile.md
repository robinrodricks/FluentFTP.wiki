## FtpClient.UploadFile()



<a name='M-FluentFTP-FtpClient-UploadFile-System-String,System-String,FluentFTP-FtpRemoteExists,System-Boolean,FluentFTP-FtpVerify,System-Action{FluentFTP-FtpProgress}-'></a>
### UploadFile(localPath,remotePath,existsMode,createRemoteDir,verifyOptions,progress)

Uploads the specified file directly onto the server.
High-level API that takes care of various edge cases internally.
Supports very large files since it uploads data in chunks.

##### Returns

If true then the file was uploaded, false otherwise.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| localPath | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the file on the local file system |
| remotePath | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the file on the server |
| existsMode | [FluentFTP.FtpRemoteExists](#T-FluentFTP-FtpRemoteExists 'FluentFTP.FtpRemoteExists') | What to do if the file already exists? Skip, overwrite or append? Set this to  [NoCheck](#F-FluentFTP-FtpRemoteExists-NoCheck 'FluentFTP.FtpRemoteExists.NoCheck') for fastest performance 
but only if you are SURE that the files do not exist on the server. |
| createRemoteDir | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Create the remote directory if it does not exist. Slows down upload due to additional checks required. |
| verifyOptions | [FluentFTP.FtpVerify](#T-FluentFTP-FtpVerify 'FluentFTP.FtpVerify') | Sets if checksum verification is required for a successful upload and what to do if it fails verification (See Remarks) |
| progress | [System.Action{FluentFTP.FtpProgress}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Action 'System.Action{FluentFTP.FtpProgress}') | Provide a callback to track download progress. |

##### Remarks

If verification is enabled (All options other than [None](#F-FluentFTP-FtpVerify-None 'FluentFTP.FtpVerify.None')) the hash will be checked against the server.  If the server does not support
any hash algorithm, then verification is ignored.  If only [OnlyChecksum](#F-FluentFTP-FtpVerify-OnlyChecksum 'FluentFTP.FtpVerify.OnlyChecksum') is set then the return of this method depends on both a successful 
upload & verification.  Additionally, if any verify option is set and a retry is attempted the existsMode will automatically be set to [Overwrite](#F-FluentFTP-FtpRemoteExists-Overwrite 'FluentFTP.FtpRemoteExists.Overwrite').




<a name='M-FluentFTP-FtpClient-UploadFileAsync-System-String,System-String,FluentFTP-FtpRemoteExists,System-Boolean,FluentFTP-FtpVerify,System-IProgress{FluentFTP-FtpProgress},System-Threading-CancellationToken-'></a>
### UploadFileAsync(localPath,remotePath,existsMode,createRemoteDir,verifyOptions,token,progress)

Uploads the specified file directly onto the server asynchronously.
High-level API that takes care of various edge cases internally.
Supports very large files since it uploads data in chunks.

##### Returns

If true then the file was uploaded, false otherwise.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| localPath | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the file on the local file system |
| remotePath | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the file on the server |
| existsMode | [FluentFTP.FtpRemoteExists](#T-FluentFTP-FtpRemoteExists 'FluentFTP.FtpRemoteExists') | What to do if the file already exists? Skip, overwrite or append? Set this to  [NoCheck](#F-FluentFTP-FtpRemoteExists-NoCheck 'FluentFTP.FtpRemoteExists.NoCheck') for fastest performance
 but only if you are SURE that the files do not exist on the server. |
| createRemoteDir | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Create the remote directory if it does not exist. Slows down upload due to additional checks required. |
| verifyOptions | [FluentFTP.FtpVerify](#T-FluentFTP-FtpVerify 'FluentFTP.FtpVerify') | Sets if checksum verification is required for a successful upload and what to do if it fails verification (See Remarks) |
| token | [System.IProgress{FluentFTP.FtpProgress}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IProgress 'System.IProgress{FluentFTP.FtpProgress}') | The token that can be used to cancel the entire process. |
| progress | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Provide an implementation of IProgress to track upload progress. |

##### Remarks

If verification is enabled (All options other than [None](#F-FluentFTP-FtpVerify-None 'FluentFTP.FtpVerify.None')) the hash will be checked against the server.  If the server does not support
any hash algorithm, then verification is ignored.  If only [OnlyChecksum](#F-FluentFTP-FtpVerify-OnlyChecksum 'FluentFTP.FtpVerify.OnlyChecksum') is set then the return of this method depends on both a successful 
upload & verification.  Additionally, if any verify option is set and a retry is attempted the existsMode will automatically be set to [Overwrite](#F-FluentFTP-FtpRemoteExists-Overwrite 'FluentFTP.FtpRemoteExists.Overwrite').




<a name='M-FluentFTP-FtpClient-UploadFileInternal-System-IO-Stream,System-String,System-Boolean,FluentFTP-FtpRemoteExists,System-Boolean,System-Boolean,System-Action{FluentFTP-FtpProgress}-'></a>
### UploadFileInternal()

Upload the given stream to the server as a new file. Overwrites the file if it exists.
Writes data in chunks. Retries if server disconnects midway.




<a name='M-FluentFTP-FtpClient-UploadFileInternalAsync-System-IO-Stream,System-String,System-Boolean,FluentFTP-FtpRemoteExists,System-Boolean,System-Boolean,System-IProgress{FluentFTP-FtpProgress},System-Threading-CancellationToken-'></a>
### UploadFileInternalAsync()

Upload the given stream to the server as a new file asynchronously. Overwrites the file if it exists.
Writes data in chunks. Retries if server disconnects midway.

