## FtpClient.DownloadDirectory()


<a name='M-FluentFTP-FtpClient-DownloadDirectory-System-String,System-String,FluentFTP-FtpFolderSyncMode,FluentFTP-FtpLocalExists,FluentFTP-FtpVerify,System-Collections-Generic-List{FluentFTP-Rules-FtpRule},System-Action{FluentFTP-FtpProgress}-'></a>
### DownloadDirectory(localFolder,remoteFolder,mode,existsMode,verifyOptions,rules,progress)

Downloads the specified directory onto the local file system.

In _Mirror_ mode, we will download missing files, and delete any extra files from disk that are not present on the server. This is very useful when creating an exact local backup of an FTP directory.

In _Update_ mode, we will only download missing files and preserve any extra files on disk. This is useful when you want to simply download missing files from an FTP directory.

Only downloads the files and folders matching all the rules provided, if any.
All exceptions during downloading are caught, and the exception is stored in the related FtpResult object.

##### Returns

Returns a listing of all the remote files, indicating if they were downloaded, skipped or overwritten.
Returns a blank list if nothing was transfered. Never returns null.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| localFolder | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full path of the local folder on disk to download into. It is created if it does not exist. |
| remoteFolder | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full path of the remote FTP folder that you want to download. If it does not exist, an empty result list is returned. |
| mode | [FluentFTP.FtpFolderSyncMode](#T-FluentFTP-FtpFolderSyncMode 'FluentFTP.FtpFolderSyncMode') | Mirror or Update mode, as explained above |
| existsMode | [FluentFTP.FtpLocalExists](#T-FluentFTP-FtpLocalExists 'FluentFTP.FtpLocalExists') | If the file exists on disk, should we skip it, resume the download or restart the download? |
| verifyOptions | [FluentFTP.FtpVerify](#T-FluentFTP-FtpVerify 'FluentFTP.FtpVerify') | Sets if checksum verification is required for a successful download and what to do if it fails verification (See Remarks) |
| rules | [System.Collections.Generic.List{FluentFTP.Rules.FtpRule}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.List 'System.Collections.Generic.List{FluentFTP.Rules.FtpRule}') | Only files and folders that pass all these rules are downloaded, and the files that don't pass are skipped. In the Mirror mode, the files that fail the rules are also deleted from the local folder. |
| progress | [System.Action{FluentFTP.FtpProgress}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Action 'System.Action{FluentFTP.FtpProgress}') | Provide a callback to track download progress. |

##### Remarks

If verification is enabled (All options other than [None](#F-FluentFTP-FtpVerify-None 'FluentFTP.FtpVerify.None')) the hash will be checked against the server.  If the server does not support
any hash algorithm, then verification is ignored.  If only [OnlyChecksum](#F-FluentFTP-FtpVerify-OnlyChecksum 'FluentFTP.FtpVerify.OnlyChecksum') is set then the return of this method depends on both a successful 
upload & verification.  Additionally, if any verify option is set and a retry is attempted then overwrite will automatically switch to true for subsequent attempts.
If [Throw](#F-FluentFTP-FtpVerify-Throw 'FluentFTP.FtpVerify.Throw') is set and [Throw](#F-FluentFTP-FtpError-Throw 'FluentFTP.FtpError.Throw') is , then individual verification errors will not cause an exception
to propagate from this method.




<a name='M-FluentFTP-FtpClient-DownloadDirectoryAsync-System-String,System-String,FluentFTP-FtpFolderSyncMode,FluentFTP-FtpLocalExists,FluentFTP-FtpVerify,System-Collections-Generic-List{FluentFTP-Rules-FtpRule},System-IProgress{FluentFTP-FtpProgress},System-Threading-CancellationToken-'></a>
### DownloadDirectoryAsync(localFolder,remoteFolder,mode,existsMode,verifyOptions,rules,progress,token)

Downloads the specified directory onto the local file system.

In _Mirror_ mode, we will download missing files, and delete any extra files from disk that are not present on the server. This is very useful when creating an exact local backup of an FTP directory.

In _Update_ mode, we will only download missing files and preserve any extra files on disk. This is useful when you want to simply download missing files from an FTP directory.
Only downloads the files and folders matching all the rules provided, if any.
All exceptions during downloading are caught, and the exception is stored in the related FtpResult object.

##### Returns

Returns a listing of all the remote files, indicating if they were downloaded, skipped or overwritten.
Returns a blank list if nothing was transfered. Never returns null.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| localFolder | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full path of the local folder on disk to download into. It is created if it does not exist. |
| remoteFolder | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full path of the remote FTP folder that you want to download. If it does not exist, an empty result list is returned. |
| mode | [FluentFTP.FtpFolderSyncMode](#T-FluentFTP-FtpFolderSyncMode 'FluentFTP.FtpFolderSyncMode') | Mirror or Update mode, as explained above |
| existsMode | [FluentFTP.FtpLocalExists](#T-FluentFTP-FtpLocalExists 'FluentFTP.FtpLocalExists') | If the file exists on disk, should we skip it, resume the download or restart the download? |
| verifyOptions | [FluentFTP.FtpVerify](#T-FluentFTP-FtpVerify 'FluentFTP.FtpVerify') | Sets if checksum verification is required for a successful download and what to do if it fails verification (See Remarks) |
| rules | [System.Collections.Generic.List{FluentFTP.Rules.FtpRule}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.List 'System.Collections.Generic.List{FluentFTP.Rules.FtpRule}') | Only files and folders that pass all these rules are downloaded, and the files that don't pass are skipped. In the Mirror mode, the files that fail the rules are also deleted from the local folder. |
| progress | [System.IProgress{FluentFTP.FtpProgress}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IProgress 'System.IProgress{FluentFTP.FtpProgress}') | Provide an implementation of IProgress to track upload progress. |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | The token that can be used to cancel the entire process |

##### Remarks

If verification is enabled (All options other than [None](#F-FluentFTP-FtpVerify-None 'FluentFTP.FtpVerify.None')) the hash will be checked against the server.  If the server does not support
any hash algorithm, then verification is ignored.  If only [OnlyChecksum](#F-FluentFTP-FtpVerify-OnlyChecksum 'FluentFTP.FtpVerify.OnlyChecksum') is set then the return of this method depends on both a successful 
upload & verification.  Additionally, if any verify option is set and a retry is attempted then overwrite will automatically switch to true for subsequent attempts.
If [Throw](#F-FluentFTP-FtpVerify-Throw 'FluentFTP.FtpVerify.Throw') is set and [Throw](#F-FluentFTP-FtpError-Throw 'FluentFTP.FtpError.Throw') is , then individual verification errors will not cause an exception
to propagate from this method.

