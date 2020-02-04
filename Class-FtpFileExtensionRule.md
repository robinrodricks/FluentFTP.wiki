## FtpFileExtensionRule

Only accept files that have the given extension, or exclude files of a given extension.

<a name='M-FluentFTP-Rules-FtpFileExtensionRule-#ctor-System-Boolean,System-Collections-Generic-IList{System-String}-'></a>
### #ctor(whitelist,exts)

Only accept files that have the given extension, or exclude files of a given extension.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| whitelist | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | If true, only files of the given extension are downloaded. If false, files of the given extension are excluded. |
| exts | [System.Collections.Generic.IList{System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IList 'System.Collections.Generic.IList{System.String}') | The extensions to match |

<a name='F-FluentFTP-Rules-FtpFileExtensionRule-Exts'></a>
### Exts

The extensions to match

<a name='F-FluentFTP-Rules-FtpFileExtensionRule-Whitelist'></a>
### Whitelist

If true, only files of the given extension are downloaded. If false, files of the given extension are excluded.

<a name='M-FluentFTP-Rules-FtpFileExtensionRule-IsAllowed-FluentFTP-FtpListItem-'></a>
### IsAllowed()

Checks if the files has the given extension, or exclude files of the given extension.