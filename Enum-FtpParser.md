## FtpParser

The type of response the server responded with

<a name='F-FluentFTP-FtpParser-Auto'></a>
### Auto

Automatically detect the file listing parser to use based on the FTP server (SYST command).

<a name='F-FluentFTP-FtpParser-IBM'></a>
### IBM

File listing parser for IBM OS400.

<a name='F-FluentFTP-FtpParser-Legacy'></a>
### Legacy

Use the legacy parser (for older projects that depend on the pre-2017 parser routines).

<a name='F-FluentFTP-FtpParser-Machine'></a>
### Machine

Machine listing parser, works on any FTP server supporting the MLST/MLSD commands.

<a name='F-FluentFTP-FtpParser-NonStop'></a>
### NonStop

File listing parser for Tandem/Nonstop Guardian OS.

<a name='F-FluentFTP-FtpParser-Unix'></a>
### Unix

File listing parser for Unix.

<a name='F-FluentFTP-FtpParser-UnixAlt'></a>
### UnixAlt

Alternate parser for Unix. Use this if the default one does not work.

<a name='F-FluentFTP-FtpParser-VMS'></a>
### VMS

File listing parser for Vax/VMS/OpenVMS.

<a name='F-FluentFTP-FtpParser-Windows'></a>
### Windows

File listing parser for Windows/IIS.