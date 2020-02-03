# FluentFTP Documentation

## Documentation

- [API Documentation](#api)
    - [Connection](#connection)
    - [Server](#server)
    - [Directory Listing](#directory-listing)
    - [Directory Transfer](#directory-transfer)
    - [File Transfer](#file-transfer)
    - [File Management](#file-management)
    - [File Permissions](#file-permissions)
    - [File Hashing](#file-hashing)
    - [Utilities](#utilities)
    - [Logging](#logging)
- [Settings](#settings)
    - [FTP Settings](#ftp-settings)
    - [Active FTP Settings](#active-ftp-settings)
    - [FTPS Settings](#ftps-settings)
    - [File Listing Settings](#file-listing-settings)
    - [File Transfer Settings](#file-transfer-settings)
    - [Timeout Settings](#timeout-settings)
    - [Socket Settings](#timeout-settings)
- [FTP Support Table](#ftp-support)
- [Examples](https://github.com/robinrodricks/FluentFTP/tree/master/FluentFTP.Examples)
- [Release Notes](https://github.com/robinrodricks/FluentFTP/blob/master/RELEASES.md)
- [Notes](https://github.com/robinrodricks/FluentFTP/blob/master/NOTES.md)

## FAQs

**Note:** Check these [FAQs and commonly asked questions](https://github.com/robinrodricks/FluentFTP/issues?q=label%3Afaq+is%3Aclosed) that have already been solved.

**Logging FAQs**
  - [How do I trace FTP commands for debugging?](#faq_trace)
  - [How do I log all FTP commands to a file for debugging?](#faq_logfile)
  - [How do I log only critical errors to a file?](#faq_logfile2)
  - [How do I disable logging of function calls?](#faq_logfunc)
  - [How do I omit sensitive information from the logs?](#faq_hidelog)
  - [How do I use third-party logging frameworks like NLog?](#faq_log)

**Connection FAQs**
  - [How do I auto-detect the correct connection settings?](#faq_autodetect)
  - [How do I auto-connect to an FTP or FTPS server?](#faq_autoconnect)
  - [How do I connect with SSL/TLS? / How do I use FTPS?](#faq_ftps)
  - [How do I validate the server's certificate when using FTPS?](#faq_ftps)
  - [How do I connect to Azure using SSL/TLS?](#faq_azure)
  - [How do I connect with FTPS and then switch back down to plaintext FTP?](#faq_ccc)
  - [How do I connect with SFTP?](#faq_sftp)
  - [How do I login with an anonymous FTP account?](#faq_loginanon)
  - [How do I login with an FTP proxy?](#faq_loginproxy)
  - [How do I detect the type of server I'm connecting to?](#faq_servertype)
  - [How do I use client certificates to login with FTPS?](#faq_certs)
  - [How do I bundle an X509 certificate from a file?](#faq_x509)

**File Transfer FAQs**
  - [How can I track the progress of file transfers?](#faq_progress)
  - [How can I upload data created on the fly?](#faq_uploadbytes)
  - [How can I download data without saving it to disk?](#faq_downloadbytes)
  - [How can I resume downloading a file?](#faq_resumedownload)
  - [How can I resume uploading a file?](#faq_uploadmissing)
  - [How can I throttle the speed of upload/download?](#faq_throttle)
  - [How do I verify the hash/checksum of a file and retry if the checksum mismatches?](#faq_verifyhash)
  - [How do I append to a file?](#faq_append)
  - [How do I download files using the low-level API?](#faq_downloadlow)
  - [How can I upload/download files with Unicode filenames when my server does not support UTF8?](#faq_utf)

**File Management FAQs**
  - [How does GetListing() work internally?](#faq_listings)
  - [How does GetListing() return a recursive file listing?](#faq_recursivelist)
  - [What kind of hashing commands are supported?](#faq_hashing)

**Misc FAQs**
  - [What does `EnableThreadSafeDataConnections` do?](#faq_etsdc)
  - [How can I contribute some changes to FluentFTP?](#faq_fork)
  - [How do I submit a pull request?](#faq_fork)

**Very Common Issues**
  - [Unable to read data from the transport connection : An existing connection was forcibly closed by the remote host](https://github.com/robinrodricks/FluentFTP/issues/104)
  - [Timed out trying to read data from the socket stream!](https://github.com/robinrodricks/FluentFTP/issues/122)
  - [FTPS not working on Linux since SSL session resumption is not supported](https://github.com/robinrodricks/FluentFTP/issues/347)

**Common Issues**
  - [I'm getting login errors but I can login fine in Firefox/Filezilla](#faq_loginanon)
  - [FluentFTP fails to install in Visual Studio 2010 : 'System.Runtime' already has a dependency defined for 'FluentFTP'.](#trouble_install)
  - [After uploading a file with special characters like "Caffè.png" it appears as "Caff?.bmp" on the FTP server. The server supports only ASCII but "è" is ASCII. FileZilla can upload this file without problems.](#trouble_specialchars)
  - [I cannot delete a file if the filename contains Russian letters. FileZilla can delete this file without problems.](#trouble_specialchars2)
  - [I keep getting TimeoutException's in my Azure WebApp](#trouble_azure)
  - [Many commands don't work on Windows CE](#trouble_windowsce)
  - [After successfully transfering a single file with OpenWrite/OpenAppend, the subsequent files fail with some random error, like "Malformed PASV response"](#trouble_getreply)
  - [SSL Negotiation is very slow during FTPS login](#trouble_ssl)


## API

Complete API documentation for the `FtpClient` class, which handles all FTP/FTPS functionality.

**Note:** All methods support synchronous and asynchronous versions. Simply add the "Async" postfix to a method for `async`/`await` syntax in .NET 4.5+, or add the "Begin"/"End" prefix to a method for .NET 4.0 and below.

### Connection

  - **new FtpClient**() - Creates and returns a new FTP client instance.
  
  - **Host** - The FTP server IP or hostname. Required.
  
  - **Port** - The FTP port to connect to. **Default:** Auto (21 or 990 depending on FTPS config)
  
  - **Credentials** - The FTP username & password to use. Must be a valid user account registered with the server. **Default:** `anonymous/anonymous`
  
  - **Connect**() - Connects to an FTP server (uses TLS/SSL if configured).
  
  - **Disconnect**() - Closes the connection to the server immediately.
  
  - **AutoDetect**() - Automatically discover working FTP connection settings and return those connection profiles.
  
  - **AutoConnect**() - Automatically discover working FTP connection settings and use those to connect to the server.
  
  - **Execute**() - Execute a custom or unsupported command.
  
  - **IsConnected** - Checks if the connection is still alive.
  
  - **IsClone** - Checks if this control connection is a clone. **Default:** false.
  
  - **LastReply** - Returns the last `FtpReply` received from the server.

### Server
  
  - **ServerType** - Gets the type of the FTP server software that we're connected to, using the `FtpServer` enum. See the list of [supported FTP servers](#faq_servertype). **Default:** `FtpServer.Unknown`
  
  - **ServerOS** - Gets the operating system of the FTP server software that we're connected to, using the `FtpOS` enum. See the list of [supported operating systems](#faq_servertype). **Default:** `FtpOS.Unknown`
  
  - **SystemType** - Gets the type of system/server that we're connected to.
  
  - **Capabilities** - Gets the server capabilities (represented by flags).
  
  - **HasFeature**() - Checks if a specific feature (`FtpCapability`) is supported by the server.
  
### Directory Listing

  - **GetListing**() - Get a [file listing](#faq_listings) of the given directory. Add `FtpListOption.Recursive` to [recursively list](#faq_recursivelist) all the sub-directories as well. Returns one `FtpListItem` per file or folder with all available properties set. Each item contains:

	- `Type` : The type of the object. (File, Directory or Link)
	
	- `Name` : The name of the object. (minus the path)

	- `FullName` : The full file path of the object. If filenames look wrong, select the [correct encoding](#faq_utf).

	- `Created` : The created date/time of the object. **Default:** `DateTime.MinValue` if not provided by server.

	- `Modified` : The last modified date/time of the object. If you get incorrect values, try adding the `FtpListOption.Modify` flag which loads the modified date/time using another `MDTM` command. **Default:** `DateTime.MinValue` if not provided by server.

	- `Size` : The size of the file in bytes. If you get incorrect values, try adding the `FtpListOption.Size` flag which loads the file size using another `SIZE` command. **Default:** `0` if not provided by server.

	- `LinkTarget` : The full file path the link points to. Only filled for symbolic links. 

	- `LinkObject` : The file/folder the link points to. Only filled for symbolic links if `FtpListOption.DerefLink` flag is used.

	- `SpecialPermissions` : Gets special permissions such as Stiky, SUID and SGID.

	- `Chmod` : The CHMOD permissions of the object. For example 644 or 755. **Default:** `0` if not provided by server.

	- `OwnerPermissions` : User rights. Any combination of 'r', 'w', 'x' (using the `FtpPermission` enum). **Default:** `FtpPermission.None` if not provided by server.

	- `GroupPermissions` : Group rights. Any combination of 'r', 'w', 'x' (using the `FtpPermission` enum). **Default:** `FtpPermission.None` if not provided by server.

	- `OtherPermissions` : Other rights. Any combination of 'r', 'w', 'x' (using the `FtpPermission` enum). **Default:** `FtpPermission.None` if not provided by server.

	- `RawPermissions` : The raw permissions string received for this object. Use this if other permission properties are blank or invalid.

	- `Input` : The raw string that the server returned for this object. Helps debug if the above properties have been correctly parsed.
	
  - **GetNameListing**() - A simple command that only returns the list of file paths in the given directory, using the NLST command.

  - **GetObjectInfo()** - Get information for a single file or directory as an `FtpListItem`. It includes the type, date created, date modified, file size, permissions/chmod and link target (if any).


### Directory Transfer

  - **UploadDirectory**() - Uploads the specified directory onto the server. If any rules are provided then we only upload the files and folders matching all the rules. Returns one `FtpResult` per file or folder, containing its detailed transfer status. All exceptions during uploading are caught, and the exception is stored in the related `FtpResult` and uploading continues. Optionally [verifies the hash](#faq_verifyhash) of the files & retries transfer if hash mismatches. 
  
    - In *Mirror* mode, we will upload missing files, and delete any extra files from the server that are not present on disk. This is very useful when publishing an exact copy of a local folder onto an FTP server.
	
	- In *Update* mode, we will only upload missing files and preserve any extra files on the server. This is useful when you want to simply upload missing files to a server.

  - **DownloadDirectory**() - Downloads the specified directory onto the local file system. If any rules are provided then we only download the files and folders matching all the rules. Returns one `FtpResult` per file or folder, containing its detailed transfer status. All exceptions during downloading are caught, and the exception is stored in the related `FtpResult` and downloading continues. Optionally [verifies the hash](#faq_verifyhash) of a file & retries transfer if hash mismatches.
  
    - In *Mirror* mode, we will download missing files, and delete any extra files from disk that are not present on the server. This is very useful when creating an exact local backup of an FTP directory.
  
    - In *Update* mode, we will only download missing files and preserve any extra files on disk. This is useful when you want to simply download missing files from an FTP directory.


### File Transfer

<a name="highlevel"></a>
*High-level API:*

  - **Upload**() - Uploads a Stream or byte[] to the server. Returns true if succeeded, false if failed or file does not exist. Exceptions are thrown for critical errors. Supports very large files since it uploads data in chunks.

  - **Download**() - Downloads a file from the server to a Stream or byte[]. Returns true if succeeded, false if failed or file does not exist. Exceptions are thrown for critical errors. Supports very large files since it downloads data in chunks.

  - **UploadFile**() - Uploads a file from the local file system to the server. Use `FtpExists.Append` to resume a partial upload. Returns true if succeeded, false if failed or file does not exist. Exceptions are thrown for critical errors. Supports very large files since it uploads data in chunks. Optionally [verifies the hash](#faq_verifyhash) of a file & retries transfer if hash mismatches.

  - **DownloadFile**() - Downloads a file from the server to the local file system. Use `FtpLocalExists.Append` to resume a partial download. Returns true if succeeded, false if failed or file does not exist. Exceptions are thrown for critical errors. Supports very large files since it downloads data in chunks. Local directories are created if they do not exist. Optionally [verifies the hash](#faq_verifyhash) of a file & retries transfer if hash mismatches.

  - **UploadFiles**() - Uploads multiple files from the local file system to a single folder on the server. Returns the number of files uploaded. Skipped files are not counted. User-defined error handling for exceptions during file upload (ignore/abort/throw).  Optionally [verifies the hash](#faq_verifyhash) of a file & retries transfer if hash mismatches. Faster than calling `UploadFile()` multiple times.

  - **DownloadFiles**() - Downloads multiple files from server to a single directory on the local file system. Returns the number of files downloaded. Skipped files are not counted. User-defined error handling for exceptions during file download (ignore/abort/throw). Optionally [verifies the hash](#faq_verifyhash) of a file & retries transfer if hash mismatches.

<a name="lowlevel"></a>
*Low-level API:*

  - **OpenRead**() - *(Prefer using `Download()` for downloading to a `Stream` or `byte[]`)* Open a stream to the specified file for reading. Returns a [standard `Stream`](#stream-handling). Please call `GetReply()` after you have successfully transfered the file to read the "OK" command sent by the server and prevent stale data on the socket.
  
  - **OpenWrite**() - *(Prefer using `Upload()` for uploading a `Stream` or `byte[]`)* Opens a stream to the specified file for writing. Returns a [standard `Stream`](#stream-handling), any data written will overwrite the file, or create the file if it does not exist. Please call `GetReply()` after you have successfully transfered the file to read the "OK" command sent by the server and prevent stale data on the socket.
  
  - **OpenAppend**() - *(Prefer using `Upload()` with `FtpExists.Append` for uploading a `Stream` or `byte[]`)* Opens a stream to the specified file for appending. Returns a [standard `Stream`](#stream-handling), any data written wil be appended to the end of the file. Please call `GetReply()` after you have successfully transfered the file to read the "OK" command sent by the server and prevent stale data on the socket.


### File Management

*Working directory (relative paths are relative to this directory):*

  - **GetWorkingDirectory**() - Gets the full path of the current working directory.
  
  - **SetWorkingDirectory**() - Sets the full path of the current working directory. All relative paths are relative to the working directory.

*Directories:*

  - **DirectoryExists**() - Check if a directory exists on the server.
  
  - **CreateDirectory**() - Creates a directory on the server. If the parent directories do not exist they are also created.
  
  - **DeleteDirectory**() - Deletes the specified directory on the server. If it is not empty then all subdirectories and files are recursively deleted.
  
  - **MoveDirectory**() - Moves a directory from one place to another on the server. The destination directory is deleted before moving if `FtpExists.Overwrite` is used. Only throws exceptions for critical errors.

*Files:*

  - **FileExists**() - Check if a file exists on the server.
  
  - **DeleteFile**() - Deletes the specified file on the server.
  
  - **MoveFile**() - Moves a file from one directory to another on the server. The destination file is deleted before moving if `FtpExists.Overwrite` is used. Only throws exceptions for critical errors.
  
  - **Rename**() - Renames the file/directory on the server. Low level method that should NOT be used in most cases. Prefer `MoveFile()` and `MoveDirectory()`. Throws exceptions if the source does not exist, or if the destination already exists.
  
  - **GetModifiedTime**() - Gets the last modified date/time of the file or folder. Result may be in server timezone, local timezone or UTC, depending on `type` argument.
  
  - **SetModifiedTime**() - Modifies the last modified date/time of the file or folder. Input may be in server timezone, local timezone or UTC, depending on `type` argument.
  
  - **GetFileSize**() - Gets the size of the file in bytes, or -1 if not found.
  
  - **DereferenceLink**() - Recursively dereferences a symbolic link and returns the full path if found. The `MaximumDereferenceCount` property controls how deep we recurse before giving up.


### File Permissions

*Standard commands supported by most servers*

  - **GetChmod**() - Gets the CHMOD permissions of the file/folder, or 0 if not found.
  
  - **GetFilePermissions**() - Gets the permissions of the given file/folder as an FtpListItem object with all "Permission" properties set, or null if not found.

*Only supported by UNIX FTP servers which have the CHMOD extension installed and enabled.*

  - **Chmod**() - Modifies the permissions of the given file/folder, given the CHMOD value.
  
  - **SetFilePermissions**() - Modifies the permissions of the given file/folder, given seperate owner/group/other values (`FtpPermission` enum).


### File Hashing

*(Note: The [high-level file transfer API](#file-transfer) supports automatic hashing after upload/download).*

*Standard commands supported by most servers*

  - **HashAlgorithms** - Get the hash types supported by the server, if any (represented by flags).
  
  - **GetHash**() - Gets the hash of an object on the server using the currently selected hash algorithm. Supported algorithms are available in the `HashAlgorithms` property. You should confirm that it's not equal to `FtpHashAlgorithm.NONE` (which means the server does not support the HASH command).
  
  - **GetHashAlgorithm**() - Query the server for the currently selected hash algorithm for the HASH command. 
  
  - **SetHashAlgorithm**() - Selects a hash algorithm for the HASH command, and stores this selection on the server. 

*Non-standard commands supported by certain servers only. [Learn more](#faq_hashing)*

  - **GetChecksum**() - Retrieves a checksum of the given file using a checksumming method that the server supports, if any. The algorithm used goes in this order : HASH, MD5, XMD5, XSHA1, XSHA256, XSHA512, XCRC.
  
  - **GetMD5**() - Retrieves the MD5 checksum of the given file, if the server supports it.
  
  - **GetXMD5**() - Retrieves the MD5 checksum of the given file, if the server supports it.
  
  - **GetXSHA1**() - Retrieves the SHA1 checksum of the given file, if the server supports it.
  
  - **GetXSHA256**() - Retrieves the SHA256 checksum of the given file, if the server supports it.
  
  - **GetXSHA512**() - Retrieves the SHA512 checksum of the given file, if the server supports it.
  
  - **GetXCRC**() - Retrieves the CRC32 checksum of the given file, if the server supports it.


### Utilities

Please import `FluentFTP` to use these extension methods, or access them directly under the `FtpExtensions` class.

  - **GetFtpPath**(path) - Converts the specified local file/directory path into a valid FTP file system path
  
  - **GetFtpPath**(path, segments) - Creates a valid FTP path by appending the specified segments to this string
  
  - **GetFtpDirectoryName**(path) - Gets the parent directory path of the given file path
  
  - **GetFtpFileName**(path) - Gets the file name and extension (if any) from the path
  
  - **GetFtpDate**(date, styles) - Tries to convert the string FTP date representation into a date time object
  
  - **FileSizeToString**(bytes) - Converts a file size in bytes to a string representation (eg. `12345` becomes `12.3 KB`)

Please access these static methods directly under the `FtpClient` class.

  - **GetPublicIP**() - Use the Ipify service to calculate your public IP. Useful if you are behind a router or don't have a static IP.


### Logging

Please see these [FAQ entries](#faq_trace) for help on logging & debugging.

  - client.**OnLogEvent** - A property of `FtpClient`. Assign this to a callback that will be fired every time a message is logged.
  
  - FtpTrace.**LogFunctions** - Include high-level function calls in logs? **Default:** true.
  
  - FtpTrace.**LogIP** - Include server IP addresses in logs? **Default:** true.
  
  - FtpTrace.**LogUserName** - Include FTP usernames in logs? **Default:** true.
  
  - FtpTrace.**LogPassword** - Include FTP passwords in logs? **Default:** false.
  
  - FtpTrace.**LogPrefix** - Log all messages prefixed with "FluentFTP". **Default:** false.
  
  - FtpTrace.**WriteLine** - Log a message or error to all registered listeners.

*.NET Standard only*

  - FtpTrace.**LogToConsole** - Should FTP communication be be logged to the console? **Default:** false.
  
  - FtpTrace.**LogToFile** - Set this to a file path to append all FTP communication to it. **Default:** false.

*.NET Framework only*

  - FtpTrace.**FlushOnWrite** - Flush trace listeners after writing each command. **Default:** true.
  
  - FtpTrace.**AddListener** - Add a logger to the system. [Learn more](#faq_trace)
  
  - FtpTrace.**RemoveListener** - Remove a logger from the system.

  
  
## Settings

### FTP Settings

*You can [automatically detect FTP connection settings](#faq_autodetect) that work with your server.*

  - **DataConnectionType** - Active or Passive connection. **Default:** FtpDataConnectionType.AutoPassive (tries EPSV then PASV then gives up)
  
  - **Encoding** - Text encoding (ASCII or UTF8) used when talking with the server. ASCII is default, but upon connection, we switch to UTF8 if supported by the server. Manually setting this value overrides automatic detection. **Default:** Auto.
  
  - **InternetProtocolVersions** - Whether to use IPV4 and/or IPV6 when making a connection. All addresses returned during name resolution are tried until a successful connection is made. **Default:** Any.
  
  - **UngracefullDisconnection** - Disconnect from the server without sending QUIT. **Default:** false.
  
  - **SendHost** - Send the HOST command immediately after the handshake. Useful when you are using shared hosting and you need to inform the FTP server which domain you want to connect to. **Default:** false.
  
  - **SendHostDomain** - Controls which domain is sent with the HOST command. If this is null, then the Host parameter of the FTP client is sent. **Default:** null.
  
  
### Active FTP Settings

  - **ActivePorts** - List of ports to try using for Active FTP connections, or null to automatically select a port. **Default:** null.
  
  - **AddressResolver** - Delegate used for resolving local address, used for active data connections. This can be used in case you're behind a router, but port forwarding is configured to forward the ports from your router to your internal IP. In that case, we need to send the router's IP instead of our internal IP.
  
  

### FTPS Settings

*Set these before you call `Connect()`. You can [automatically detect FTPS connection settings](#faq_autodetect) that work with your server.*

  - **EncryptionMode** - Type of SSL to use, or none. Explicit is TLS, Implicit is SSL. **Default:** FtpEncryptionMode.None.
  
  - **DataConnectionEncryption** - Indicates if data channel transfers should be encrypted. **Default:** true.
  
  - **SslProtocols** - Encryption protocols to use. **Default:** SslProtocols.Default.
  
  - **SslBuffering** - Whether to use SSL Buffering to speed up data transfer during FTP operations. Turn this off if you are having random issues with FTPS/SSL file transfer. **Default:** FtpsBuffering.Auto.
  
  - **ClientCertificates** - X509 client certificates to be used in SSL authentication process. [Learn more.](#faq_certs)
  
  - **ValidateCertificate** - Event is fired to validate SSL certificates. If this event is not handled and there are errors validating the certificate the connection will be aborted.
  
  - **ValidateAnyCertificate** - Accept any SSL certificate received from the server and skip performing the validation using the `ValidateCertificate` callback. Useful for Powershell users. **Default:** false.
  
  - **ValidateCertificateRevocation** - Indicates if the certificate revocation list is checked during authentication. Useful when you need to maintain the certificate chain validation, but skip the certificate revocation check. **Default:** true.
  
  - **PlainTextEncryption** - Disable encryption immediately after connecting with FTPS, using the CCC command. This is useful when you have a FTP firewall that requires plaintext FTP, but your server mandates FTPS connections. **Default:** false.


  

### File Listing Settings

  - **ListingParser** - File listing parser to be used. Automatically calculated based on the type of the server, unless changed. File listing parsing has improved in 2017, but to use the older parsing routines please use `FtpParser.Legacy`. **Default:** `FtpParser.Auto`.
  
  - **ListingCulture** - Culture used to parse file listings. **Default:** `CultureInfo.InvariantCulture`.
  
  - **TimeConversion** - Controls how timestamps returned by the server are converted. The default setting assumes that all servers return UTC. **Default:** DateTimeStyles.AssumeUniversal.
  
  - **TimeOffset** - Time difference between server and client, in hours. If the server is located in Amsterdam and you are in Los Angeles then the time difference is 9 hours. **Default:** 0.
  
  - **RecursiveList** - Uses predefined logic to check if your server supports a recursive LIST command. Set this to `true` if you are sure your server supports recursive listing. (`LIST -R`).
  
  - **BulkListing** - If true, increases performance of GetListing by reading multiple lines of the file listing at once. If false then GetListing will read file listings line-by-line. If GetListing is having issues with your server, set it to false. **Default:** true.
  
  - **BulkListingLength** - Bytes to read during GetListing. Only honored if BulkListing is true. **Default:** 128.

  - **MaximumDereferenceCount** - The maximum depth of recursion that `DereferenceLink()` will follow symbolic links before giving up. **Default:** 20.
  


### File Transfer Settings

  - **RetryAttempts** - The retry attempts allowed when a verification failure occurs during download or upload. **Default:** 1.
  
  - **TransferChunkSize** - Chunk size (in bytes) used during upload/download of files. **Default:** 65536 (65 KB).
  
  - **UploadRateLimit** - Rate limit for uploads (in kbyte/s), honored by [high level API](#highlevel). **Default:** 0 (Unlimited).
  
  - **DownloadRateLimit** - Rate limit for downloads (in kbyte/s), honored by [high level API](#highlevel). **Default:** 0 (Unlimited).
  
  - **UploadDataType** - Upload files in ASCII or Binary mode? **Default:** FtpDataType.Binary.
  
  - **DownloadDataType** - Download files in ASCII or Binary mode? **Default:** FtpDataType.Binary.

  - **NoopInterval** - Time to wait (in milliseconds) between sending NOOP commands to keep the control socket alive during long file transfers. Setting this interval too low will have a negative impact on performance. Setting this interval to 0 disables NOOP commands altogether. Decrease this setting if you are getting timeouts during file transfers. [Read the PR notes for suggested values for this property.](https://github.com/robinrodricks/FluentFTP/pull/504) **Default:** 15000 (15 seconds).



### Timeout Settings

  - **ConnectTimeout** - Time to wait (in milliseconds) for a connection attempt to succeed, before giving up. **Default:** 15000 (15 seconds).
  
  - **ReadTimeout** - Time to wait (in milliseconds) for data to be read from the underlying stream, before giving up. Honored by all asynchronous methods as well. **Default:** 15000 (15 seconds).
  
  - **DataConnectionConnectTimeout** - Time to wait (in milliseconds) for a data connection to be established, before giving up. **Default:** 15000 (15 seconds).
  
  - **DataConnectionReadTimeout** - Time to wait (in milliseconds) for the server to send data on the data channel, before giving up. **Default:** 15000 (15 seconds).
  
  - **SocketPollInterval** - Time that must pass (in milliseconds) since the last socket activity before calling `Poll()` on the socket to test for connectivity. Setting this interval too low will have a negative impact on performance. Setting this interval to 0 disables Polling altogether. **Default:** 15000 (15 seconds).

  

### Socket Settings

  - **SocketKeepAlive** - Set `SocketOption.KeepAlive` on all future stream sockets. **Default:** false.
  
  - **StaleDataCheck** - Check if there is stale (unrequested data) sitting on the socket or not. In some cases the control connection may time out but before the server closes the connection it might send a 4xx response that was unexpected and can cause synchronization errors with transactions. To avoid this problem the Execute() method checks to see if there is any data available on the socket before executing a command. **Default:** true.
  
  - **EnableThreadSafeDataConnections** - Creates a new FTP connection for every file download and upload. This is slower but is a thread safe approach to make asynchronous operations on a single control connection transparent. Set this to `false` if your FTP server allows only one connection per username. [Learn more](#faq_etsdc)  **Default:** false.

