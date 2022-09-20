### Implemented

- See list of all [implemented enhancements](https://github.com/robinrodricks/FluentFTP/issues?q=is%3Aissue+label%3Aenhancement+label%3Afixed+).
- See major enhancements in [v40](https://github.com/robinrodricks/FluentFTP/wiki/v40-Migration-Guide).

### Prioritized

Features that are hotly demanded and prioritized for future releases.

#### Events

- [Any event triggered to catch the disconnect events of connected FtpClient?](https://github.com/robinrodricks/FluentFTP/issues/727)

#### Upload/Download

- [Upload() verification and multiple stream upload ](https://github.com/robinrodricks/FluentFTP/issues/433)
- [How to get progress when uploading multiple files with UploadFiles?](https://github.com/robinrodricks/FluentFTP/issues/241)
- [Powershell - How to upload entire local directory recursively](https://github.com/robinrodricks/FluentFTP/issues/915)

#### GetListing path handling

- [GetListing problem with a pathname containing whitespaces and a server only supporting LIST](https://github.com/robinrodricks/FluentFTP/issues/755)
- [GetListing sometimes lists content of CWD instead of specified directory](https://github.com/robinrodricks/FluentFTP/issues/263)
- [GetListing() does not work with square brackets](https://github.com/robinrodricks/FluentFTP/issues/101)

### Planned

Features that are planned for future releases.

- [Add support for integration tests against Fubar Server](https://github.com/robinrodricks/FluentFTP/issues/955)
- [UploadFileAsync with Overwrite](https://github.com/robinrodricks/FluentFTP/issues/890)
- [DownloadDirectoryAsync not downloading relativly but always with full file name](https://github.com/robinrodricks/FluentFTP/issues/852)
- [Reconnection leads to loss of WorkingDirectory](https://github.com/robinrodricks/FluentFTP/issues/850)
- [DownloadDirectory may not work on custom systems due to internal FileListing](https://github.com/robinrodricks/FluentFTP/issues/772)
- [Access FTP Responses on data transfer connection during DownloadFile and UploadFile](https://github.com/robinrodricks/FluentFTP/issues/747)
- [General issues with UserAtHost proxy](https://github.com/robinrodricks/FluentFTP/issues/724)
- [Add “stopPosition” in “Download” method](https://github.com/robinrodricks/FluentFTP/issues/690)
- [FluentFTP gets out of sync when server sends "150 Opening BINARY mode data connection for file list" response](https://github.com/robinrodricks/FluentFTP/issues/669)
- [Timezone conversion issue - Version 33.x](https://github.com/robinrodricks/FluentFTP/issues/656)
- [Verifying Files from FTP to PC](https://github.com/robinrodricks/FluentFTP/issues/639)
- [UploadDirectory with FtpFolderSyncMode.Update reads all the remote folders and files](https://github.com/robinrodricks/FluentFTP/issues/616)
- [AutoConnectAsync is actually synchronous](https://github.com/robinrodricks/FluentFTP/issues/606)
- [How to limit connects in PASV model by DownloadDirectory?](https://github.com/robinrodricks/FluentFTP/issues/605)
- [Search by file pattern functionality in FtpClient](https://github.com/robinrodricks/FluentFTP/issues/602)
- [Upload Directory Mirror does not remove source nonexist directories](https://github.com/robinrodricks/FluentFTP/issues/601)
- [Upload files with replacement with newer ones](https://github.com/robinrodricks/FluentFTP/issues/596)
- [Data channel timed out due to not meeting the minimum bandwidth requirement](https://github.com/robinrodricks/FluentFTP/issues/571)
- [When PASV download fails it should fallback to PORT](https://github.com/robinrodricks/FluentFTP/issues/542)
- [Duplicate file or folder on the server](https://github.com/robinrodricks/FluentFTP/issues/537)
- [AutoDetect should get a file listing to check if it works](https://github.com/robinrodricks/FluentFTP/issues/534)
- [More checks for folder upload and download](https://github.com/robinrodricks/FluentFTP/issues/529)
- [Create API for parameter startpos in Upload method](https://github.com/robinrodricks/FluentFTP/issues/456)
- [Implement XDUPE to eliminate duplicate files in a folder](https://github.com/robinrodricks/FluentFTP/issues/430)
- [Upload() method does not have Retry implemented](https://github.com/robinrodricks/FluentFTP/issues/177)
- [Use transfer compression (ZLIB) to improve speeds](https://github.com/robinrodricks/FluentFTP/issues/93)
- [Handle edge cases of failure for RETR command](https://github.com/robinrodricks/FluentFTP/issues/51)