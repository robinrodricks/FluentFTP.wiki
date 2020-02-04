## FtpRule

Base class used for all FTP Rules. Extend this class to create custom rules.
You only need to provide an implementation for IsAllowed, and add any custom arguments that you require.

<a name='M-FluentFTP-Rules-FtpRule-IsAllAllowed-System-Collections-Generic-List{FluentFTP-Rules-FtpRule},FluentFTP-FtpListItem-'></a>
### IsAllAllowed()

Returns true if the object has passed all the rules.

<a name='M-FluentFTP-Rules-FtpRule-IsAllowed-FluentFTP-FtpListItem-'></a>
### IsAllowed()

Returns true if the object has passed this rules.