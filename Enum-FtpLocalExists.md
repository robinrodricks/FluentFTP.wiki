## FtpLocalExists

Determines how we handle partially downloaded files

<a name='F-FluentFTP-FtpLocalExists-Append'></a>
### Append

Resume the download of a file if it is partially downloaded.
Appends to the file if it exists, by checking the length and adding the missing data.
If the file doesn't exist on disk, a new file is created.

<a name='F-FluentFTP-FtpLocalExists-Overwrite'></a>
### Overwrite

Restart the download of a file if it is partially downloaded.
Overwrites the file if it exists on disk.

<a name='F-FluentFTP-FtpLocalExists-Skip'></a>
### Skip

Blindly skip downloading the file if it exists on disk, without any more checks.
This is only included to be compatible with legacy behaviour.