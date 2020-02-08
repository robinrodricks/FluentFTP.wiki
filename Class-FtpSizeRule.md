## FtpSizeRule

Only accept files that are of the given size, or within the given range of sizes.

<a name='M-FluentFTP-Rules-FtpSizeRule-#ctor-FluentFTP-FtpOperator,System-Int64,System-Int64-'></a>
### new FtpSizeRule(ruleOperator,x,y)

Only accept files that are of the given size, or within the given range of sizes.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ruleOperator | [FtpOperator](https://github.com/robinrodricks/FluentFTP/wiki/Enum-FtpOperator) | Which operator to use |
| x | [System.Int64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int64 'System.Int64') | The first value, required for all operators |
| y | [System.Int64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int64 'System.Int64') | The second value, only required for BetweenRange and OutsideRange operators. |

<a name='F-FluentFTP-Rules-FtpSizeRule-Operator'></a>
### Operator

Which operator to use

<a name='F-FluentFTP-Rules-FtpSizeRule-X'></a>
### X

The first value, required for all operators

<a name='F-FluentFTP-Rules-FtpSizeRule-Y'></a>
### Y

The second value, only required for BetweenRange and OutsideRange operators

<a name='M-FluentFTP-Rules-FtpSizeRule-IsAllowed-FluentFTP-FtpListItem-'></a>
### IsAllowed()

Checks if the file is of the given size, or within the given range of sizes.