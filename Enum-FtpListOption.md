## FtpListOption

Flags that can dictate how a file listing is performed

<a name='F-FluentFTP-FtpListOption-AllFiles'></a>
### AllFiles

Show hidden/dot files. This only pertains to servers
that do not support the MLSD command. This option
makes use the non standard -a parameter to LIST to
tell the server to show hidden files. Since it's a
non-standard option it may not always work. MLSD listings
have no such option and whether or not a hidden file is
shown is at the discretion of the server.

<a name='F-FluentFTP-FtpListOption-Auto'></a>
### Auto

Tries machine listings (MDTM command) if supported,
and if not then falls back to OS-specific listings (LIST command)

<a name='F-FluentFTP-FtpListOption-DerefLinks'></a>
### DerefLinks

Try to dereference symbolic links, and stored the linked file/directory in FtpListItem.LinkObject

<a name='F-FluentFTP-FtpListOption-ForceList'></a>
### ForceList

Force the use of OS-specific listings (LIST command) even if
machine listings (MLSD command) are supported by the server

<a name='F-FluentFTP-FtpListOption-ForceNameList'></a>
### ForceNameList

Force the use of the NLST command (the slowest mode) even if machine listings
and OS-specific listings are supported by the server

<a name='F-FluentFTP-FtpListOption-IncludeSelfAndParent'></a>
### IncludeSelfAndParent

Include two extra items into the listing, for the current directory (".")
and the parent directory (".."). Meaningless unless you want these two
items for some reason.

<a name='F-FluentFTP-FtpListOption-Modify'></a>
### Modify

Load the modify date using MDTM when it could not
be parsed from the server listing. This only pertains
to servers that do not implement the MLSD command.

<a name='F-FluentFTP-FtpListOption-NameList'></a>
### NameList

Use the NLST command instead of LIST for a reliable file listing

<a name='F-FluentFTP-FtpListOption-NoPath'></a>
### NoPath

Do not retrieve path when no path is supplied to GetListing(),
instead just execute LIST with no path argument.

<a name='F-FluentFTP-FtpListOption-Recursive'></a>
### Recursive

Gets files within subdirectories as well. Adds the -r option to the LIST command.
Some servers may not support this feature.

<a name='F-FluentFTP-FtpListOption-Size'></a>
### Size

Load the file size using the SIZE command when it
could not be parsed from the server listing. This
only pertains to servers that do not support the
MLSD command.

<a name='F-FluentFTP-FtpListOption-SizeModify'></a>
### SizeModify

Combines the Modify and Size flags

<a name='F-FluentFTP-FtpListOption-UseLS'></a>
### UseLS

Sets the ForceList flag and uses \`LS' instead of \`LIST' as the
command for getting a directory listing. This option overrides
ForceNameList and ignores the AllFiles flag.

<a name='F-FluentFTP-FtpListOption-UseStat'></a>
### UseStat

Force the use of STAT command for getting file listings