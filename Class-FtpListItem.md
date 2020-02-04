## FtpListItem

Represents a file system object on the server

<a name='M-FluentFTP-FtpListItem-#ctor'></a>
### #ctor()

Blank constructor; Fill args manually.

NOTE TO USER : You should not need to construct this class manually except in advanced cases. Typically constructed by GetListing().

<a name='M-FluentFTP-FtpListItem-#ctor-System-String,System-String,System-Int64,System-Boolean,System-DateTime@-'></a>
### #ctor()

Constructor with mandatory args filled.

NOTE TO USER : You should not need to construct this class manually except in advanced cases. Typically constructed by GetListing().

<a name='F-FluentFTP-FtpListItem-Chmod'></a>
### Chmod

Gets the file permissions in the CHMOD format.

<a name='F-FluentFTP-FtpListItem-Created'></a>
### Created

Gets the created date of the object.

<a name='F-FluentFTP-FtpListItem-FullName'></a>
### FullName

Gets the full path name to the object.

<a name='F-FluentFTP-FtpListItem-GroupPermissions'></a>
### GroupPermissions

Gets the group permissions.

<a name='F-FluentFTP-FtpListItem-Input'></a>
### Input

Gets the input string that was parsed to generate the
values in this object.

<a name='F-FluentFTP-FtpListItem-LinkCount'></a>
### LinkCount

Gets the number of links pointing to this file. Only supplied by Unix servers.

<a name='F-FluentFTP-FtpListItem-LinkObject'></a>
### LinkObject

Gets the object that the LinkTarget points to. This property is null unless you pass the
[DerefLinks](#F-FluentFTP-FtpListOption-DerefLinks 'FluentFTP.FtpListOption.DerefLinks') flag in which case GetListing() will try to resolve
the target itself.

<a name='F-FluentFTP-FtpListItem-LinkTarget'></a>
### LinkTarget

Gets the target a symbolic link points to.

<a name='F-FluentFTP-FtpListItem-Modified'></a>
### Modified

Gets the last write time of the object.

<a name='F-FluentFTP-FtpListItem-OthersPermissions'></a>
### OthersPermissions

Gets the others permissions.

<a name='F-FluentFTP-FtpListItem-OwnerPermissions'></a>
### OwnerPermissions

Gets the owner permissions.

<a name='F-FluentFTP-FtpListItem-RawGroup'></a>
### RawGroup

Gets the raw string received for the file's GROUP permissions.
Use this if the other properties are blank/invalid.

<a name='F-FluentFTP-FtpListItem-RawOwner'></a>
### RawOwner

Gets the raw string received for the file's OWNER permissions.
Use this if the other properties are blank/invalid.

<a name='F-FluentFTP-FtpListItem-RawPermissions'></a>
### RawPermissions

Gets the raw string received for the file permissions.
Use this if the other properties are blank/invalid.

<a name='F-FluentFTP-FtpListItem-Size'></a>
### Size

Gets the size of the object.

<a name='F-FluentFTP-FtpListItem-SpecialPermissions'></a>
### SpecialPermissions

Gets special UNIX permissions such as Sticky, SUID and SGID.

<a name='F-FluentFTP-FtpListItem-SubType'></a>
### SubType

Gets the sub type of file system object.

<a name='F-FluentFTP-FtpListItem-Type'></a>
### Type

Gets the type of file system object.

<a name='P-FluentFTP-FtpListItem-Name'></a>
### Name

Gets the name of the object.

<a name='M-FluentFTP-FtpListItem-ToString'></a>
### ToString()

Returns a string representation of this object and its properties

##### Returns

A string representing this object