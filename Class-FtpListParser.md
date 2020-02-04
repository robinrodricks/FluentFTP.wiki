## FtpListParser

Parses a line from a file listing using the first successful parser, or the specified parser.
Returns an FtpListItem object representing the parsed line, or null if the line was unable to be parsed.

<a name='M-FluentFTP-FtpListParser-#ctor-FluentFTP-FtpClient-'></a>
### #ctor(client)

Initializes a new instance of the [FtpListParser](#T-FluentFTP-FtpListParser 'FluentFTP.FtpListParser') class.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| client | [FluentFTP.FtpClient](#T-FluentFTP-FtpClient 'FluentFTP.FtpClient') | An existing [FtpClient](#T-FluentFTP-FtpClient 'FluentFTP.FtpClient') object |

<a name='F-FluentFTP-FtpListParser-CurrentParser'></a>
### CurrentParser

current parser, or parser set by user

<a name='F-FluentFTP-FtpListParser-DetectedParser'></a>
### DetectedParser

parser calculated based on system type (SYST command)

<a name='F-FluentFTP-FtpListParser-HasTimeOffset'></a>
### HasTimeOffset

any time offset between server/client?

<a name='F-FluentFTP-FtpListParser-ParserConfirmed'></a>
### ParserConfirmed

if we have detected that the current parser is valid

<a name='F-FluentFTP-FtpListParser-TimeOffset'></a>
### TimeOffset

what is the time offset between server/client?

<a name='F-FluentFTP-FtpListParser-VMSNameHasVersion'></a>
### VMSNameHasVersion

Is the version number returned as part of the filename?

Some VMS FTP servers do not permit a file to be deleted unless
the filename includes the version number. Note that directories are
never returned with the version number.

<a name='F-FluentFTP-FtpListParser-client'></a>
### client

the FTP connection that owns this parser

<a name='F-FluentFTP-FtpListParser-m_parserLock'></a>
### m_parserLock

Used for synchronizing access to the Parsers collection

<a name='P-FluentFTP-FtpListParser-Parsers'></a>
### Parsers

Collection of parsers. Each parser object contains
a regex string that uses named groups, i.e., (?<group_name>foobar).
The support group names are modify for last write time, size for the
size and name for the name of the file system object. Each group name is
optional, if they are present then those values are retrieved from a 
successful match. In addition, each parser contains a Type property
which gets set in the FtpListItem object to distinguish between different
types of objects.

<a name='M-FluentFTP-FtpListParser-AddParser-FluentFTP-FtpListParser-Parser-'></a>
### AddParser(parser)

Adds a custom parser

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| parser | [FluentFTP.FtpListParser.Parser](#T-FluentFTP-FtpListParser-Parser 'FluentFTP.FtpListParser.Parser') | The parser delegate to add |

<a name='M-FluentFTP-FtpListParser-ClearParsers'></a>
### ClearParsers()

Removes all parser delegates

<a name='M-FluentFTP-FtpListParser-Init-FluentFTP-FtpOperatingSystem,FluentFTP-FtpParser-'></a>
### Init()

Try to auto-detect which parser is suitable given a system string.

<a name='M-FluentFTP-FtpListParser-InitParsers'></a>
### InitParsers()

Initializes the default list of parsers

<a name='M-FluentFTP-FtpListParser-IsParserValid-FluentFTP-FtpParser,System-String[]-'></a>
### IsParserValid()

Validate if the current parser is correct

<a name='M-FluentFTP-FtpListParser-ParseLegacy-System-String,System-String,System-Collections-Generic-List{FluentFTP-FtpCapability},FluentFTP-FtpClient-'></a>
### ParseLegacy(path,buf,capabilities)

Parses a line from a file listing using the first successful match in the Parsers collection.

##### Returns

A FtpListItem object representing the parsed line, null if the line was
unable to be parsed. If you have encountered an unsupported list type add a parser
to the public static Parsers collection of FtpListItem.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The source path of the file listing |
| buf | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | A line from the file listing |
| capabilities | [System.Collections.Generic.List{FluentFTP.FtpCapability}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.List 'System.Collections.Generic.List{FluentFTP.FtpCapability}') | Server capabilities |

<a name='M-FluentFTP-FtpListParser-ParseSingleLine-System-String,System-String,System-Collections-Generic-List{FluentFTP-FtpCapability},System-Boolean-'></a>
### ParseSingleLine()

Parse raw file from server into a file object, using the currently active parser.

<a name='M-FluentFTP-FtpListParser-RemoveParser-FluentFTP-FtpListParser-Parser-'></a>
### RemoveParser(parser)

Removes the specified parser

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| parser | [FluentFTP.FtpListParser.Parser](#T-FluentFTP-FtpListParser-Parser 'FluentFTP.FtpListParser.Parser') | The parser delegate to remove |

<a name='M-FluentFTP-FtpListParser-ValidateParser-System-String[]-'></a>
### ValidateParser()

Validate if the current parser is correct, or if another parser seems more appropriate.