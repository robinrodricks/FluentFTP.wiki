## FtpResult

Stores the result of a file transfer when UploadDirectory or DownloadDirectory is used.

<a name='F-FluentFTP-FtpResult-Exception'></a>
### Exception

Gets the error that occuring during transfering this file, if any.

<a name='F-FluentFTP-FtpResult-IsDownload'></a>
### IsDownload

Returns true if the file was downloaded, false if it was uploaded.

<a name='F-FluentFTP-FtpResult-IsFailed'></a>
### IsFailed

Was there an error during transfer? You can read the Exception property for more details.

<a name='F-FluentFTP-FtpResult-IsSkipped'></a>
### IsSkipped

Was the file skipped?

<a name='F-FluentFTP-FtpResult-IsSkippedByRule'></a>
### IsSkippedByRule

Was the file skipped due to failing the rule condition?

<a name='F-FluentFTP-FtpResult-IsSuccess'></a>
### IsSuccess

Returns true if the file was downloaded/uploaded, or the file was already existing with the same file size.

<a name='F-FluentFTP-FtpResult-Name'></a>
### Name

Gets the name and extension of the file.

<a name='F-FluentFTP-FtpResult-Size'></a>
### Size

Gets the size of the file.

<a name='F-FluentFTP-FtpResult-Type'></a>
### Type

Gets the type of file system object.

<a name='P-FluentFTP-FtpResult-LocalPath'></a>
### LocalPath

Stores the absolute local path of the the current file being transfered.

<a name='P-FluentFTP-FtpResult-RemotePath'></a>
### RemotePath

Stores the absolute remote path of the the current file being transfered.

<a name='M-FluentFTP-FtpResult-ToListItem-System-Boolean-'></a>
### ToListItem()

Convert this result to a FTP list item.