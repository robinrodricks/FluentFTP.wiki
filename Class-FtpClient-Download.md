## FtpClient.Download()



<a name='M-FluentFTP-FtpClient-Download-System-IO-Stream,System-String,System-Int64,System-Action{FluentFTP-FtpProgress}-'></a>
### Download(outStream,remotePath,restartPosition,progress)

Downloads the specified file into the specified stream.
High-level API that takes care of various edge cases internally.
Supports very large files since it downloads data in chunks.

##### Returns

If true then the file was downloaded, false otherwise.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| outStream | [IO.Stream](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.Stream 'System.IO.Stream') | The stream that the file will be written to. Provide a new MemoryStream if you only want to read the file into memory. |
| remotePath | [String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the file on the server |
| restartPosition | [Int64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int64 'System.Int64') | The size of the existing file in bytes, or 0 if unknown. The download restarts from this byte index. |
| progress | [Action{FluentFTP.FtpProgress}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Action 'System.Action{FluentFTP.FtpProgress}') | Provide a callback to track download progress. |




<a name='M-FluentFTP-FtpClient-Download-System-Byte[]@,System-String,System-Int64,System-Action{FluentFTP-FtpProgress}-'></a>
### Download(outBytes,remotePath,restartPosition,progress)

Downloads the specified file and return the raw byte array.
High-level API that takes care of various edge cases internally.
Supports very large files since it downloads data in chunks.

##### Returns

If true then the file was downloaded, false otherwise.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| outBytes | [Byte[]@](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte[]@ 'System.Byte[]@') | The variable that will receive the bytes. |
| remotePath | [String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the file on the server |
| restartPosition | [Int64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int64 'System.Int64') | The size of the existing file in bytes, or 0 if unknown. The download restarts from this byte index. |
| progress | [Action{FluentFTP.FtpProgress}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Action 'System.Action{FluentFTP.FtpProgress}') | Provide a callback to track download progress. |




<a name='M-FluentFTP-FtpClient-DownloadAsync-System-IO-Stream,System-String,System-Int64,System-IProgress{FluentFTP-FtpProgress},System-Threading-CancellationToken-'></a>
### DownloadAsync(outStream,remotePath,restartPosition,token,progress)

Downloads the specified file into the specified stream asynchronously .
High-level API that takes care of various edge cases internally.
Supports very large files since it downloads data in chunks.

##### Returns

If true then the file was downloaded, false otherwise.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| outStream | [IO.Stream](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.Stream 'System.IO.Stream') | The stream that the file will be written to. Provide a new MemoryStream if you only want to read the file into memory. |
| remotePath | [String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the file on the server |
| restartPosition | [Int64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int64 'System.Int64') | The size of the existing file in bytes, or 0 if unknown. The download restarts from this byte index. |
| token | [IProgress{FluentFTP.FtpProgress}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IProgress 'System.IProgress{FluentFTP.FtpProgress}') | The token to monitor cancellation requests |
| progress | [CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:CancellationToken 'CancellationToken') | Provide an implementation of IProgress to track download progress. |




<a name='M-FluentFTP-FtpClient-DownloadAsync-System-String,System-Int64,System-IProgress{FluentFTP-FtpProgress},System-Threading-CancellationToken-'></a>
### DownloadAsync(remotePath,restartPosition,token,progress)

Downloads the specified file and return the raw byte array.
High-level API that takes care of various edge cases internally.
Supports very large files since it downloads data in chunks.

##### Returns

A byte array containing the contents of the downloaded file if successful, otherwise null.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| remotePath | [String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the file on the server |
| restartPosition | [Int64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int64 'System.Int64') | The size of the existing file in bytes, or 0 if unknown. The download restarts from this byte index. |
| token | [IProgress{FluentFTP.FtpProgress}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IProgress 'System.IProgress{FluentFTP.FtpProgress}') | The token to monitor cancellation requests |
| progress | [CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:CancellationToken 'CancellationToken') | Provide an implementation of IProgress to track download progress. |




<a name='M-FluentFTP-FtpClient-DownloadAsync-System-String,System-Threading-CancellationToken-'></a>
### DownloadAsync(remotePath,token)

Downloads the specified file into the specified stream asynchronously .
High-level API that takes care of various edge cases internally.
Supports very large files since it downloads data in chunks.

##### Returns

A byte array containing the contents of the downloaded file if successful, otherwise null.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| remotePath | [String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the file on the server |
| token | [CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:CancellationToken 'CancellationToken') | Cancellation Token |
