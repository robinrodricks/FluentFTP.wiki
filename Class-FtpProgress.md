## FtpProgress

Class to report FTP file transfer progress during upload or download of files. An instance of this class will automatically be created and provided to your callback every time some progress is made during file transfer. You will always get an event at the end of a transfer, even if the file was 0-bytes long. You should NOT need to create an instance of this class manually.

<a name='P-FluentFTP-FtpProgress-ETA'></a>
### ETA

A value representing the calculated 'Estimated time of arrival'.
Used to track the progress of an individual file transfer.

<a name='P-FluentFTP-FtpProgress-FileCount'></a>
### FileCount

Stores the total count of the files to be transfered.
Only used when transfering multiple files or an entire directory.

<a name='P-FluentFTP-FtpProgress-FileIndex'></a>
### FileIndex

Stores the 0-based index of the the file in the listing.
Only used when transfering multiple files or an entire directory.

<a name='P-FluentFTP-FtpProgress-LocalPath'></a>
### LocalPath

Stores the absolute local path of the the current file being transfered.

<a name='P-FluentFTP-FtpProgress-Progress'></a>
### Progress

A value between 0-100 indicating percentage complete, or -1 for indeterminate.
Used to track the progress of an individual file transfer.

<a name='P-FluentFTP-FtpProgress-RemotePath'></a>
### RemotePath

Stores the absolute remote path of the the current file being transfered.

<a name='P-FluentFTP-FtpProgress-TransferSpeed'></a>
### TransferSpeed

A value representing the current Transfer Speed in Bytes per seconds.
Used to track the progress of an individual file transfer.

<a name='M-FluentFTP-FtpProgress-TransferSpeedToString'></a>
### TransferSpeedToString()

Convert Transfer Speed (bytes per second) in human readable format