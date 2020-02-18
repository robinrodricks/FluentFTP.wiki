## FtpFileNameRegexRule `type`

Only accept files whose names match the given regular expression(s), or exclude files that match.

<a name='M-FluentFTP-Rules-FtpFileNameRegexRule-#ctor-System-Boolean,System-Collections-Generic-IList{System-String}-'></a>
### new FtpFileNameRegexRule(whitelist,regexPatterns) `constructor`

Only accept items that match one of the supplied regex patterns.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| whitelist | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | If true, only items where one of the supplied regex pattern matches are uploaded or downloaded. If false, items where one of the supplied regex pattern matches are excluded. |
| regexPatterns | [System.Collections.Generic.IList{System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IList 'System.Collections.Generic.IList{System.String}') | The list of regex patterns to match. Only valid patterns are accepted and stored. If none of the patterns are valid, this rule is disabled and passes all objects. |

<a name='F-FluentFTP-Rules-FtpFileNameRegexRule-RegexPatterns'></a>
### RegexPatterns `constants`

The files names to match

<a name='F-FluentFTP-Rules-FtpFileNameRegexRule-Whitelist'></a>
### Whitelist `constants`

If true, only items where one of the supplied regex pattern matches are uploaded or downloaded.
If false, items where one of the supplied regex pattern matches are excluded.

<a name='M-FluentFTP-Rules-FtpFileNameRegexRule-IsAllowed-FluentFTP-FtpListItem-'></a>
### IsAllowed() `method`

Checks if the FtpListItem Name does match any RegexPattern
