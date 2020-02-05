## FtpVerify

Defines if additional verification and actions upon failure that should be performed when uploading/downloading files using the high-level APIs.  Ignored if the FTP server does not support any hashing algorithms.

<a name='F-FluentFTP-FtpVerify-None'></a>
### None

No verification of the file is performed

<a name='F-FluentFTP-FtpVerify-Retry'></a>
### Retry

The checksum of the file is verified, if supported by the server.
If the checksum comparison fails then we retry the download/upload a specified amount of times before giving up.

<a name='F-FluentFTP-FtpVerify-Delete'></a>
### Delete

The checksum of the file is verified, if supported by the server.
If the checksum comparison fails then the failed file will be deleted.
If combined with FtpVerify.Retry, then the deletion will occur if it fails upon the final retry.

<a name='F-FluentFTP-FtpVerify-Throw'></a>
### Throw

The checksum of the file is verified, if supported by the server.
If the checksum comparison fails then an exception will be thrown.
If combined with FtpVerify.Retry, then the throw will upon the failure of the final retry, and/or if combined with FtpVerify.Delete method will throw after the deletion is processed.

<a name='F-FluentFTP-FtpVerify-OnlyChecksum'></a>
### OnlyChecksum

The checksum of the file is verified, if supported by the server.
If the checksum comparison fails then the method returns false and no other action is taken.

<a name="faq_verifyhash"></a>
## How do I verify the hash/checksum of a file and retry if the checksum mismatches?

See this [FAQ entry](https://github.com/robinrodricks/FluentFTP/wiki/File-Hashing#faq_verifyhash).