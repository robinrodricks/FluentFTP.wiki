## FtpClient.CompareFile()


<a name='M-FluentFTP-FtpClient-CompareFile'></a>
### CompareFile(localPath,remotePath,options)

Compare the specified local file with the remote file on the FTP server using various kinds of quick equality checks.
In Auto mode, the file size and checksum are compared.
Comparing the checksum of a file is a quick way to check if the contents of the files are exactly equal without downloading a copy of the file.
You can use the option flags to compare any combination of: file size, checksum, date modified.

##### Returns

An [FtpCompareResult](https://github.com/robinrodricks/FluentFTP/wiki/Enum-FtpCompareResult) containing the result of the comparison.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| localPath | [String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the file on the local file system |
| remotePath | [String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the file on the server |
| options | [FluentFTP.FtpCompareOption](https://github.com/robinrodricks/FluentFTP/wiki/Enum-FtpCompareOption) | Types of equality checks to perform. Use Auto to compare file size and checksum. |

<a name='M-FluentFTP-FtpClient-CompareFileAsync'></a>
### CompareFileAsync(localPath,remotePath,options,token)

Compare the specified local file with the remote file on the FTP server using various kinds of quick equality checks.
In Auto mode, the file size and checksum are compared.
Comparing the checksum of a file is a quick way to check if the contents of the files are exactly equal without downloading a copy of the file.
You can use the option flags to compare any combination of: file size, checksum, date modified.

##### Returns

An [FtpCompareResult](https://github.com/robinrodricks/FluentFTP/wiki/Enum-FtpCompareResult) containing the result of the comparison.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| localPath | [String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the file on the local file system |
| remotePath | [String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the file on the server |
| options | [FluentFTP.FtpCompareOption](https://github.com/robinrodricks/FluentFTP/wiki/Enum-FtpCompareOption) | Types of equality checks to perform. Use Auto to compare file size and checksum. |
| token | [CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:CancellationToken 'CancellationToken') | The token that can be used to cancel the entire process |
