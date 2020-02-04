## FtpRemoteExists

Defines the behavior for uploading/downloading files that already exist

<a name='F-FluentFTP-FtpRemoteExists-Append'></a>
### Append

Append to the file if it exists, by checking the length and adding the missing data.

<a name='F-FluentFTP-FtpRemoteExists-AppendNoCheck'></a>
### AppendNoCheck

Append to the file, but don't check if it exists and add missing data.
This might be required if you don't have permissions on the server to list files in the folder.
Only use this if you are SURE that the file does not exist on the server otherwise it can cause the UploadFile method to hang due to filesize mismatch.

<a name='F-FluentFTP-FtpRemoteExists-NoCheck'></a>
### NoCheck

Do not check if the file exists. A bit faster than the other options.
Only use this if you are SURE that the file does not exist on the server.
Otherwise it can cause the UploadFile method to hang due to filesize mismatch.

<a name='F-FluentFTP-FtpRemoteExists-Overwrite'></a>
### Overwrite

Overwrite the file if it exists.

<a name='F-FluentFTP-FtpRemoteExists-Skip'></a>
### Skip

Skip the file if it exists, without any more checks.