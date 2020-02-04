## FtpError

Defines how multi-file processes should handle a processing error.

##### Remarks

[Stop](#F-FluentFTP-FtpError-Stop 'FluentFTP.FtpError.Stop') & [Throw](#F-FluentFTP-FtpError-Throw 'FluentFTP.FtpError.Throw') Cannot Be Combined

<a name='F-FluentFTP-FtpError-DeleteProcessed'></a>
### DeleteProcessed

If any files have completed successfully (or failed after a partial download/upload) then should be deleted.  
This will simulate an all-or-nothing transaction downloading or uploading multiple files.  If this option is not
combined with [Stop](#F-FluentFTP-FtpError-Stop 'FluentFTP.FtpError.Stop') or [Throw](#F-FluentFTP-FtpError-Throw 'FluentFTP.FtpError.Throw') then the method will
continue to process all items whether if they are successful or not and then delete everything if a failure was
encountered at any point.

<a name='F-FluentFTP-FtpError-None'></a>
### None

No action is taken upon errors.  The method absorbs the error and continues.

<a name='F-FluentFTP-FtpError-Stop'></a>
### Stop

The method should stop processing any additional files and immediately return upon encountering an error.
Cannot be combined with [Throw](#F-FluentFTP-FtpError-Throw 'FluentFTP.FtpError.Throw')

<a name='F-FluentFTP-FtpError-Throw'></a>
### Throw

The method should stop processing any additional files and immediately throw the current error.
Cannot be combined with [Stop](#F-FluentFTP-FtpError-Stop 'FluentFTP.FtpError.Stop')
