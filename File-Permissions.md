## API

*Standard commands supported by most servers*

  - **[GetChmod](https://github.com/robinrodricks/FluentFTP/wiki/Class-FtpClient-Chmod)**() - Gets the CHMOD permissions of the file/folder, or 0 if not found.
  
  - **[GetFilePermissions](https://github.com/robinrodricks/FluentFTP/wiki/Class-FtpClient-FilePermissions)**() - Gets the permissions of the given file/folder as an FtpListItem object with all "Permission" properties set, or null if not found.

*Only supported by UNIX FTP servers which have the CHMOD extension installed and enabled.*

  - **[Chmod](https://github.com/robinrodricks/FluentFTP/wiki/Class-FtpClient-Chmod)**() - Modifies the permissions of the given file/folder, given the CHMOD value.
  
  - **[SetFilePermissions](https://github.com/robinrodricks/FluentFTP/wiki/Class-FtpClient-FilePermissions)**() - Modifies the permissions of the given file/folder, given seperate owner/group/other values (`FtpPermission` enum).


