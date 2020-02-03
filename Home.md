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

**Misc FAQs**
  - [What does `EnableThreadSafeDataConnections` do?](#faq_etsdc)
  - [How can I contribute some changes to FluentFTP?](#faq_fork)
  - [How do I submit a pull request?](#faq_fork)



## API

Complete API documentation for the `FtpClient` class, which handles all FTP/FTPS functionality.

**Note:** All methods support synchronous and asynchronous versions. Simply add the "Async" postfix to a method for `async`/`await` syntax in .NET 4.5+, or add the "Begin"/"End" prefix to a method for .NET 4.0 and below.
