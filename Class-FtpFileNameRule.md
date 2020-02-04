## FtpFileNameRule

Only accept files that have the given name, or exclude files of a given name.

<a name='M-FluentFTP-Rules-FtpFileNameRule-#ctor-System-Boolean,System-Collections-Generic-IList{System-String}-'></a>
### #ctor(whitelist,names)

Only accept files that have the given name, or exclude files of a given name.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| whitelist | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | If true, only files of the given name are downloaded. If false, files of the given name are excluded. |
| names | [System.Collections.Generic.IList{System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IList 'System.Collections.Generic.IList{System.String}') | The files names to match |

<a name='F-FluentFTP-Rules-FtpFileNameRule-Names'></a>
### Names

The files names to match

<a name='F-FluentFTP-Rules-FtpFileNameRule-Whitelist'></a>
### Whitelist

If true, only files of the given name are downloaded. If false, files of the given name are excluded.

<a name='M-FluentFTP-Rules-FtpFileNameRule-IsAllowed-FluentFTP-FtpListItem-'></a>
### IsAllowed()

Checks if the files has the given name, or exclude files of the given name.