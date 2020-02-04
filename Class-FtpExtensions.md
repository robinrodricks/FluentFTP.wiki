## FtpExtensions

Extension methods related to FTP tasks

<a name='M-FluentFTP-FtpExtensions-AddOnce``1-System-Collections-Generic-List{``0},``0-'></a>
### AddOnce\`\`1()

Ensures the given item is only added once. If it was not present true is returned, else false is returned.

<a name='M-FluentFTP-FtpExtensions-AddPrefix-System-String[],System-String,System-Boolean-'></a>
### AddPrefix()

Adds a prefix to the given strings, returns a new array.

<a name='M-FluentFTP-FtpExtensions-AddPrefix-System-Collections-Generic-List{System-String},System-String,System-Boolean-'></a>
### AddPrefix()

Adds a prefix to the given strings, returns a new array.

<a name='M-FluentFTP-FtpExtensions-CalcChmod-FluentFTP-FtpPermission,FluentFTP-FtpPermission,FluentFTP-FtpPermission-'></a>
### CalcChmod()

Calculate the CHMOD integer value given a set of permissions.

<a name='M-FluentFTP-FtpExtensions-CalculateChmod-FluentFTP-FtpListItem-'></a>
### CalculateChmod()

Calculates the CHMOD value from the permissions flags

<a name='M-FluentFTP-FtpExtensions-CalculateFullFtpPath-FluentFTP-FtpListItem,FluentFTP-FtpClient,System-String,System-Boolean-'></a>
### CalculateFullFtpPath()

Get the full path of a given FTP Listing entry

<a name='M-FluentFTP-FtpExtensions-CalculateUnixPermissions-FluentFTP-FtpListItem,System-String-'></a>
### CalculateUnixPermissions()

Calculates the permissions flags from the CHMOD value

<a name='M-FluentFTP-FtpExtensions-ContainsAny-System-String,System-String[],System-Int32-'></a>
### ContainsAny()

Checks if the string contains any of the given values

<a name='M-FluentFTP-FtpExtensions-EnsureDirectory-System-String-'></a>
### EnsureDirectory()

Ensures the given directory exists.

<a name='M-FluentFTP-FtpExtensions-EnsurePostfix-System-String,System-String-'></a>
### EnsurePostfix()

Ensure a string has the given postfix

<a name='M-FluentFTP-FtpExtensions-EnsurePrefix-System-String,System-String-'></a>
### EnsurePrefix()

Ensure a string has the given prefix

<a name='M-FluentFTP-FtpExtensions-EscapeStringLiteral-System-String-'></a>
### EscapeStringLiteral()

Escape a string into a valid C# string literal.
Implementation from StackOverflow - https://stackoverflow.com/a/14087738

<a name='M-FluentFTP-FtpExtensions-FileExistsInListing-FluentFTP-FtpListItem[],System-String-'></a>
### FileExistsInListing(fileList,path)

Checks if the given file exists in the given file listing.

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| fileList | [FluentFTP.FtpListItem[]](#T-FluentFTP-FtpListItem[] 'FluentFTP.FtpListItem[]') | The listing returned by GetListing |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full file path you want to check |

<a name='M-FluentFTP-FtpExtensions-FileExistsInNameListing-System-String[],System-String-'></a>
### FileExistsInNameListing(fileList,path)

Checks if the given file exists in the given file listing.
Supports servers that return:  1) full paths,  2) only filenames,  3) full paths without slash prefixed

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| fileList | [System.String[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String[] 'System.String[]') | The listing returned by GetNameListing |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full file path you want to check |

<a name='M-FluentFTP-FtpExtensions-FileSizeToString-System-Int32-'></a>
### FileSizeToString()

Converts a file size in bytes to a string representation (eg. 12345 becomes 12.3 KB)

<a name='M-FluentFTP-FtpExtensions-FileSizeToString-System-UInt32-'></a>
### FileSizeToString()

Converts a file size in bytes to a string representation (eg. 12345 becomes 12.3 KB)

<a name='M-FluentFTP-FtpExtensions-FileSizeToString-System-UInt64-'></a>
### FileSizeToString()

Converts a file size in bytes to a string representation (eg. 12345 becomes 12.3 KB)

<a name='M-FluentFTP-FtpExtensions-FileSizeToString-System-Int64-'></a>
### FileSizeToString()

Converts a file size in bytes to a string representation (eg. 12345 becomes 12.3 KB)

<a name='M-FluentFTP-FtpExtensions-FromAsync``5-System-Threading-Tasks-TaskFactory,System-Func{``0,``1,``2,``3,System-AsyncCallback,System-Object,System-IAsyncResult},System-Func{System-IAsyncResult,``4},``0,``1,``2,``3,System-Object-'></a>
### FromAsync\`\`5(factory,beginMethod,endMethod,arg1,arg2,arg3,arg4,state)

This creates a [Task\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.Tasks.Task`1 'System.Threading.Tasks.Task`1') that represents a pair of begin and end methods
that conform to the Asynchronous Programming Model pattern.  This extends the maximum amount of arguments from
 [](#o-System-Threading-TaskFactory-FromAsync 'System.Threading.TaskFactory.FromAsync') to 4 from a 3.

##### Returns

The created [Task\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.Tasks.Task`1 'System.Threading.Tasks.Task`1') that represents the asynchronous operation

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| factory | [System.Threading.Tasks.TaskFactory](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.Tasks.TaskFactory 'System.Threading.Tasks.TaskFactory') | The [TaskFactory](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.Tasks.TaskFactory 'System.Threading.Tasks.TaskFactory') used |
| beginMethod | [System.Func{\`\`0,\`\`1,\`\`2,\`\`3,System.AsyncCallback,System.Object,System.IAsyncResult}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Func 'System.Func{``0,``1,``2,``3,System.AsyncCallback,System.Object,System.IAsyncResult}') | The delegate that begins the asynchronous operation |
| endMethod | [System.Func{System.IAsyncResult,\`\`4}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Func 'System.Func{System.IAsyncResult,``4}') | The delegate that ends the asynchronous operation |
| arg1 | [\`\`0](#T-``0 '``0') | The first argument passed to the `beginMethod` delegate |
| arg2 | [\`\`1](#T-``1 '``1') | The second argument passed to the `beginMethod` delegate |
| arg3 | [\`\`2](#T-``2 '``2') | The third argument passed to the `beginMethod` delegate |
| arg4 | [\`\`3](#T-``3 '``3') | The forth argument passed to the `beginMethod` delegate |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | An object containing data to be used by the `beginMethod` delegate |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| TArg1 | The type of the first argument passed to the `beginMethod` delegate |
| TArg2 | The type of the second argument passed to the `beginMethod` delegate |
| TArg3 | The type of the third argument passed to the `beginMethod` delegate |
| TArg4 | The type of the forth argument passed to the `beginMethod` delegate |
| TResult | The type of the result. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | beginMethod is null
or
endMethod is null |

<a name='M-FluentFTP-FtpExtensions-GetFtpDate-System-String,System-Globalization-DateTimeStyles-'></a>
### GetFtpDate(date,style)

Tries to convert the string FTP date representation into a [DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') object

##### Returns

A [DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') object representing the date, or [MinValue](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime.MinValue 'System.DateTime.MinValue') if there was a problem

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| date | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The date |
| style | [System.Globalization.DateTimeStyles](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Globalization.DateTimeStyles 'System.Globalization.DateTimeStyles') | UTC/Local Time |

<a name='M-FluentFTP-FtpExtensions-GetFtpDirectoryName-System-String-'></a>
### GetFtpDirectoryName(path)

Gets the parent directory path (formatted for a FTP server)

##### Returns

The parent directory path

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The path |

<a name='M-FluentFTP-FtpExtensions-GetFtpFileName-System-String-'></a>
### GetFtpFileName(path)

Gets the file name and extension from the path

##### Returns

The file name

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full path to the file |

<a name='M-FluentFTP-FtpExtensions-GetFtpPath-System-String-'></a>
### GetFtpPath(path)

Converts the specified path into a valid FTP file system path

##### Returns

A path formatted for FTP

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The file system path |

<a name='M-FluentFTP-FtpExtensions-GetFtpPath-System-String,System-String[]-'></a>
### GetFtpPath(path,segments)

Creates a valid FTP path by appending the specified segments to this string

##### Returns

A valid FTP path

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | This string |
| segments | [System.String[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String[] 'System.String[]') | The path segments to append |

<a name='M-FluentFTP-FtpExtensions-HasPermission-FluentFTP-FtpPermission,FluentFTP-FtpPermission-'></a>
### HasPermission()

Checks if the permission value has the given flag

<a name='M-FluentFTP-FtpExtensions-IsAbsolutePath-System-String-'></a>
### IsAbsolutePath()

Checks if this FTP path is a top level path

<a name='M-FluentFTP-FtpExtensions-IsBlank-System-String-'></a>
### IsBlank()

Checks if the string is null or 0 length.

<a name='M-FluentFTP-FtpExtensions-IsBlank-System-Collections-IList-'></a>
### IsBlank()

Checks if the array is null or 0 length.

<a name='M-FluentFTP-FtpExtensions-IsBlank-System-Collections-IEnumerable-'></a>
### IsBlank()

Checks if the array is null or 0 length.

<a name='M-FluentFTP-FtpExtensions-IsFtpRootDirectory-System-String-'></a>
### IsFtpRootDirectory(ftppath)

Checks if the given path is a root directory or working directory path

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ftppath | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') |  |

<a name='M-FluentFTP-FtpExtensions-IsKnownError-System-String,System-String[]-'></a>
### IsKnownError()

Checks if the reply contains any of the known error strings

<a name='M-FluentFTP-FtpExtensions-IsNullOrWhiteSpace-System-String-'></a>
### IsNullOrWhiteSpace()

Checks if every character in the string is whitespace, or the string is null.

<a name='M-FluentFTP-FtpExtensions-IsNumeric-System-String-'></a>
### IsNumeric()

Checks if all the characters in this string are digits or dots

<a name='M-FluentFTP-FtpExtensions-IsValidCombination-FluentFTP-FtpError-'></a>
### IsValidCombination(options)

Validates that the FtpError flags set are not in an invalid combination.

##### Returns

True if a valid combination, otherwise false

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| options | [FluentFTP.FtpError](#T-FluentFTP-FtpError 'FluentFTP.FtpError') | The error handling options set |

<a name='M-FluentFTP-FtpExtensions-ItemsToString-System-Object[]-'></a>
### ItemsToString()

Adds a prefix to the given strings, returns a new array.

<a name='M-FluentFTP-FtpExtensions-Join-System-String[],System-String-'></a>
### Join()

Join the given strings by a delimiter.

<a name='M-FluentFTP-FtpExtensions-Join-System-Collections-Generic-List{System-String},System-String-'></a>
### Join()

Join the given strings by a delimiter.

<a name='M-FluentFTP-FtpExtensions-SplitString-System-String-'></a>
### SplitString()

Split into fields by splitting on tokens

<a name='M-FluentFTP-FtpExtensions-ValidateFtpServer-System-Uri-'></a>
### ValidateFtpServer(uri)

Ensures that the URI points to a server, and not a directory or invalid path.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| uri | [System.Uri](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Uri 'System.Uri') |  |