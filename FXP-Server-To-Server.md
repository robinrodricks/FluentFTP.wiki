## API

  - **[TransferFile](https://github.com/robinrodricks/FluentFTP/wiki/Class-FtpClient-TransferFile)**() - Transfer the specified file from the source FTP Server to the destination FTP Server using the FXP protocol. Returns [`FtpStatus`](https://github.com/robinrodricks/FluentFTP/wiki/Enum-FtpStatus) to indicate success, skipped or failed. Exceptions are thrown for critical errors. Supports very large files since it uploads data in chunks. Optionally [verifies the hash](https://github.com/robinrodricks/FluentFTP/wiki/File-Hashing#faq_verifyhash) of a file & retries transfer if hash mismatches. Provides detailed progress tracking and metrics via callbacks by sending an [`FtpProgress`](https://github.com/robinrodricks/FluentFTP/wiki/Class-FtpProgress) object.

  - **[TransferDirectory](https://github.com/robinrodricks/FluentFTP/wiki/Class-FtpClient-TransferDirectory)**() - Transfers the specified directory from the source FTP Server onto the remote FTP Server using the FXP protocol. You will need to create a valid connection to your remote FTP Server before calling this method. If any [rules](https://github.com/robinrodricks/FluentFTP/wiki/Rules#what-kinds-of-rules-are-supported-and-how-do-rules-work) are provided then we only upload the files and folders matching all the rules. Returns one [`FtpResult`](https://github.com/robinrodricks/FluentFTP/wiki/Class-FtpResult) per file or folder, containing its detailed transfer status. All exceptions during uploading are caught, and the exception is stored in the related `FtpResult` and uploading continues. Optionally [verifies the hash](https://github.com/robinrodricks/FluentFTP/wiki/File-Hashing#faq_verifyhash) of the files & retries transfer if hash mismatches. Provides detailed progress tracking and metrics via callbacks by sending an [`FtpProgress`](https://github.com/robinrodricks/FluentFTP/wiki/Class-FtpProgress) object.

## Settings

 - All the [file transfer settings](https://github.com/robinrodricks/FluentFTP/wiki/File-Transfer#settings) are also applicable for FXP transfers.

  - **Config.FXPDataType** - Controls if the FXP methods use Binary or ASCII mode. **Default:** Binary.

  - **Config.FXPProgressInterval** - Controls how often the progress reports are sent during an FXP file transfer.* *Default:** 1000 (1 second).

## How does FXP transfer work?

FXP is useful to reduce the overheads of data transfer by allowing you to transfer data directly from one server to another, bypassing the usual download/upload cycle. FXP works by creating a data connection between two FTP servers. FluentFTP can then instruct the source server to start transferring the file and instruct the target server to receive and store it. 

You need to call the API in this order:

1. You need to create an `FtpClient` instance and connect to the source server
2. You need to create an `FtpClient` instance and connect to the target server
3. Call `source.TransferFile` or `source.TransferDirectory` on the source FTP client and provide the target server's FtpClient to make an FXP connection between them

## How is FXP implemented internally?

The order of FTP commands is as follows:

1. We connect to the source server
2. We clone the connection of the target server (and reconnect to it)
3. Internally, we open a passive FXP connection between the source server and target server
4. We maintain an `FtpFxpSession` object used to track the active FXP connection between 2 servers
5. We instruct the source server to send the file, using the `RETR` FTP command
6. We instruct the target server to store the file, using the `STOR` FTP command
7. If the transfer is interrupted or disconnected midway, we resume transfer by instructing the source server to resume using `REST` and `RETR` FTP command and the target server to store append the file using `APPE` FTP command
8. We can only check the file transfer progress by constantly sending the `SIZE` command on the target server to check how many bytes have transferred
9. At the end of transferring the file we optionally verify the file using any mutually supported hash method and then call `GetChecksum()` on the source and target server and check if the hash matches
10. Finally, we disconnect from the target server and the `FtpFxpSession` is disposed off


## How do I tell if some files failed to transfer?

See this [Folder Transfer FAQ](https://github.com/robinrodricks/FluentFTP/wiki/Directory-Transfer#how-do-i-tell-if-some-files-failed-to-transfer) to learn about the FtpResult objects returned by TransferDirectory.


## What kinds of rules are supported and how do rules work?

See the [Rules](https://github.com/robinrodricks/FluentFTP/wiki/Rules) page for info and code examples. 


## How can I track the progress of folder transfers?

See this [File Transfer FAQ](https://github.com/robinrodricks/FluentFTP/wiki/File-Transfer#faq_progress) for basic information on progress tracking. In addition to the basic properties you can access these properties in the [FtpProgress](https://github.com/robinrodricks/FluentFTP/wiki/Class-FtpProgress) object to find out which file is being transferred:

- **LocalPath** - Stores the absolute path of the current file on the source FTP server.

- **RemotePath** - Stores the absolute path of the current file on the target FTP server.

- **FileIndex** - Stores the 0-based index of the the file in the list.

- **FileCount** - Stores the total count of the files to be transferred. This does not include directories.
