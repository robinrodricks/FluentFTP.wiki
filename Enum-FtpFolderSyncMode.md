## FtpFolderSyncMode

Determines how we handle downloading and uploading folders

<a name='F-FluentFTP-FtpFolderSyncMode-Mirror'></a>
### Mirror

Dangerous but useful method!
Uploads/downloads all the missing files to update the server/local filesystem.
Deletes the extra files to ensure that the target is an exact mirror of the source.

<a name='F-FluentFTP-FtpFolderSyncMode-Update'></a>
### Update

Safe method!
Uploads/downloads all the missing files to update the server/local filesystem.