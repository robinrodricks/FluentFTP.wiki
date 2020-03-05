## FtpIBMParser

<a name='M-FluentFTP-Helpers-Parsers-FtpIBMParser-IsValid-FluentFTP-FtpClient,System-String[]-'></a>
### IsValid()

Checks if the given listing is a valid IBM OS/400 file listing

<a name='M-FluentFTP-Helpers-Parsers-FtpIBMParser-Parse-FluentFTP-FtpClient,System-String-'></a>
### Parse(client,record)

Parses IBM OS/400 format listings

##### Returns

FtpListItem if the item is able to be parsed

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| client | [FluentFTP.FtpClient](https://github.com/robinrodricks/FluentFTP/wiki/Class-FtpClient) | The FTP client |
| record | [String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | A line from the listing |

<a name='M-FluentFTP-Helpers-Parsers-FtpIBMParser-ParseDateTime-FluentFTP-FtpClient,System-String-'></a>
### ParseDateTime()

Parses the last modified date from IBM OS/400 format listings