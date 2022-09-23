## API

*Working directory (relative paths are relative to this directory):*

  - **[GetWorkingDirectory](https://github.com/robinrodricks/FluentFTP/wiki/Class-FtpClient-WorkingDirectory)**() - Gets the full path of the current working directory.
  
  - **[SetWorkingDirectory](https://github.com/robinrodricks/FluentFTP/wiki/Class-FtpClient-WorkingDirectory)**() - Sets the full path of the current working directory. All relative paths are relative to the working directory.

*Directories:*

  - **[DirectoryExists](https://github.com/robinrodricks/FluentFTP/wiki/Class-FtpClient-DirectoryExists)**() - Check if a directory exists on the server.
  
  - **[CreateDirectory](https://github.com/robinrodricks/FluentFTP/wiki/Class-FtpClient-CreateDirectory)**() - Creates a directory on the server. If the parent directories do not exist they are also created.
  
  - **[DeleteDirectory](https://github.com/robinrodricks/FluentFTP/wiki/Class-FtpClient-DeleteDirectory)**() - Deletes the specified directory on the server. If it is not empty then all subdirectories and files are recursively deleted.

  - **[EmptyDirectory](https://github.com/robinrodricks/FluentFTP/wiki/Class-FtpClient-EmptyDirectory)**() - Empties the specified directory on the server recursively without removing it.
  
  - **[MoveDirectory](https://github.com/robinrodricks/FluentFTP/wiki/Class-FtpClient-MoveDirectory)**() - Moves a directory from one place to another on the server. The destination directory is deleted before moving if `FtpExists.Overwrite` is used. Only throws exceptions for critical errors.

*Files:*

  - **[FileExists](https://github.com/robinrodricks/FluentFTP/wiki/Class-FtpClient-FileExists)**() - Check if a file exists on the server.
  
  - **[DeleteFile](https://github.com/robinrodricks/FluentFTP/wiki/Class-FtpClient-DeleteFile)**() - Deletes the specified file on the server.
  
  - **[MoveFile](https://github.com/robinrodricks/FluentFTP/wiki/Class-FtpClient-MoveFile)**() - Moves a file from one directory to another on the server. The destination file is deleted before moving if `FtpExists.Overwrite` is used. Only throws exceptions for critical errors.
  
  - **[Rename](https://github.com/robinrodricks/FluentFTP/wiki/Class-FtpClient-Rename)**() - Renames the file/directory on the server. Low level method that should NOT be used in most cases. Prefer `MoveFile()` and `MoveDirectory()`. Throws exceptions if the source does not exist, or if the destination already exists.
  
  - **[GetModifiedTime](https://github.com/robinrodricks/FluentFTP/wiki/Class-FtpClient-FileModifiedTime)**() - Gets the last modified date/time of the file or folder, converted into the format specified in the [timezone configuration](https://github.com/robinrodricks/FluentFTP/wiki/Timezone-Conversion). This means that if you are using `FtpDate.UTC`, then the result timestamp will be in the UTC format.
  
  - **[SetModifiedTime](https://github.com/robinrodricks/FluentFTP/wiki/Class-FtpClient-FileModifiedTime)**() - Modifies the last modified date/time of the file or folder, converted back from the format specified in the [timezone configuration](https://github.com/robinrodricks/FluentFTP/wiki/Timezone-Conversion). This means that if you are using `FtpDate.UTC`, then you need to provide the date in the UTC format.
  
  - **[GetFileSize](https://github.com/robinrodricks/FluentFTP/wiki/Class-FtpClient-FileSize)**() - Gets the size of the file in bytes, or -1 if not found.
  
  - **[DereferenceLink](https://github.com/robinrodricks/FluentFTP/wiki/Class-FtpClient-DereferenceLink)**() - Recursively dereferences a symbolic link and returns the full path if found. The `MaximumDereferenceCount` property controls how deep we recurse before giving up.




## Examples 

### C#

- _Directories_

  - [GetWorkingDirectory.cs](https://github.com/robinrodricks/FluentFTP/blob/master/FluentFTP.CSharpExamples/GetWorkingDirectory.cs)
  - [SetWorkingDirectory.cs](https://github.com/robinrodricks/FluentFTP/blob/master/FluentFTP.CSharpExamples/SetWorkingDirectory.cs)
  - [DirectoryExists.cs](https://github.com/robinrodricks/FluentFTP/blob/master/FluentFTP.CSharpExamples/DirectoryExists.cs)
  - [CreateDirectory.cs](https://github.com/robinrodricks/FluentFTP/blob/master/FluentFTP.CSharpExamples/CreateDirectory.cs)
  - [DeleteDirectory.cs](https://github.com/robinrodricks/FluentFTP/blob/master/FluentFTP.CSharpExamples/DeleteDirectory.cs)

- _Files_

  - [FileExists.cs](https://github.com/robinrodricks/FluentFTP/blob/master/FluentFTP.CSharpExamples/FileExists.cs)
  - [DeleteFile.cs](https://github.com/robinrodricks/FluentFTP/blob/master/FluentFTP.CSharpExamples/DeleteFile.cs)
  - [GetFileSize.cs](https://github.com/robinrodricks/FluentFTP/blob/master/FluentFTP.CSharpExamples/GetFileSize.cs)
  - [GetModifiedTime.cs](https://github.com/robinrodricks/FluentFTP/blob/master/FluentFTP.CSharpExamples/GetModifiedTime.cs)
  - [Rename.cs](https://github.com/robinrodricks/FluentFTP/blob/master/FluentFTP.CSharpExamples/Rename.cs)
  - [DereferenceLink.cs](https://github.com/robinrodricks/FluentFTP/blob/master/FluentFTP.CSharpExamples/DereferenceLink.cs)

### VB.NET

- _Directories_

  - [GetWorkingDirectory.vb](https://github.com/robinrodricks/FluentFTP/blob/master/FluentFTP.VBExamples/GetWorkingDirectory.vb)
  - [SetWorkingDirectory.vb](https://github.com/robinrodricks/FluentFTP/blob/master/FluentFTP.VBExamples/SetWorkingDirectory.vb)
  - [DirectoryExists.vb](https://github.com/robinrodricks/FluentFTP/blob/master/FluentFTP.VBExamples/DirectoryExists.vb)
  - [CreateDirectory.vb](https://github.com/robinrodricks/FluentFTP/blob/master/FluentFTP.VBExamples/CreateDirectory.vb)
  - [DeleteDirectory.vb](https://github.com/robinrodricks/FluentFTP/blob/master/FluentFTP.VBExamples/DeleteDirectory.vb)

- _Files_

  - [FileExists.vb](https://github.com/robinrodricks/FluentFTP/blob/master/FluentFTP.VBExamples/FileExists.vb)
  - [DeleteFile.vb](https://github.com/robinrodricks/FluentFTP/blob/master/FluentFTP.VBExamples/DeleteFile.vb)
  - [GetFileSize.vb](https://github.com/robinrodricks/FluentFTP/blob/master/FluentFTP.VBExamples/GetFileSize.vb)
  - [GetModifiedTime.vb](https://github.com/robinrodricks/FluentFTP/blob/master/FluentFTP.VBExamples/GetModifiedTime.vb)
  - [Rename.vb](https://github.com/robinrodricks/FluentFTP/blob/master/FluentFTP.VBExamples/Rename.vb)
  - [DereferenceLink.vb](https://github.com/robinrodricks/FluentFTP/blob/master/FluentFTP.VBExamples/DereferenceLink.vb)