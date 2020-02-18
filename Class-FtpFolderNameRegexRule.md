## FtpFolderRegexRule `type`

Only accept folders whose names match the given regular expression(s), or exclude folders that match.

<a name='M-FluentFTP-Rules-FtpFolderRegexRule-#ctor-System-Boolean,System-Collections-Generic-IList{System-String}-'></a>
### new FtpFolderNameRegexRule(whitelist,regexPatterns) `constructor`

Only accept items that one of the supplied regex pattern.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| whitelist | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | If true, only folders where one of the supplied regex pattern matches are uploaded or downloaded. If false, folders where one of the supplied regex pattern matches are excluded. |
| regexPatterns | [System.Collections.Generic.IList{System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IList 'System.Collections.Generic.IList{System.String}') | The list of regex patterns to match. Only valid patterns are accepted and stored. If none of the patterns are valid, this rule is disabled and passes all objects. |

<a name='F-FluentFTP-Rules-FtpFolderRegexRule-RegexPatterns'></a>
### RegexPatterns `constants`

The files names to match

<a name='F-FluentFTP-Rules-FtpFolderRegexRule-Whitelist'></a>
### Whitelist `constants`

If true, only folders where one of the supplied regex pattern matches are uploaded or downloaded.
If false, folders where one of the supplied regex pattern matches are excluded.

<a name='M-FluentFTP-Rules-FtpFolderRegexRule-IsAllowed-FluentFTP-FtpListItem-'></a>
### IsAllowed() `method`

Checks if the FtpListItem Name does match any RegexPattern
