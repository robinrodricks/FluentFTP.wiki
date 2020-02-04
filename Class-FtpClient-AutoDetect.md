## FtpClient.AutoDetect()

<a name='M-FluentFTP-FtpClient-AutoDetect-System-Boolean-'></a>
### AutoDetect(firstOnly)

Automatic FTP and FTPS connection negotiation.
This method tries every possible combination of the FTP connection properties, and returns the list of successful connection profiles.
You can configure it to stop after finding the first successful profile, or to collect all successful profiles.
You can then generate code for the profile using the FtpProfile.ToCode method.
If no successful profiles are found, a blank list is returned.

##### Returns

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| firstOnly | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Find all successful profiles (false) or stop after finding the first successful profile (true)? |
