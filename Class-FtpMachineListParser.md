## FtpMachineListParser

<a name='M-FluentFTP-Helpers-Parsers-FtpMachineListParser-Parse-System-String,System-Collections-Generic-List{FluentFTP-FtpCapability},FluentFTP-FtpClient-'></a>
### Parse(record,capabilities,client)

Parses MLSD/MLST format listings

##### Returns

FtpListItem if the item is able to be parsed

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| record | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | A line from the listing |
| capabilities | [System.Collections.Generic.List{FluentFTP.FtpCapability}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.List 'System.Collections.Generic.List{FluentFTP.FtpCapability}') | Server capabilities |
| client | [FluentFTP.FtpClient](#T-FluentFTP-FtpClient 'FluentFTP.FtpClient') | The FTP client |

<a name='M-FluentFTP-Helpers-Parsers-FtpMachineListParser-ParseDateTime-System-String,FluentFTP-FtpListItem,FluentFTP-FtpClient-'></a>
### ParseDateTime()

Parses the date modified field from MLSD/MLST format listings

<a name='M-FluentFTP-Helpers-Parsers-FtpMachineListParser-ParseFileSize-System-String,FluentFTP-FtpListItem-'></a>
### ParseFileSize()

Parses the file size field from MLSD/MLST format listings

<a name='M-FluentFTP-Helpers-Parsers-FtpMachineListParser-ParsePermissions-System-String,FluentFTP-FtpListItem-'></a>
### ParsePermissions()

Parses the permissions from MLSD/MLST format listings