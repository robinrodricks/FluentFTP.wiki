## FtpFolderNameRule

Only accept folders that have the given name, or exclude folders of a given name.

<a name='M-FluentFTP-Rules-FtpFolderNameRule-#ctor-System-Boolean,System-Collections-Generic-IList{System-String}-'></a>
### new FtpFolderNameRule(whitelist,names)

Only accept folders that have the given name, or exclude folders of a given name.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| whitelist | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | If true, only folders of the given name are downloaded. If false, folders of the given name are excluded. |
| names | [System.Collections.Generic.IList{System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IList 'System.Collections.Generic.IList{System.String}') | The folder names to match |

<a name='F-FluentFTP-Rules-FtpFolderNameRule-Names'></a>
### Names

The folder names to match

<a name='F-FluentFTP-Rules-FtpFolderNameRule-Whitelist'></a>
### Whitelist

If true, only folders of the given name are downloaded. If false, folders of the given name are excluded.

<a name='M-FluentFTP-Rules-FtpFolderNameRule-IsAllowed-FluentFTP-FtpListItem-'></a>
### IsAllowed()

Checks if the folders has the given name, or exclude folders of the given name.