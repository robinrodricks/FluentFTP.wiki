## API

<a name="highlevel"></a>
*High-level API:*

  - **[Upload](https://github.com/robinrodricks/FluentFTP/wiki/Class-FtpClient-Upload)**() - Uploads a `Stream` or `byte[]` to the server. Returns true if succeeded, false if failed or file does not exist. Exceptions are thrown for critical errors. Supports very large files since it uploads data in chunks.

  - **[Download](https://github.com/robinrodricks/FluentFTP/wiki/Class-FtpClient-Download)**() - Downloads a file from the server to a `Stream` or `byte[]`. Returns true if succeeded, false if failed or file does not exist. Exceptions are thrown for critical errors. Supports very large files since it downloads data in chunks.

  - **[UploadFile](https://github.com/robinrodricks/FluentFTP/wiki/Class-FtpClient-UploadFile)**() - Uploads a file from the local file system to the server. Use `FtpRemoteExists.Resume` to resume a partial upload and `FtpRemoteExists.AddToEnd` to append the given data to the end. Returns [`FtpStatus`](https://github.com/robinrodricks/FluentFTP/wiki/Enum-FtpStatus) to indicate success, skipped or failed. Exceptions are thrown for critical errors. Supports very large files since it uploads data in chunks. Optionally [verifies the hash](https://github.com/robinrodricks/FluentFTP/wiki/File-Hashing#faq_verifyhash) of a file & retries transfer if hash mismatches. Provides detailed progress tracking and metrics via callbacks by sending an [`FtpProgress`](https://github.com/robinrodricks/FluentFTP/wiki/Class-FtpProgress) object.

  - **[DownloadFile](https://github.com/robinrodricks/FluentFTP/wiki/Class-FtpClient-DownloadFile)**() - Downloads a file from the server to the local file system. Use `FtpLocalExists.Resume` to resume a partial download. Returns [`FtpStatus`](https://github.com/robinrodricks/FluentFTP/wiki/Enum-FtpStatus) to indicate success, skipped or failed. Exceptions are thrown for critical errors. Supports very large files since it downloads data in chunks. Local directories are created if they do not exist. Optionally [verifies the hash](https://github.com/robinrodricks/FluentFTP/wiki/File-Hashing#faq_verifyhash) of a file & retries transfer if hash mismatches. Provides detailed progress tracking and metrics via callbacks by sending an [`FtpProgress`](https://github.com/robinrodricks/FluentFTP/wiki/Class-FtpProgress) object.

  - **[UploadFiles](https://github.com/robinrodricks/FluentFTP/wiki/Class-FtpClient-UploadFiles)**() - Uploads multiple files from the local file system to a single folder on the server. Returns the number of files uploaded. Skipped files are not counted. User-defined error handling for exceptions during file upload (ignore/abort/throw).  Optionally [verifies the hash](https://github.com/robinrodricks/FluentFTP/wiki/File-Hashing#faq_verifyhash) of a file & retries transfer if hash mismatches. Faster than calling `UploadFile()` multiple times. Provides detailed progress tracking and metrics via callbacks by sending an [`FtpProgress`](https://github.com/robinrodricks/FluentFTP/wiki/Class-FtpProgress) object.

  - **[DownloadFiles](https://github.com/robinrodricks/FluentFTP/wiki/Class-FtpClient-DownloadFiles)**() - Downloads multiple files from server to a single directory on the local file system. Returns the number of files downloaded. Skipped files are not counted. User-defined error handling for exceptions during file download (ignore/abort/throw). Optionally [verifies the hash](https://github.com/robinrodricks/FluentFTP/wiki/File-Hashing#faq_verifyhash) of a file & retries transfer if hash mismatches. Provides detailed progress tracking and metrics via callbacks by sending an [`FtpProgress`](https://github.com/robinrodricks/FluentFTP/wiki/Class-FtpProgress) object.

<a name="lowlevel"></a>
*Low-level API:*

  - **[OpenRead](https://github.com/robinrodricks/FluentFTP/wiki/Class-FtpClient-OpenRead)**() - *(Prefer using `Download()` for downloading to a `Stream` or `byte[]`)* Open a stream to the specified file for reading. Returns a [standard `Stream`](#stream-handling). Please call `GetReply()` after you have successfully transfered the file to read the "OK" command sent by the server and prevent stale data on the socket.
  
  - **[OpenWrite](https://github.com/robinrodricks/FluentFTP/wiki/Class-FtpClient-OpenWrite)**() - *(Prefer using `Upload()` for uploading a `Stream` or `byte[]`)* Opens a stream to the specified file for writing. Returns a [standard `Stream`](#stream-handling), any data written will overwrite the file, or create the file if it does not exist. Please call `GetReply()` after you have successfully transfered the file to read the "OK" command sent by the server and prevent stale data on the socket.
  
  - **[OpenAppend](https://github.com/robinrodricks/FluentFTP/wiki/Class-FtpClient-OpenAppend)**() - *(Prefer using `Upload()` with `FtpRemoteExists.AddToEnd` for uploading a `Stream` or `byte[]`)* Opens a stream to the specified file for appending. Returns a [standard `Stream`](#stream-handling), any data written wil be appended to the end of the file. Please call `GetReply()` after you have successfully transfered the file to read the "OK" command sent by the server and prevent stale data on the socket.


## Settings

### To increase file transfer speed
  
  - **TransferChunkSize** - Chunk size (in bytes) used during upload/download of files. **Default:** 65536 (65 KB).

  - **LocalFileBufferSize** - Buffer size (in bytes) used for reading and writing files on the local file system. **Default:** 4096 (4 KB).

### To limit file transfer speed
  
  - **UploadRateLimit** - Rate limit for uploads (in kbyte/s), honored by [high level API](#highlevel). **Default:** 0 (Unlimited).
  
  - **DownloadRateLimit** - Rate limit for downloads (in kbyte/s), honored by [high level API](#highlevel). **Default:** 0 (Unlimited).
  
### To configure transfer methods

  - **UploadDataType** - Upload files in ASCII or Binary mode? **Default:** `FtpDataType.Binary`.
  
  - **DownloadDataType** - Download files in ASCII or Binary mode? **Default:** `FtpDataType.Binary`.

  - **DownloadZeroByteFiles** - If zero-byte files should be downloaded or not. **Default:** true.

  - **RetryAttempts** - The retry attempts allowed when a verification failure occurs during download or upload. **Default:** 1.
  
  - **NoopInterval** - Time to wait (in milliseconds) between sending NOOP commands to keep the control socket alive during long file transfers. Setting this interval too low will have a negative impact on performance. Setting this interval to 0 disables NOOP commands altogether. Decrease this setting if you are getting timeouts during file transfers. [Read the PR notes for suggested values for this property.](https://github.com/robinrodricks/FluentFTP/pull/504) **Default:** 15000 (15 seconds).



## Examples 

### C#

- _High-level API_

  - [DownloadFile.cs](https://github.com/robinrodricks/FluentFTP/blob/master/FluentFTP.CSharpExamples/DownloadFile.cs)
  - [DownloadManyFiles.cs](https://github.com/robinrodricks/FluentFTP/blob/master/FluentFTP.CSharpExamples/DownloadManyFiles.cs)
  - [DownloadFileWithProgress.cs](https://github.com/robinrodricks/FluentFTP/blob/master/FluentFTP.CSharpExamples/DownloadFileWithProgress.cs)
  - [UploadFile.cs](https://github.com/robinrodricks/FluentFTP/blob/master/FluentFTP.CSharpExamples/UploadFile.cs)
  - [UploadManyFiles.cs](https://github.com/robinrodricks/FluentFTP/blob/master/FluentFTP.CSharpExamples/UploadManyFiles.cs)
  - [UploadFileWithProgress.cs](https://github.com/robinrodricks/FluentFTP/blob/master/FluentFTP.CSharpExamples/UploadFileWithProgress.cs)

- _Low-level API_

  - [OpenAppend.cs](https://github.com/robinrodricks/FluentFTP/blob/master/FluentFTP.CSharpExamples/OpenAppend.cs)
  - [OpenRead.cs](https://github.com/robinrodricks/FluentFTP/blob/master/FluentFTP.CSharpExamples/OpenRead.cs)
  - [OpenWrite.cs](https://github.com/robinrodricks/FluentFTP/blob/master/FluentFTP.CSharpExamples/OpenWrite.cs)

### VB.NET

- _High-level API_

  - [DownloadFile.vb](https://github.com/robinrodricks/FluentFTP/blob/master/FluentFTP.VBExamples/DownloadFile.vb)
  - [DownloadManyFiles.vb](https://github.com/robinrodricks/FluentFTP/blob/master/FluentFTP.VBExamples/DownloadManyFiles.vb)
  - [DownloadFileWithProgress.vb](https://github.com/robinrodricks/FluentFTP/blob/master/FluentFTP.VBExamples/DownloadFileWithProgress.vb)
  - [UploadFile.vb](https://github.com/robinrodricks/FluentFTP/blob/master/FluentFTP.VBExamples/UploadFile.vb)
  - [UploadManyFiles.vb](https://github.com/robinrodricks/FluentFTP/blob/master/FluentFTP.VBExamples/UploadManyFiles.vb)
  - [UploadFileWithProgress.vb](https://github.com/robinrodricks/FluentFTP/blob/master/FluentFTP.VBExamples/UploadFileWithProgress.vb)

- _Low-level API_

  - [OpenAppend.vb](https://github.com/robinrodricks/FluentFTP/blob/master/FluentFTP.VBExamples/OpenAppend.vb)
  - [OpenRead.vb](https://github.com/robinrodricks/FluentFTP/blob/master/FluentFTP.VBExamples/OpenRead.vb)
  - [OpenWrite.vb](https://github.com/robinrodricks/FluentFTP/blob/master/FluentFTP.VBExamples/OpenWrite.vb)


<a name="faq_progress"></a>
## How can I track the progress of file transfers?

All of the [high-level methods](#highlevel) provide a `progress` argument that can be used to track upload/download progress.

To use this, first create a callback method to provide to the Upload/Download method. This will be called with an `FtpProgress` object, containing the percentage transferred as well as various statistics.

If you are creating your UI in WinForms, create a `ProgressBar` with the `Minimum` = 0 and `Maximum` = 100.

*Using the asynchronous API:*
```cs
// Callback method that accepts a FtpProgress object
Progress<FtpProgress> progress = new Progress<FtpProgress>(x => {

	// When progress in unknown, -1 will be sent
	if (x.Progress < 0){
		progressBar.IsIndeterminate = true;
	}else{
		progressBar.IsIndeterminate = false;
		progressBar.Value = x;
	}
});
```

*Using the synchronous API:*
```cs
// Callback method that accepts a FtpProgress object
Action<FtpProgress> progress = new Action<FtpProgress>(x => {

	// When progress in unknown, -1 will be sent
	if (x.Progress < 0){
		progressBar.IsIndeterminate = true;
	}else{
		progressBar.IsIndeterminate = false;
		progressBar.Value = x;
	}
});
```

Now call the Upload/Download method providing the new `progress` object that you just created.

*Using the asynchronous API:*
```cs
await client.DownloadFileAsync(localPath, remotePath, FtpLocalExists.Overwrite, FluentFTP.FtpVerify.Retry, progress);
```

*Using the synchronous API:*
```cs
client.DownloadFile(localPath, remotePath, FtpLocalExists.Overwrite, FluentFTP.FtpVerify.Retry, progress);
```

For .NET 2.0 users, pass an implementation of the `IProgress` class. The `Report()` method of the object you pass will be called with the progress value.



<a name="faq_uploadbytes"></a>
## How can I upload data created on the fly?

Use Upload() for uploading a `Stream` or `byte[]`.



<a name="faq_downloadbytes"></a>
## How can I download data without saving it to disk?

Use Download() for downloading to a `Stream` or `byte[]`.



<a name="faq_resumedownload"></a>
## How can I resume downloading a file?

Use DownloadFile() or DownloadFiles() with the `existsMode` set to `FtpLocalExists.Append`.

```cs
// download only the missing part of the file
// by comparing its file size to the size of the local file
client.DownloadFile(@"C:\MyVideo.mp4", "/htdocs/MyVideo.mp4", FtpLocalExists.Append);
```

Other options are:

  - `FtpLocalExists.Skip` - If the local file exists, we blindly skip downloading it without any more checks.
  
  - `FtpLocalExists.Overwrite` - If the local file exists, we restart the download and overwrite the file. 
  
  - `FtpLocalExists.Append` - If the local file exists, we resume the download by checking the local file size, and append the missing data to the file.



<a name="faq_uploadmissing"></a>
## How can I resume uploading a file?

Using the new UploadFile() API:
```cs
// we compare the length of the offline file vs the online file,
// and only write the missing part to the server
client.UploadFile("C:\bigfile.iso", "/htdocs/bigfile.iso", FtpRemoteExists.Resume);
```



<a name="faq_throttle"></a>
## How can I throttle the speed of upload/download?

Set the `UploadRateLimit` and `DownloadRateLimit` properties to control the speed of data transfer. Only honored by the [high-level API](#highlevel), for both the synchronous and async versions, such as:

- Upload() / Download()
- UploadFile() / DownloadFile()
- UploadFiles() / DownloadFiles()

See this [post](https://github.com/robinrodricks/FluentFTP/pull/446#issuecomment-528769465) for more information on the recent improvements to throttling.



<a name="faq_append"></a>
## How do I append to a file?

Using the UploadFile() API to upload only the newly added part of the file (eg. for log files):
```cs
// append data to an existing copy of the file
File.AppendAllText(@"C:\readme.txt", "text to be appended" + Environment.NewLine);

// only the new part of readme.txt will be written to the server
client.UploadFile("C:\readme.txt", "/htdocs/readme.txt", FtpRemoteExists.Resume);
```

Using the UploadFile() API to upload the given file to the end of the remote file:
```cs
// the entire readme.txt will be written to the end of the file on the serer
client.UploadFile("C:\readme.txt", "/htdocs/readme.txt", FtpRemoteExists.AddToEnd);
```

Using the stream-based OpenAppend() API:
```cs
using (FtpClient conn = new FtpClient()) {
	conn.Host = "localhost";
	conn.Credentials = new NetworkCredential("ftptest", "ftptest");
	
	using (Stream ostream = conn.OpenAppend("/full/or/relative/path/to/file")) {
		try {
			ostream.Position = ostream.Length;
			var sr = new StreamWriter(ostream);
			sr.WriteLine(...);
		}
		finally {
			ostream.Close();
			conn.GetReply(); // to read the success/failure response from the server
		}
	}
}
```



<a name="faq_downloadlow"></a>
## How do I download files using the low-level API?

Using the OpenRead() API:

```cs
// create remote FTP stream and local file stream
using (var remoteFileStream = client.OpenRead(remotePath, FtpDataType.Binary)){
	using (var newFileStream = File.Create(localPath)){
	
		// read 8KB at a time (you can increase this)
		byte[] buffer = new byte[8 * 1024];

		// download file to local stream
		int len;
		while ((len = remoteFileStream.Read(buffer, 0, buffer.Length)) > 0){
			newFileStream.Write(buffer, 0, len);
		}
	}
}

// read the FTP response and prevent stale data on the socket
client.GetReply();
```




<a name="faq_utf"></a>
## How can I upload/download files with Unicode filenames when my server does not support UTF8?

Set the [connection encoding](#faq_utf) manually to ensure that special characters work properly.

The default codepage that you should use is `1252 Windows Western`. It has support for English + European characters (accented chars).

```cs
client.Encoding = System.Text.Encoding.GetEncoding(1252); // ANSI codepage 1252 (Windows Western)
```

Here is the full list of codepages based on the charset you need:

  - 874 – English + Thai
  - 1250 – English + Central Europe
  - 1251 – English + Cyrillic (Russian)
  - 1252 – English + European (accented characters)
  - 1253 – English + Greek
  - 1254 – English + Turkish
  - 1255 – English + Hebrew
  - 1256 – English + Arabic
  - 1257 – English + Baltic
  - 1258 – English + Vietnamese