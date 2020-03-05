## FtpCompareOption

Flags that control how file comparison is performed. If you are unsure what to use, set it to Auto.

<a name='F-FluentFTP-FtpCompareOption-Auto'></a>
### Auto 

Compares the file size and the checksum of the file (using the first supported hash algorithm).
The local and remote file sizes and checksums should exactly match for the file to be considered equal.

<a name='F-FluentFTP-FtpCompareOption-Checksum'></a>
### Checksum 

Compares the checksum or hash of the file using the first supported hash algorithm.
Both checksums should exactly match for the file to be considered equal.

<a name='F-FluentFTP-FtpCompareOption-DateModified'></a>
### DateModified 

Compares the date modified of the file.
Both dates should exactly match for the file to be considered equal.

<a name='F-FluentFTP-FtpCompareOption-Size'></a>
### Size

Compares the file size.
Both file sizes should exactly match for the file to be considered equal.
