## FtpNonStopParser

<a name='M-FluentFTP-Helpers-Parsers-FtpNonStopParser-IsValid-FluentFTP-FtpClient,System-String[]-'></a>
### IsValid()

Checks if the given listing is a valid NonStop file listing

<a name='M-FluentFTP-Helpers-Parsers-FtpNonStopParser-Parse-FluentFTP-FtpClient,System-String-'></a>
### Parse(client,record)

Parses NonStop format listings

##### Returns

FtpListItem if the item is able to be parsed

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| client | [FluentFTP.FtpClient](https://github.com/robinrodricks/FluentFTP/wiki/Class-FtpClient) | The FTP client |
| record | [String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | A line from the listing |

<a name='M-FluentFTP-Helpers-Parsers-FtpNonStopParser-ParseDateTime-FluentFTP-FtpClient,System-String-'></a>
### ParseDateTime()

Parses the last modified date from NonStop format listings

<a name='M-FluentFTP-Helpers-Parsers-FtpNonStopParser-ParseDirAndFileSize-FluentFTP-FtpClient,System-String[],System-Boolean@,System-Int64@-'></a>
### ParseDirAndFileSize()

Parses the directory type and file size from NonStop format listings