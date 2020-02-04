## FtpClient.Upload()


<a name='M-FluentFTP-FtpClient-Upload-System-IO-Stream,System-String,FluentFTP-FtpRemoteExists,System-Boolean,System-Action{FluentFTP-FtpProgress}-'></a>
### Upload(fileStream,remotePath,existsMode,createRemoteDir,progress)

Uploads the specified stream as a file onto the server.
High-level API that takes care of various edge cases internally.
Supports very large files since it uploads data in chunks.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| fileStream | [System.IO.Stream](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.Stream 'System.IO.Stream') | The full data of the file, as a stream |
| remotePath | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the file on the server |
| existsMode | [FluentFTP.FtpRemoteExists](#T-FluentFTP-FtpRemoteExists 'FluentFTP.FtpRemoteExists') | What to do if the file already exists? Skip, overwrite or append? Set this to [NoCheck](#F-FluentFTP-FtpRemoteExists-NoCheck 'FluentFTP.FtpRemoteExists.NoCheck') for fastest performance
but only if you are SURE that the files do not exist on the server. |
| createRemoteDir | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Create the remote directory if it does not exist. Slows down upload due to additional checks required. |
| progress | [System.Action{FluentFTP.FtpProgress}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Action 'System.Action{FluentFTP.FtpProgress}') | Provide a callback to track upload progress. |




<a name='M-FluentFTP-FtpClient-Upload-System-Byte[],System-String,FluentFTP-FtpRemoteExists,System-Boolean,System-Action{FluentFTP-FtpProgress}-'></a>
### Upload(fileData,remotePath,existsMode,createRemoteDir,progress)

Uploads the specified byte array as a file onto the server.
High-level API that takes care of various edge cases internally.
Supports very large files since it uploads data in chunks.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| fileData | [System.Byte[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte[] 'System.Byte[]') | The full data of the file, as a byte array |
| remotePath | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the file on the server |
| existsMode | [FluentFTP.FtpRemoteExists](#T-FluentFTP-FtpRemoteExists 'FluentFTP.FtpRemoteExists') | What to do if the file already exists? Skip, overwrite or append? Set this to [NoCheck](#F-FluentFTP-FtpRemoteExists-NoCheck 'FluentFTP.FtpRemoteExists.NoCheck') for fastest performance 
but only if you are SURE that the files do not exist on the server. |
| createRemoteDir | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Create the remote directory if it does not exist. Slows down upload due to additional checks required. |
| progress | [System.Action{FluentFTP.FtpProgress}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Action 'System.Action{FluentFTP.FtpProgress}') | Provide a callback to track upload progress. |




<a name='M-FluentFTP-FtpClient-UploadAsync-System-IO-Stream,System-String,FluentFTP-FtpRemoteExists,System-Boolean,System-IProgress{FluentFTP-FtpProgress},System-Threading-CancellationToken-'></a>
### UploadAsync(fileStream,remotePath,existsMode,createRemoteDir,token,progress)

Uploads the specified stream as a file onto the server asynchronously.
High-level API that takes care of various edge cases internally.
Supports very large files since it uploads data in chunks.

##### Returns

If true then the file was uploaded, false otherwise.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| fileStream | [System.IO.Stream](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.Stream 'System.IO.Stream') | The full data of the file, as a stream |
| remotePath | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the file on the server |
| existsMode | [FluentFTP.FtpRemoteExists](#T-FluentFTP-FtpRemoteExists 'FluentFTP.FtpRemoteExists') | What to do if the file already exists? Skip, overwrite or append? Set this to [NoCheck](#F-FluentFTP-FtpRemoteExists-NoCheck 'FluentFTP.FtpRemoteExists.NoCheck') for fastest performance,
 but only if you are SURE that the files do not exist on the server. |
| createRemoteDir | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Create the remote directory if it does not exist. Slows down upload due to additional checks required. |
| token | [System.IProgress{FluentFTP.FtpProgress}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IProgress 'System.IProgress{FluentFTP.FtpProgress}') | The token that can be used to cancel the entire process. |
| progress | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Provide an implementation of IProgress to track upload progress. |




<a name='M-FluentFTP-FtpClient-UploadAsync-System-Byte[],System-String,FluentFTP-FtpRemoteExists,System-Boolean,System-IProgress{FluentFTP-FtpProgress},System-Threading-CancellationToken-'></a>
### UploadAsync(fileData,remotePath,existsMode,createRemoteDir,token,progress)

Uploads the specified byte array as a file onto the server asynchronously.
High-level API that takes care of various edge cases internally.
Supports very large files since it uploads data in chunks.

##### Returns

If true then the file was uploaded, false otherwise.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| fileData | [System.Byte[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte[] 'System.Byte[]') | The full data of the file, as a byte array |
| remotePath | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the file on the server |
| existsMode | [FluentFTP.FtpRemoteExists](#T-FluentFTP-FtpRemoteExists 'FluentFTP.FtpRemoteExists') | What to do if the file already exists? Skip, overwrite or append? Set this to [NoCheck](#F-FluentFTP-FtpRemoteExists-NoCheck 'FluentFTP.FtpRemoteExists.NoCheck') for fastest performance,
 but only if you are SURE that the files do not exist on the server. |
| createRemoteDir | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Create the remote directory if it does not exist. Slows down upload due to additional checks required. |
| token | [System.IProgress{FluentFTP.FtpProgress}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IProgress 'System.IProgress{FluentFTP.FtpProgress}') | The token that can be used to cancel the entire process. |
| progress | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Provide an implementation of IProgress to track upload progress. |
