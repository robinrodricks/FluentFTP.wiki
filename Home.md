<a name='assembly'></a>
# FluentFTP

## Contents

- [FtpAuthenticationException](#T-FluentFTP-FtpAuthenticationException 'FluentFTP.FtpAuthenticationException')
  - [#ctor(code,message)](#M-FluentFTP-FtpAuthenticationException-#ctor-System-String,System-String- 'FluentFTP.FtpAuthenticationException.#ctor(System.String,System.String)')
  - [#ctor(reply)](#M-FluentFTP-FtpAuthenticationException-#ctor-FluentFTP-FtpReply- 'FluentFTP.FtpAuthenticationException.#ctor(FluentFTP.FtpReply)')
  - [#ctor()](#M-FluentFTP-FtpAuthenticationException-#ctor-System-Runtime-Serialization-SerializationInfo,System-Runtime-Serialization-StreamingContext- 'FluentFTP.FtpAuthenticationException.#ctor(System.Runtime.Serialization.SerializationInfo,System.Runtime.Serialization.StreamingContext)')
- [FtpCapability](#T-FluentFTP-FtpCapability 'FluentFTP.FtpCapability')
  - [AVBL](#F-FluentFTP-FtpCapability-AVBL 'FluentFTP.FtpCapability.AVBL')
  - [CCC](#F-FluentFTP-FtpCapability-CCC 'FluentFTP.FtpCapability.CCC')
  - [CLNT](#F-FluentFTP-FtpCapability-CLNT 'FluentFTP.FtpCapability.CLNT')
  - [CPSV](#F-FluentFTP-FtpCapability-CPSV 'FluentFTP.FtpCapability.CPSV')
  - [DSIZ](#F-FluentFTP-FtpCapability-DSIZ 'FluentFTP.FtpCapability.DSIZ')
  - [EPSV](#F-FluentFTP-FtpCapability-EPSV 'FluentFTP.FtpCapability.EPSV')
  - [HASH](#F-FluentFTP-FtpCapability-HASH 'FluentFTP.FtpCapability.HASH')
  - [HOST](#F-FluentFTP-FtpCapability-HOST 'FluentFTP.FtpCapability.HOST')
  - [LANG](#F-FluentFTP-FtpCapability-LANG 'FluentFTP.FtpCapability.LANG')
  - [MD5](#F-FluentFTP-FtpCapability-MD5 'FluentFTP.FtpCapability.MD5')
  - [MDTM](#F-FluentFTP-FtpCapability-MDTM 'FluentFTP.FtpCapability.MDTM')
  - [MFCT](#F-FluentFTP-FtpCapability-MFCT 'FluentFTP.FtpCapability.MFCT')
  - [MFF](#F-FluentFTP-FtpCapability-MFF 'FluentFTP.FtpCapability.MFF')
  - [MFMT](#F-FluentFTP-FtpCapability-MFMT 'FluentFTP.FtpCapability.MFMT')
  - [MLSD](#F-FluentFTP-FtpCapability-MLSD 'FluentFTP.FtpCapability.MLSD')
  - [MODE_Z](#F-FluentFTP-FtpCapability-MODE_Z 'FluentFTP.FtpCapability.MODE_Z')
  - [NONE](#F-FluentFTP-FtpCapability-NONE 'FluentFTP.FtpCapability.NONE')
  - [NOOP](#F-FluentFTP-FtpCapability-NOOP 'FluentFTP.FtpCapability.NOOP')
  - [PRET](#F-FluentFTP-FtpCapability-PRET 'FluentFTP.FtpCapability.PRET')
  - [REST](#F-FluentFTP-FtpCapability-REST 'FluentFTP.FtpCapability.REST')
  - [RMDA](#F-FluentFTP-FtpCapability-RMDA 'FluentFTP.FtpCapability.RMDA')
  - [SITE_MKDIR](#F-FluentFTP-FtpCapability-SITE_MKDIR 'FluentFTP.FtpCapability.SITE_MKDIR')
  - [SITE_RMDIR](#F-FluentFTP-FtpCapability-SITE_RMDIR 'FluentFTP.FtpCapability.SITE_RMDIR')
  - [SITE_SYMLINK](#F-FluentFTP-FtpCapability-SITE_SYMLINK 'FluentFTP.FtpCapability.SITE_SYMLINK')
  - [SITE_UTIME](#F-FluentFTP-FtpCapability-SITE_UTIME 'FluentFTP.FtpCapability.SITE_UTIME')
  - [SIZE](#F-FluentFTP-FtpCapability-SIZE 'FluentFTP.FtpCapability.SIZE')
  - [SSCN](#F-FluentFTP-FtpCapability-SSCN 'FluentFTP.FtpCapability.SSCN')
  - [STAT](#F-FluentFTP-FtpCapability-STAT 'FluentFTP.FtpCapability.STAT')
  - [THMB](#F-FluentFTP-FtpCapability-THMB 'FluentFTP.FtpCapability.THMB')
  - [UTF8](#F-FluentFTP-FtpCapability-UTF8 'FluentFTP.FtpCapability.UTF8')
  - [XCRC](#F-FluentFTP-FtpCapability-XCRC 'FluentFTP.FtpCapability.XCRC')
  - [XMD5](#F-FluentFTP-FtpCapability-XMD5 'FluentFTP.FtpCapability.XMD5')
  - [XSHA1](#F-FluentFTP-FtpCapability-XSHA1 'FluentFTP.FtpCapability.XSHA1')
  - [XSHA256](#F-FluentFTP-FtpCapability-XSHA256 'FluentFTP.FtpCapability.XSHA256')
  - [XSHA512](#F-FluentFTP-FtpCapability-XSHA512 'FluentFTP.FtpCapability.XSHA512')
- [FtpClient](#T-FluentFTP-FtpClient 'FluentFTP.FtpClient')
  - [#ctor()](#M-FluentFTP-FtpClient-#ctor 'FluentFTP.FtpClient.#ctor')
  - [#ctor()](#M-FluentFTP-FtpClient-#ctor-System-String- 'FluentFTP.FtpClient.#ctor(System.String)')
  - [#ctor()](#M-FluentFTP-FtpClient-#ctor-System-String,System-Net-NetworkCredential- 'FluentFTP.FtpClient.#ctor(System.String,System.Net.NetworkCredential)')
  - [#ctor()](#M-FluentFTP-FtpClient-#ctor-System-String,System-Int32,System-Net-NetworkCredential- 'FluentFTP.FtpClient.#ctor(System.String,System.Int32,System.Net.NetworkCredential)')
  - [#ctor()](#M-FluentFTP-FtpClient-#ctor-System-String,System-String,System-String- 'FluentFTP.FtpClient.#ctor(System.String,System.String,System.String)')
  - [#ctor()](#M-FluentFTP-FtpClient-#ctor-System-String,System-Int32,System-String,System-String- 'FluentFTP.FtpClient.#ctor(System.String,System.Int32,System.String,System.String)')
  - [#ctor()](#M-FluentFTP-FtpClient-#ctor-System-Uri- 'FluentFTP.FtpClient.#ctor(System.Uri)')
  - [#ctor()](#M-FluentFTP-FtpClient-#ctor-System-Uri,System-Net-NetworkCredential- 'FluentFTP.FtpClient.#ctor(System.Uri,System.Net.NetworkCredential)')
  - [#ctor()](#M-FluentFTP-FtpClient-#ctor-System-Uri,System-String,System-String- 'FluentFTP.FtpClient.#ctor(System.Uri,System.String,System.String)')
  - [#ctor()](#M-FluentFTP-FtpClient-#ctor-System-Uri,System-Int32,System-String,System-String- 'FluentFTP.FtpClient.#ctor(System.Uri,System.Int32,System.String,System.String)')
  - [OnLogEvent](#F-FluentFTP-FtpClient-OnLogEvent 'FluentFTP.FtpClient.OnLogEvent')
  - [_EPSVNotSupported](#F-FluentFTP-FtpClient-_EPSVNotSupported 'FluentFTP.FtpClient._EPSVNotSupported')
  - [_FileSizeASCIINotSupported](#F-FluentFTP-FtpClient-_FileSizeASCIINotSupported 'FluentFTP.FtpClient._FileSizeASCIINotSupported')
  - [_RecursiveListSupported](#F-FluentFTP-FtpClient-_RecursiveListSupported 'FluentFTP.FtpClient._RecursiveListSupported')
  - [m_asyncmethods](#F-FluentFTP-FtpClient-m_asyncmethods 'FluentFTP.FtpClient.m_asyncmethods')
  - [m_lastCommandUtc](#F-FluentFTP-FtpClient-m_lastCommandUtc 'FluentFTP.FtpClient.m_lastCommandUtc')
  - [m_lock](#F-FluentFTP-FtpClient-m_lock 'FluentFTP.FtpClient.m_lock')
  - [m_stream](#F-FluentFTP-FtpClient-m_stream 'FluentFTP.FtpClient.m_stream')
  - [ActivePorts](#P-FluentFTP-FtpClient-ActivePorts 'FluentFTP.FtpClient.ActivePorts')
  - [AddressResolver](#P-FluentFTP-FtpClient-AddressResolver 'FluentFTP.FtpClient.AddressResolver')
  - [BaseStream](#P-FluentFTP-FtpClient-BaseStream 'FluentFTP.FtpClient.BaseStream')
  - [BulkListing](#P-FluentFTP-FtpClient-BulkListing 'FluentFTP.FtpClient.BulkListing')
  - [BulkListingLength](#P-FluentFTP-FtpClient-BulkListingLength 'FluentFTP.FtpClient.BulkListingLength')
  - [Capabilities](#P-FluentFTP-FtpClient-Capabilities 'FluentFTP.FtpClient.Capabilities')
  - [CheckCapabilities](#P-FluentFTP-FtpClient-CheckCapabilities 'FluentFTP.FtpClient.CheckCapabilities')
  - [ClientCertificates](#P-FluentFTP-FtpClient-ClientCertificates 'FluentFTP.FtpClient.ClientCertificates')
  - [ConnectTimeout](#P-FluentFTP-FtpClient-ConnectTimeout 'FluentFTP.FtpClient.ConnectTimeout')
  - [ConnectionType](#P-FluentFTP-FtpClient-ConnectionType 'FluentFTP.FtpClient.ConnectionType')
  - [Credentials](#P-FluentFTP-FtpClient-Credentials 'FluentFTP.FtpClient.Credentials')
  - [DataConnectionConnectTimeout](#P-FluentFTP-FtpClient-DataConnectionConnectTimeout 'FluentFTP.FtpClient.DataConnectionConnectTimeout')
  - [DataConnectionEncryption](#P-FluentFTP-FtpClient-DataConnectionEncryption 'FluentFTP.FtpClient.DataConnectionEncryption')
  - [DataConnectionReadTimeout](#P-FluentFTP-FtpClient-DataConnectionReadTimeout 'FluentFTP.FtpClient.DataConnectionReadTimeout')
  - [DataConnectionType](#P-FluentFTP-FtpClient-DataConnectionType 'FluentFTP.FtpClient.DataConnectionType')
  - [DownloadDataType](#P-FluentFTP-FtpClient-DownloadDataType 'FluentFTP.FtpClient.DownloadDataType')
  - [DownloadRateLimit](#P-FluentFTP-FtpClient-DownloadRateLimit 'FluentFTP.FtpClient.DownloadRateLimit')
  - [EnableThreadSafeDataConnections](#P-FluentFTP-FtpClient-EnableThreadSafeDataConnections 'FluentFTP.FtpClient.EnableThreadSafeDataConnections')
  - [Encoding](#P-FluentFTP-FtpClient-Encoding 'FluentFTP.FtpClient.Encoding')
  - [EncryptionMode](#P-FluentFTP-FtpClient-EncryptionMode 'FluentFTP.FtpClient.EncryptionMode')
  - [HashAlgorithms](#P-FluentFTP-FtpClient-HashAlgorithms 'FluentFTP.FtpClient.HashAlgorithms')
  - [Host](#P-FluentFTP-FtpClient-Host 'FluentFTP.FtpClient.Host')
  - [InternetProtocolVersions](#P-FluentFTP-FtpClient-InternetProtocolVersions 'FluentFTP.FtpClient.InternetProtocolVersions')
  - [IsClone](#P-FluentFTP-FtpClient-IsClone 'FluentFTP.FtpClient.IsClone')
  - [IsConnected](#P-FluentFTP-FtpClient-IsConnected 'FluentFTP.FtpClient.IsConnected')
  - [IsDisposed](#P-FluentFTP-FtpClient-IsDisposed 'FluentFTP.FtpClient.IsDisposed')
  - [LastReply](#P-FluentFTP-FtpClient-LastReply 'FluentFTP.FtpClient.LastReply')
  - [ListingCulture](#P-FluentFTP-FtpClient-ListingCulture 'FluentFTP.FtpClient.ListingCulture')
  - [ListingParser](#P-FluentFTP-FtpClient-ListingParser 'FluentFTP.FtpClient.ListingParser')
  - [Lock](#P-FluentFTP-FtpClient-Lock 'FluentFTP.FtpClient.Lock')
  - [MaximumDereferenceCount](#P-FluentFTP-FtpClient-MaximumDereferenceCount 'FluentFTP.FtpClient.MaximumDereferenceCount')
  - [NoopInterval](#P-FluentFTP-FtpClient-NoopInterval 'FluentFTP.FtpClient.NoopInterval')
  - [PlainTextEncryption](#P-FluentFTP-FtpClient-PlainTextEncryption 'FluentFTP.FtpClient.PlainTextEncryption')
  - [Port](#P-FluentFTP-FtpClient-Port 'FluentFTP.FtpClient.Port')
  - [ReadTimeout](#P-FluentFTP-FtpClient-ReadTimeout 'FluentFTP.FtpClient.ReadTimeout')
  - [RecursiveList](#P-FluentFTP-FtpClient-RecursiveList 'FluentFTP.FtpClient.RecursiveList')
  - [RetryAttempts](#P-FluentFTP-FtpClient-RetryAttempts 'FluentFTP.FtpClient.RetryAttempts')
  - [SendHost](#P-FluentFTP-FtpClient-SendHost 'FluentFTP.FtpClient.SendHost')
  - [SendHostDomain](#P-FluentFTP-FtpClient-SendHostDomain 'FluentFTP.FtpClient.SendHostDomain')
  - [ServerOS](#P-FluentFTP-FtpClient-ServerOS 'FluentFTP.FtpClient.ServerOS')
  - [ServerType](#P-FluentFTP-FtpClient-ServerType 'FluentFTP.FtpClient.ServerType')
  - [SocketKeepAlive](#P-FluentFTP-FtpClient-SocketKeepAlive 'FluentFTP.FtpClient.SocketKeepAlive')
  - [SocketPollInterval](#P-FluentFTP-FtpClient-SocketPollInterval 'FluentFTP.FtpClient.SocketPollInterval')
  - [SslBuffering](#P-FluentFTP-FtpClient-SslBuffering 'FluentFTP.FtpClient.SslBuffering')
  - [SslProtocols](#P-FluentFTP-FtpClient-SslProtocols 'FluentFTP.FtpClient.SslProtocols')
  - [StaleDataCheck](#P-FluentFTP-FtpClient-StaleDataCheck 'FluentFTP.FtpClient.StaleDataCheck')
  - [SystemType](#P-FluentFTP-FtpClient-SystemType 'FluentFTP.FtpClient.SystemType')
  - [TimeConversion](#P-FluentFTP-FtpClient-TimeConversion 'FluentFTP.FtpClient.TimeConversion')
  - [TimeOffset](#P-FluentFTP-FtpClient-TimeOffset 'FluentFTP.FtpClient.TimeOffset')
  - [TransferChunkSize](#P-FluentFTP-FtpClient-TransferChunkSize 'FluentFTP.FtpClient.TransferChunkSize')
  - [UngracefullDisconnection](#P-FluentFTP-FtpClient-UngracefullDisconnection 'FluentFTP.FtpClient.UngracefullDisconnection')
  - [UploadDataType](#P-FluentFTP-FtpClient-UploadDataType 'FluentFTP.FtpClient.UploadDataType')
  - [UploadRateLimit](#P-FluentFTP-FtpClient-UploadRateLimit 'FluentFTP.FtpClient.UploadRateLimit')
  - [ValidateAnyCertificate](#P-FluentFTP-FtpClient-ValidateAnyCertificate 'FluentFTP.FtpClient.ValidateAnyCertificate')
  - [ValidateCertificateRevocation](#P-FluentFTP-FtpClient-ValidateCertificateRevocation 'FluentFTP.FtpClient.ValidateCertificateRevocation')
  - [Authenticate()](#M-FluentFTP-FtpClient-Authenticate 'FluentFTP.FtpClient.Authenticate')
  - [Authenticate()](#M-FluentFTP-FtpClient-Authenticate-System-String,System-String- 'FluentFTP.FtpClient.Authenticate(System.String,System.String)')
  - [AuthenticateAsync()](#M-FluentFTP-FtpClient-AuthenticateAsync-System-Threading-CancellationToken- 'FluentFTP.FtpClient.AuthenticateAsync(System.Threading.CancellationToken)')
  - [AuthenticateAsync()](#M-FluentFTP-FtpClient-AuthenticateAsync-System-String,System-String,System-Threading-CancellationToken- 'FluentFTP.FtpClient.AuthenticateAsync(System.String,System.String,System.Threading.CancellationToken)')
  - [AutoConnect()](#M-FluentFTP-FtpClient-AutoConnect 'FluentFTP.FtpClient.AutoConnect')
  - [AutoConnectAsync()](#M-FluentFTP-FtpClient-AutoConnectAsync-System-Threading-CancellationToken- 'FluentFTP.FtpClient.AutoConnectAsync(System.Threading.CancellationToken)')
  - [AutoDetect(firstOnly)](#M-FluentFTP-FtpClient-AutoDetect-System-Boolean- 'FluentFTP.FtpClient.AutoDetect(System.Boolean)')
  - [BeginConnect(callback,state)](#M-FluentFTP-FtpClient-BeginConnect-System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginConnect(System.AsyncCallback,System.Object)')
  - [BeginCreateDirectory(path,callback,state)](#M-FluentFTP-FtpClient-BeginCreateDirectory-System-String,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginCreateDirectory(System.String,System.AsyncCallback,System.Object)')
  - [BeginCreateDirectory(path,force,callback,state)](#M-FluentFTP-FtpClient-BeginCreateDirectory-System-String,System-Boolean,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginCreateDirectory(System.String,System.Boolean,System.AsyncCallback,System.Object)')
  - [BeginDeleteDirectory(path,callback,state)](#M-FluentFTP-FtpClient-BeginDeleteDirectory-System-String,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginDeleteDirectory(System.String,System.AsyncCallback,System.Object)')
  - [BeginDeleteDirectory(path,options,callback,state)](#M-FluentFTP-FtpClient-BeginDeleteDirectory-System-String,FluentFTP-FtpListOption,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginDeleteDirectory(System.String,FluentFTP.FtpListOption,System.AsyncCallback,System.Object)')
  - [BeginDeleteFile(path,callback,state)](#M-FluentFTP-FtpClient-BeginDeleteFile-System-String,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginDeleteFile(System.String,System.AsyncCallback,System.Object)')
  - [BeginDereferenceLink(item,recMax,callback,state)](#M-FluentFTP-FtpClient-BeginDereferenceLink-FluentFTP-FtpListItem,System-Int32,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginDereferenceLink(FluentFTP.FtpListItem,System.Int32,System.AsyncCallback,System.Object)')
  - [BeginDereferenceLink(item,callback,state)](#M-FluentFTP-FtpClient-BeginDereferenceLink-FluentFTP-FtpListItem,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginDereferenceLink(FluentFTP.FtpListItem,System.AsyncCallback,System.Object)')
  - [BeginDirectoryExists(path,callback,state)](#M-FluentFTP-FtpClient-BeginDirectoryExists-System-String,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginDirectoryExists(System.String,System.AsyncCallback,System.Object)')
  - [BeginDisconnect(callback,state)](#M-FluentFTP-FtpClient-BeginDisconnect-System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginDisconnect(System.AsyncCallback,System.Object)')
  - [BeginExecute(command,callback,state)](#M-FluentFTP-FtpClient-BeginExecute-System-String,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginExecute(System.String,System.AsyncCallback,System.Object)')
  - [BeginFileExists(path,callback,state)](#M-FluentFTP-FtpClient-BeginFileExists-System-String,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginFileExists(System.String,System.AsyncCallback,System.Object)')
  - [BeginGetChecksum(path,callback,state)](#M-FluentFTP-FtpClient-BeginGetChecksum-System-String,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginGetChecksum(System.String,System.AsyncCallback,System.Object)')
  - [BeginGetFileSize(path,callback,state)](#M-FluentFTP-FtpClient-BeginGetFileSize-System-String,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginGetFileSize(System.String,System.AsyncCallback,System.Object)')
  - [BeginGetHash(path,callback,state)](#M-FluentFTP-FtpClient-BeginGetHash-System-String,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginGetHash(System.String,System.AsyncCallback,System.Object)')
  - [BeginGetHashAlgorithm(callback,state)](#M-FluentFTP-FtpClient-BeginGetHashAlgorithm-System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginGetHashAlgorithm(System.AsyncCallback,System.Object)')
  - [BeginGetListing(callback,state)](#M-FluentFTP-FtpClient-BeginGetListing-System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginGetListing(System.AsyncCallback,System.Object)')
  - [BeginGetListing(path,callback,state)](#M-FluentFTP-FtpClient-BeginGetListing-System-String,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginGetListing(System.String,System.AsyncCallback,System.Object)')
  - [BeginGetListing(path,options,callback,state)](#M-FluentFTP-FtpClient-BeginGetListing-System-String,FluentFTP-FtpListOption,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginGetListing(System.String,FluentFTP.FtpListOption,System.AsyncCallback,System.Object)')
  - [BeginGetMD5(path,callback,state)](#M-FluentFTP-FtpClient-BeginGetMD5-System-String,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginGetMD5(System.String,System.AsyncCallback,System.Object)')
  - [BeginGetModifiedTime(path,type,callback,state)](#M-FluentFTP-FtpClient-BeginGetModifiedTime-System-String,FluentFTP-FtpDate,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginGetModifiedTime(System.String,FluentFTP.FtpDate,System.AsyncCallback,System.Object)')
  - [BeginGetNameListing(path,callback,state)](#M-FluentFTP-FtpClient-BeginGetNameListing-System-String,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginGetNameListing(System.String,System.AsyncCallback,System.Object)')
  - [BeginGetNameListing(callback,state)](#M-FluentFTP-FtpClient-BeginGetNameListing-System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginGetNameListing(System.AsyncCallback,System.Object)')
  - [BeginGetObjectInfo(path,dateModified,callback,state)](#M-FluentFTP-FtpClient-BeginGetObjectInfo-System-String,System-Boolean,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginGetObjectInfo(System.String,System.Boolean,System.AsyncCallback,System.Object)')
  - [BeginGetWorkingDirectory(callback,state)](#M-FluentFTP-FtpClient-BeginGetWorkingDirectory-System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginGetWorkingDirectory(System.AsyncCallback,System.Object)')
  - [BeginGetXCRC(path,callback,state)](#M-FluentFTP-FtpClient-BeginGetXCRC-System-String,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginGetXCRC(System.String,System.AsyncCallback,System.Object)')
  - [BeginGetXMD5(path,callback,state)](#M-FluentFTP-FtpClient-BeginGetXMD5-System-String,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginGetXMD5(System.String,System.AsyncCallback,System.Object)')
  - [BeginGetXSHA1(path,callback,state)](#M-FluentFTP-FtpClient-BeginGetXSHA1-System-String,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginGetXSHA1(System.String,System.AsyncCallback,System.Object)')
  - [BeginGetXSHA256(path,callback,state)](#M-FluentFTP-FtpClient-BeginGetXSHA256-System-String,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginGetXSHA256(System.String,System.AsyncCallback,System.Object)')
  - [BeginGetXSHA512(path,callback,state)](#M-FluentFTP-FtpClient-BeginGetXSHA512-System-String,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginGetXSHA512(System.String,System.AsyncCallback,System.Object)')
  - [BeginMoveDirectory(path,dest,existsMode,callback,state)](#M-FluentFTP-FtpClient-BeginMoveDirectory-System-String,System-String,FluentFTP-FtpRemoteExists,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginMoveDirectory(System.String,System.String,FluentFTP.FtpRemoteExists,System.AsyncCallback,System.Object)')
  - [BeginMoveFile(path,dest,existsMode,callback,state)](#M-FluentFTP-FtpClient-BeginMoveFile-System-String,System-String,FluentFTP-FtpRemoteExists,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginMoveFile(System.String,System.String,FluentFTP.FtpRemoteExists,System.AsyncCallback,System.Object)')
  - [BeginOpenAppend(path,callback,state)](#M-FluentFTP-FtpClient-BeginOpenAppend-System-String,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginOpenAppend(System.String,System.AsyncCallback,System.Object)')
  - [BeginOpenAppend(path,type,callback,state)](#M-FluentFTP-FtpClient-BeginOpenAppend-System-String,FluentFTP-FtpDataType,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginOpenAppend(System.String,FluentFTP.FtpDataType,System.AsyncCallback,System.Object)')
  - [BeginOpenRead(path,callback,state)](#M-FluentFTP-FtpClient-BeginOpenRead-System-String,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginOpenRead(System.String,System.AsyncCallback,System.Object)')
  - [BeginOpenRead(path,type,callback,state)](#M-FluentFTP-FtpClient-BeginOpenRead-System-String,FluentFTP-FtpDataType,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginOpenRead(System.String,FluentFTP.FtpDataType,System.AsyncCallback,System.Object)')
  - [BeginOpenRead(path,restart,callback,state)](#M-FluentFTP-FtpClient-BeginOpenRead-System-String,System-Int64,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginOpenRead(System.String,System.Int64,System.AsyncCallback,System.Object)')
  - [BeginOpenRead(path,type,restart,callback,state)](#M-FluentFTP-FtpClient-BeginOpenRead-System-String,FluentFTP-FtpDataType,System-Int64,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginOpenRead(System.String,FluentFTP.FtpDataType,System.Int64,System.AsyncCallback,System.Object)')
  - [BeginOpenWrite(path,callback,state)](#M-FluentFTP-FtpClient-BeginOpenWrite-System-String,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginOpenWrite(System.String,System.AsyncCallback,System.Object)')
  - [BeginOpenWrite(path,type,callback,state)](#M-FluentFTP-FtpClient-BeginOpenWrite-System-String,FluentFTP-FtpDataType,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginOpenWrite(System.String,FluentFTP.FtpDataType,System.AsyncCallback,System.Object)')
  - [BeginRename(path,dest,callback,state)](#M-FluentFTP-FtpClient-BeginRename-System-String,System-String,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginRename(System.String,System.String,System.AsyncCallback,System.Object)')
  - [BeginSetDataType(type,callback,state)](#M-FluentFTP-FtpClient-BeginSetDataType-FluentFTP-FtpDataType,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginSetDataType(FluentFTP.FtpDataType,System.AsyncCallback,System.Object)')
  - [BeginSetHashAlgorithm(type,callback,state)](#M-FluentFTP-FtpClient-BeginSetHashAlgorithm-FluentFTP-FtpHashAlgorithm,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginSetHashAlgorithm(FluentFTP.FtpHashAlgorithm,System.AsyncCallback,System.Object)')
  - [BeginSetModifiedTime(path,date,type,callback,state)](#M-FluentFTP-FtpClient-BeginSetModifiedTime-System-String,System-DateTime,FluentFTP-FtpDate,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginSetModifiedTime(System.String,System.DateTime,FluentFTP.FtpDate,System.AsyncCallback,System.Object)')
  - [BeginSetWorkingDirectory(path,callback,state)](#M-FluentFTP-FtpClient-BeginSetWorkingDirectory-System-String,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginSetWorkingDirectory(System.String,System.AsyncCallback,System.Object)')
  - [Chmod(path,permissions)](#M-FluentFTP-FtpClient-Chmod-System-String,System-Int32- 'FluentFTP.FtpClient.Chmod(System.String,System.Int32)')
  - [Chmod(path,owner,group,other)](#M-FluentFTP-FtpClient-Chmod-System-String,FluentFTP-FtpPermission,FluentFTP-FtpPermission,FluentFTP-FtpPermission- 'FluentFTP.FtpClient.Chmod(System.String,FluentFTP.FtpPermission,FluentFTP.FtpPermission,FluentFTP.FtpPermission)')
  - [ChmodAsync(path,permissions,token)](#M-FluentFTP-FtpClient-ChmodAsync-System-String,System-Int32,System-Threading-CancellationToken- 'FluentFTP.FtpClient.ChmodAsync(System.String,System.Int32,System.Threading.CancellationToken)')
  - [ChmodAsync(path,owner,group,other,token)](#M-FluentFTP-FtpClient-ChmodAsync-System-String,FluentFTP-FtpPermission,FluentFTP-FtpPermission,FluentFTP-FtpPermission,System-Threading-CancellationToken- 'FluentFTP.FtpClient.ChmodAsync(System.String,FluentFTP.FtpPermission,FluentFTP.FtpPermission,FluentFTP.FtpPermission,System.Threading.CancellationToken)')
  - [CloneConnection()](#M-FluentFTP-FtpClient-CloneConnection 'FluentFTP.FtpClient.CloneConnection')
  - [CloseDataStream(stream)](#M-FluentFTP-FtpClient-CloseDataStream-FluentFTP-FtpDataStream- 'FluentFTP.FtpClient.CloseDataStream(FluentFTP.FtpDataStream)')
  - [Connect()](#M-FluentFTP-FtpClient-Connect 'FluentFTP.FtpClient.Connect')
  - [Connect(stream)](#M-FluentFTP-FtpClient-Connect-FluentFTP-FtpSocketStream- 'FluentFTP.FtpClient.Connect(FluentFTP.FtpSocketStream)')
  - [Connect()](#M-FluentFTP-FtpClient-Connect-FluentFTP-FtpSocketStream,System-String,System-Int32,FluentFTP-FtpIpVersion- 'FluentFTP.FtpClient.Connect(FluentFTP.FtpSocketStream,System.String,System.Int32,FluentFTP.FtpIpVersion)')
  - [Connect()](#M-FluentFTP-FtpClient-Connect-FluentFTP-FtpProfile- 'FluentFTP.FtpClient.Connect(FluentFTP.FtpProfile)')
  - [Connect(uri,checkcertificate)](#M-FluentFTP-FtpClient-Connect-System-Uri,System-Boolean- 'FluentFTP.FtpClient.Connect(System.Uri,System.Boolean)')
  - [Connect(uri)](#M-FluentFTP-FtpClient-Connect-System-Uri- 'FluentFTP.FtpClient.Connect(System.Uri)')
  - [ConnectAsync()](#M-FluentFTP-FtpClient-ConnectAsync-System-Threading-CancellationToken- 'FluentFTP.FtpClient.ConnectAsync(System.Threading.CancellationToken)')
  - [ConnectAsync(stream,token)](#M-FluentFTP-FtpClient-ConnectAsync-FluentFTP-FtpSocketStream,System-Threading-CancellationToken- 'FluentFTP.FtpClient.ConnectAsync(FluentFTP.FtpSocketStream,System.Threading.CancellationToken)')
  - [ConnectAsync()](#M-FluentFTP-FtpClient-ConnectAsync-FluentFTP-FtpSocketStream,System-String,System-Int32,FluentFTP-FtpIpVersion,System-Threading-CancellationToken- 'FluentFTP.FtpClient.ConnectAsync(FluentFTP.FtpSocketStream,System.String,System.Int32,FluentFTP.FtpIpVersion,System.Threading.CancellationToken)')
  - [ConnectAsync()](#M-FluentFTP-FtpClient-ConnectAsync-FluentFTP-FtpProfile,System-Threading-CancellationToken- 'FluentFTP.FtpClient.ConnectAsync(FluentFTP.FtpProfile,System.Threading.CancellationToken)')
  - [CopyStateFlags()](#M-FluentFTP-FtpClient-CopyStateFlags-FluentFTP-FtpClient- 'FluentFTP.FtpClient.CopyStateFlags(FluentFTP.FtpClient)')
  - [Create()](#M-FluentFTP-FtpClient-Create 'FluentFTP.FtpClient.Create')
  - [CreateDirectory(path)](#M-FluentFTP-FtpClient-CreateDirectory-System-String- 'FluentFTP.FtpClient.CreateDirectory(System.String)')
  - [CreateDirectory(path,force)](#M-FluentFTP-FtpClient-CreateDirectory-System-String,System-Boolean- 'FluentFTP.FtpClient.CreateDirectory(System.String,System.Boolean)')
  - [CreateDirectoryAsync(path,force,token)](#M-FluentFTP-FtpClient-CreateDirectoryAsync-System-String,System-Boolean,System-Threading-CancellationToken- 'FluentFTP.FtpClient.CreateDirectoryAsync(System.String,System.Boolean,System.Threading.CancellationToken)')
  - [CreateDirectoryAsync(path,token)](#M-FluentFTP-FtpClient-CreateDirectoryAsync-System-String,System-Threading-CancellationToken- 'FluentFTP.FtpClient.CreateDirectoryAsync(System.String,System.Threading.CancellationToken)')
  - [DeleteDirInternal(path,deleteContents,options)](#M-FluentFTP-FtpClient-DeleteDirInternal-System-String,System-Boolean,FluentFTP-FtpListOption- 'FluentFTP.FtpClient.DeleteDirInternal(System.String,System.Boolean,FluentFTP.FtpListOption)')
  - [DeleteDirInternalAsync(path,deleteContents,options,token)](#M-FluentFTP-FtpClient-DeleteDirInternalAsync-System-String,System-Boolean,FluentFTP-FtpListOption,System-Threading-CancellationToken- 'FluentFTP.FtpClient.DeleteDirInternalAsync(System.String,System.Boolean,FluentFTP.FtpListOption,System.Threading.CancellationToken)')
  - [DeleteDirectory(path)](#M-FluentFTP-FtpClient-DeleteDirectory-System-String- 'FluentFTP.FtpClient.DeleteDirectory(System.String)')
  - [DeleteDirectory(path,options)](#M-FluentFTP-FtpClient-DeleteDirectory-System-String,FluentFTP-FtpListOption- 'FluentFTP.FtpClient.DeleteDirectory(System.String,FluentFTP.FtpListOption)')
  - [DeleteDirectoryAsync(path,token)](#M-FluentFTP-FtpClient-DeleteDirectoryAsync-System-String,System-Threading-CancellationToken- 'FluentFTP.FtpClient.DeleteDirectoryAsync(System.String,System.Threading.CancellationToken)')
  - [DeleteDirectoryAsync(path,options,token)](#M-FluentFTP-FtpClient-DeleteDirectoryAsync-System-String,FluentFTP-FtpListOption,System-Threading-CancellationToken- 'FluentFTP.FtpClient.DeleteDirectoryAsync(System.String,FluentFTP.FtpListOption,System.Threading.CancellationToken)')
  - [DeleteExtraLocalFiles()](#M-FluentFTP-FtpClient-DeleteExtraLocalFiles-System-String,FluentFTP-FtpFolderSyncMode,System-Collections-Generic-Dictionary{System-String,System-Boolean}- 'FluentFTP.FtpClient.DeleteExtraLocalFiles(System.String,FluentFTP.FtpFolderSyncMode,System.Collections.Generic.Dictionary{System.String,System.Boolean})')
  - [DeleteExtraServerFiles()](#M-FluentFTP-FtpClient-DeleteExtraServerFiles-FluentFTP-FtpFolderSyncMode,System-Collections-Generic-Dictionary{System-String,System-Boolean},FluentFTP-FtpListItem[]- 'FluentFTP.FtpClient.DeleteExtraServerFiles(FluentFTP.FtpFolderSyncMode,System.Collections.Generic.Dictionary{System.String,System.Boolean},FluentFTP.FtpListItem[])')
  - [DeleteExtraServerFilesAsync()](#M-FluentFTP-FtpClient-DeleteExtraServerFilesAsync-FluentFTP-FtpFolderSyncMode,System-Collections-Generic-Dictionary{System-String,System-Boolean},FluentFTP-FtpListItem[],System-Threading-CancellationToken- 'FluentFTP.FtpClient.DeleteExtraServerFilesAsync(FluentFTP.FtpFolderSyncMode,System.Collections.Generic.Dictionary{System.String,System.Boolean},FluentFTP.FtpListItem[],System.Threading.CancellationToken)')
  - [DeleteFile(path)](#M-FluentFTP-FtpClient-DeleteFile-System-String- 'FluentFTP.FtpClient.DeleteFile(System.String)')
  - [DeleteFileAsync(path,token)](#M-FluentFTP-FtpClient-DeleteFileAsync-System-String,System-Threading-CancellationToken- 'FluentFTP.FtpClient.DeleteFileAsync(System.String,System.Threading.CancellationToken)')
  - [DereferenceLink(item)](#M-FluentFTP-FtpClient-DereferenceLink-FluentFTP-FtpListItem- 'FluentFTP.FtpClient.DereferenceLink(FluentFTP.FtpListItem)')
  - [DereferenceLink(item,recMax)](#M-FluentFTP-FtpClient-DereferenceLink-FluentFTP-FtpListItem,System-Int32- 'FluentFTP.FtpClient.DereferenceLink(FluentFTP.FtpListItem,System.Int32)')
  - [DereferenceLink(item,recMax,count)](#M-FluentFTP-FtpClient-DereferenceLink-FluentFTP-FtpListItem,System-Int32,System-Int32@- 'FluentFTP.FtpClient.DereferenceLink(FluentFTP.FtpListItem,System.Int32,System.Int32@)')
  - [DereferenceLinkAsync(item,recMax,count,token)](#M-FluentFTP-FtpClient-DereferenceLinkAsync-FluentFTP-FtpListItem,System-Int32,FluentFTP-IntRef,System-Threading-CancellationToken- 'FluentFTP.FtpClient.DereferenceLinkAsync(FluentFTP.FtpListItem,System.Int32,FluentFTP.IntRef,System.Threading.CancellationToken)')
  - [DereferenceLinkAsync(item,recMax,token)](#M-FluentFTP-FtpClient-DereferenceLinkAsync-FluentFTP-FtpListItem,System-Int32,System-Threading-CancellationToken- 'FluentFTP.FtpClient.DereferenceLinkAsync(FluentFTP.FtpListItem,System.Int32,System.Threading.CancellationToken)')
  - [DereferenceLinkAsync(item,token)](#M-FluentFTP-FtpClient-DereferenceLinkAsync-FluentFTP-FtpListItem,System-Threading-CancellationToken- 'FluentFTP.FtpClient.DereferenceLinkAsync(FluentFTP.FtpListItem,System.Threading.CancellationToken)')
  - [DirectoryExists(path)](#M-FluentFTP-FtpClient-DirectoryExists-System-String- 'FluentFTP.FtpClient.DirectoryExists(System.String)')
  - [DirectoryExistsAsync(path,token)](#M-FluentFTP-FtpClient-DirectoryExistsAsync-System-String,System-Threading-CancellationToken- 'FluentFTP.FtpClient.DirectoryExistsAsync(System.String,System.Threading.CancellationToken)')
  - [DisableUTF8()](#M-FluentFTP-FtpClient-DisableUTF8 'FluentFTP.FtpClient.DisableUTF8')
  - [Disconnect()](#M-FluentFTP-FtpClient-Disconnect 'FluentFTP.FtpClient.Disconnect')
  - [DisconnectAsync()](#M-FluentFTP-FtpClient-DisconnectAsync-System-Threading-CancellationToken- 'FluentFTP.FtpClient.DisconnectAsync(System.Threading.CancellationToken)')
  - [Dispose()](#M-FluentFTP-FtpClient-Dispose 'FluentFTP.FtpClient.Dispose')
  - [Download(outStream,remotePath,restartPosition,progress)](#M-FluentFTP-FtpClient-Download-System-IO-Stream,System-String,System-Int64,System-Action{FluentFTP-FtpProgress}- 'FluentFTP.FtpClient.Download(System.IO.Stream,System.String,System.Int64,System.Action{FluentFTP.FtpProgress})')
  - [Download(outBytes,remotePath,restartPosition,progress)](#M-FluentFTP-FtpClient-Download-System-Byte[]@,System-String,System-Int64,System-Action{FluentFTP-FtpProgress}- 'FluentFTP.FtpClient.Download(System.Byte[]@,System.String,System.Int64,System.Action{FluentFTP.FtpProgress})')
  - [DownloadAsync(outStream,remotePath,restartPosition,token,progress)](#M-FluentFTP-FtpClient-DownloadAsync-System-IO-Stream,System-String,System-Int64,System-IProgress{FluentFTP-FtpProgress},System-Threading-CancellationToken- 'FluentFTP.FtpClient.DownloadAsync(System.IO.Stream,System.String,System.Int64,System.IProgress{FluentFTP.FtpProgress},System.Threading.CancellationToken)')
  - [DownloadAsync(remotePath,restartPosition,token,progress)](#M-FluentFTP-FtpClient-DownloadAsync-System-String,System-Int64,System-IProgress{FluentFTP-FtpProgress},System-Threading-CancellationToken- 'FluentFTP.FtpClient.DownloadAsync(System.String,System.Int64,System.IProgress{FluentFTP.FtpProgress},System.Threading.CancellationToken)')
  - [DownloadAsync(remotePath,token)](#M-FluentFTP-FtpClient-DownloadAsync-System-String,System-Threading-CancellationToken- 'FluentFTP.FtpClient.DownloadAsync(System.String,System.Threading.CancellationToken)')
  - [DownloadDirectory(localFolder,remoteFolder,mode,existsMode,verifyOptions,rules,progress)](#M-FluentFTP-FtpClient-DownloadDirectory-System-String,System-String,FluentFTP-FtpFolderSyncMode,FluentFTP-FtpLocalExists,FluentFTP-FtpVerify,System-Collections-Generic-List{FluentFTP-Rules-FtpRule},System-Action{FluentFTP-FtpProgress}- 'FluentFTP.FtpClient.DownloadDirectory(System.String,System.String,FluentFTP.FtpFolderSyncMode,FluentFTP.FtpLocalExists,FluentFTP.FtpVerify,System.Collections.Generic.List{FluentFTP.Rules.FtpRule},System.Action{FluentFTP.FtpProgress})')
  - [DownloadDirectoryAsync(localFolder,remoteFolder,mode,existsMode,verifyOptions,rules,progress,token)](#M-FluentFTP-FtpClient-DownloadDirectoryAsync-System-String,System-String,FluentFTP-FtpFolderSyncMode,FluentFTP-FtpLocalExists,FluentFTP-FtpVerify,System-Collections-Generic-List{FluentFTP-Rules-FtpRule},System-IProgress{FluentFTP-FtpProgress},System-Threading-CancellationToken- 'FluentFTP.FtpClient.DownloadDirectoryAsync(System.String,System.String,FluentFTP.FtpFolderSyncMode,FluentFTP.FtpLocalExists,FluentFTP.FtpVerify,System.Collections.Generic.List{FluentFTP.Rules.FtpRule},System.IProgress{FluentFTP.FtpProgress},System.Threading.CancellationToken)')
  - [DownloadFile(localPath,remotePath,existsMode,verifyOptions,progress)](#M-FluentFTP-FtpClient-DownloadFile-System-String,System-String,FluentFTP-FtpLocalExists,FluentFTP-FtpVerify,System-Action{FluentFTP-FtpProgress}- 'FluentFTP.FtpClient.DownloadFile(System.String,System.String,FluentFTP.FtpLocalExists,FluentFTP.FtpVerify,System.Action{FluentFTP.FtpProgress})')
  - [DownloadFileAsync(localPath,remotePath,existsMode,verifyOptions,progress,token)](#M-FluentFTP-FtpClient-DownloadFileAsync-System-String,System-String,FluentFTP-FtpLocalExists,FluentFTP-FtpVerify,System-IProgress{FluentFTP-FtpProgress},System-Threading-CancellationToken- 'FluentFTP.FtpClient.DownloadFileAsync(System.String,System.String,FluentFTP.FtpLocalExists,FluentFTP.FtpVerify,System.IProgress{FluentFTP.FtpProgress},System.Threading.CancellationToken)')
  - [DownloadFileInternal()](#M-FluentFTP-FtpClient-DownloadFileInternal-System-String,System-IO-Stream,System-Int64,System-Action{FluentFTP-FtpProgress}- 'FluentFTP.FtpClient.DownloadFileInternal(System.String,System.IO.Stream,System.Int64,System.Action{FluentFTP.FtpProgress})')
  - [DownloadFileInternalAsync()](#M-FluentFTP-FtpClient-DownloadFileInternalAsync-System-String,System-IO-Stream,System-Int64,System-IProgress{FluentFTP-FtpProgress},System-Threading-CancellationToken- 'FluentFTP.FtpClient.DownloadFileInternalAsync(System.String,System.IO.Stream,System.Int64,System.IProgress{FluentFTP.FtpProgress},System.Threading.CancellationToken)')
  - [DownloadFiles(localDir,remotePaths,existsMode,verifyOptions,errorHandling)](#M-FluentFTP-FtpClient-DownloadFiles-System-String,System-Collections-Generic-IEnumerable{System-String},FluentFTP-FtpLocalExists,FluentFTP-FtpVerify,FluentFTP-FtpError- 'FluentFTP.FtpClient.DownloadFiles(System.String,System.Collections.Generic.IEnumerable{System.String},FluentFTP.FtpLocalExists,FluentFTP.FtpVerify,FluentFTP.FtpError)')
  - [DownloadFilesAsync(localDir,remotePaths,existsMode,verifyOptions,errorHandling,token)](#M-FluentFTP-FtpClient-DownloadFilesAsync-System-String,System-Collections-Generic-IEnumerable{System-String},FluentFTP-FtpLocalExists,FluentFTP-FtpVerify,FluentFTP-FtpError,System-Threading-CancellationToken- 'FluentFTP.FtpClient.DownloadFilesAsync(System.String,System.Collections.Generic.IEnumerable{System.String},FluentFTP.FtpLocalExists,FluentFTP.FtpVerify,FluentFTP.FtpError,System.Threading.CancellationToken)')
  - [DownloadServerFiles()](#M-FluentFTP-FtpClient-DownloadServerFiles-System-Collections-Generic-List{FluentFTP-FtpResult},FluentFTP-FtpLocalExists,FluentFTP-FtpVerify,System-Action{FluentFTP-FtpProgress}- 'FluentFTP.FtpClient.DownloadServerFiles(System.Collections.Generic.List{FluentFTP.FtpResult},FluentFTP.FtpLocalExists,FluentFTP.FtpVerify,System.Action{FluentFTP.FtpProgress})')
  - [DownloadServerFilesAsync()](#M-FluentFTP-FtpClient-DownloadServerFilesAsync-System-Collections-Generic-List{FluentFTP-FtpResult},FluentFTP-FtpLocalExists,FluentFTP-FtpVerify,System-IProgress{FluentFTP-FtpProgress},System-Threading-CancellationToken- 'FluentFTP.FtpClient.DownloadServerFilesAsync(System.Collections.Generic.List{FluentFTP.FtpResult},FluentFTP.FtpLocalExists,FluentFTP.FtpVerify,System.IProgress{FluentFTP.FtpProgress},System.Threading.CancellationToken)')
  - [EndConnect(ar)](#M-FluentFTP-FtpClient-EndConnect-System-IAsyncResult- 'FluentFTP.FtpClient.EndConnect(System.IAsyncResult)')
  - [EndCreateDirectory(ar)](#M-FluentFTP-FtpClient-EndCreateDirectory-System-IAsyncResult- 'FluentFTP.FtpClient.EndCreateDirectory(System.IAsyncResult)')
  - [EndDeleteDirectory(ar)](#M-FluentFTP-FtpClient-EndDeleteDirectory-System-IAsyncResult- 'FluentFTP.FtpClient.EndDeleteDirectory(System.IAsyncResult)')
  - [EndDeleteFile(ar)](#M-FluentFTP-FtpClient-EndDeleteFile-System-IAsyncResult- 'FluentFTP.FtpClient.EndDeleteFile(System.IAsyncResult)')
  - [EndDereferenceLink(ar)](#M-FluentFTP-FtpClient-EndDereferenceLink-System-IAsyncResult- 'FluentFTP.FtpClient.EndDereferenceLink(System.IAsyncResult)')
  - [EndDirectoryExists(ar)](#M-FluentFTP-FtpClient-EndDirectoryExists-System-IAsyncResult- 'FluentFTP.FtpClient.EndDirectoryExists(System.IAsyncResult)')
  - [EndDisconnect(ar)](#M-FluentFTP-FtpClient-EndDisconnect-System-IAsyncResult- 'FluentFTP.FtpClient.EndDisconnect(System.IAsyncResult)')
  - [EndExecute(ar)](#M-FluentFTP-FtpClient-EndExecute-System-IAsyncResult- 'FluentFTP.FtpClient.EndExecute(System.IAsyncResult)')
  - [EndFileExists(ar)](#M-FluentFTP-FtpClient-EndFileExists-System-IAsyncResult- 'FluentFTP.FtpClient.EndFileExists(System.IAsyncResult)')
  - [EndGetChecksum(ar)](#M-FluentFTP-FtpClient-EndGetChecksum-System-IAsyncResult- 'FluentFTP.FtpClient.EndGetChecksum(System.IAsyncResult)')
  - [EndGetFileSize(ar)](#M-FluentFTP-FtpClient-EndGetFileSize-System-IAsyncResult- 'FluentFTP.FtpClient.EndGetFileSize(System.IAsyncResult)')
  - [EndGetHash(ar)](#M-FluentFTP-FtpClient-EndGetHash-System-IAsyncResult- 'FluentFTP.FtpClient.EndGetHash(System.IAsyncResult)')
  - [EndGetHashAlgorithm(ar)](#M-FluentFTP-FtpClient-EndGetHashAlgorithm-System-IAsyncResult- 'FluentFTP.FtpClient.EndGetHashAlgorithm(System.IAsyncResult)')
  - [EndGetListing(ar)](#M-FluentFTP-FtpClient-EndGetListing-System-IAsyncResult- 'FluentFTP.FtpClient.EndGetListing(System.IAsyncResult)')
  - [EndGetMD5(ar)](#M-FluentFTP-FtpClient-EndGetMD5-System-IAsyncResult- 'FluentFTP.FtpClient.EndGetMD5(System.IAsyncResult)')
  - [EndGetModifiedTime(ar)](#M-FluentFTP-FtpClient-EndGetModifiedTime-System-IAsyncResult- 'FluentFTP.FtpClient.EndGetModifiedTime(System.IAsyncResult)')
  - [EndGetNameListing(ar)](#M-FluentFTP-FtpClient-EndGetNameListing-System-IAsyncResult- 'FluentFTP.FtpClient.EndGetNameListing(System.IAsyncResult)')
  - [EndGetObjectInfo(ar)](#M-FluentFTP-FtpClient-EndGetObjectInfo-System-IAsyncResult- 'FluentFTP.FtpClient.EndGetObjectInfo(System.IAsyncResult)')
  - [EndGetWorkingDirectory(ar)](#M-FluentFTP-FtpClient-EndGetWorkingDirectory-System-IAsyncResult- 'FluentFTP.FtpClient.EndGetWorkingDirectory(System.IAsyncResult)')
  - [EndGetXCRC(ar)](#M-FluentFTP-FtpClient-EndGetXCRC-System-IAsyncResult- 'FluentFTP.FtpClient.EndGetXCRC(System.IAsyncResult)')
  - [EndGetXMD5(ar)](#M-FluentFTP-FtpClient-EndGetXMD5-System-IAsyncResult- 'FluentFTP.FtpClient.EndGetXMD5(System.IAsyncResult)')
  - [EndGetXSHA1(ar)](#M-FluentFTP-FtpClient-EndGetXSHA1-System-IAsyncResult- 'FluentFTP.FtpClient.EndGetXSHA1(System.IAsyncResult)')
  - [EndGetXSHA256(ar)](#M-FluentFTP-FtpClient-EndGetXSHA256-System-IAsyncResult- 'FluentFTP.FtpClient.EndGetXSHA256(System.IAsyncResult)')
  - [EndGetXSHA512(ar)](#M-FluentFTP-FtpClient-EndGetXSHA512-System-IAsyncResult- 'FluentFTP.FtpClient.EndGetXSHA512(System.IAsyncResult)')
  - [EndMoveDirectory(ar)](#M-FluentFTP-FtpClient-EndMoveDirectory-System-IAsyncResult- 'FluentFTP.FtpClient.EndMoveDirectory(System.IAsyncResult)')
  - [EndMoveFile(ar)](#M-FluentFTP-FtpClient-EndMoveFile-System-IAsyncResult- 'FluentFTP.FtpClient.EndMoveFile(System.IAsyncResult)')
  - [EndOpenAppend(ar)](#M-FluentFTP-FtpClient-EndOpenAppend-System-IAsyncResult- 'FluentFTP.FtpClient.EndOpenAppend(System.IAsyncResult)')
  - [EndOpenRead(ar)](#M-FluentFTP-FtpClient-EndOpenRead-System-IAsyncResult- 'FluentFTP.FtpClient.EndOpenRead(System.IAsyncResult)')
  - [EndOpenWrite(ar)](#M-FluentFTP-FtpClient-EndOpenWrite-System-IAsyncResult- 'FluentFTP.FtpClient.EndOpenWrite(System.IAsyncResult)')
  - [EndRename(ar)](#M-FluentFTP-FtpClient-EndRename-System-IAsyncResult- 'FluentFTP.FtpClient.EndRename(System.IAsyncResult)')
  - [EndSetDataType(ar)](#M-FluentFTP-FtpClient-EndSetDataType-System-IAsyncResult- 'FluentFTP.FtpClient.EndSetDataType(System.IAsyncResult)')
  - [EndSetHashAlgorithm(ar)](#M-FluentFTP-FtpClient-EndSetHashAlgorithm-System-IAsyncResult- 'FluentFTP.FtpClient.EndSetHashAlgorithm(System.IAsyncResult)')
  - [EndSetModifiedTime(ar)](#M-FluentFTP-FtpClient-EndSetModifiedTime-System-IAsyncResult- 'FluentFTP.FtpClient.EndSetModifiedTime(System.IAsyncResult)')
  - [EndSetWorkingDirectory(ar)](#M-FluentFTP-FtpClient-EndSetWorkingDirectory-System-IAsyncResult- 'FluentFTP.FtpClient.EndSetWorkingDirectory(System.IAsyncResult)')
  - [Execute(command)](#M-FluentFTP-FtpClient-Execute-System-String- 'FluentFTP.FtpClient.Execute(System.String)')
  - [ExecuteAsync(command,token)](#M-FluentFTP-FtpClient-ExecuteAsync-System-String,System-Threading-CancellationToken- 'FluentFTP.FtpClient.ExecuteAsync(System.String,System.Threading.CancellationToken)')
  - [FileExists(path)](#M-FluentFTP-FtpClient-FileExists-System-String- 'FluentFTP.FtpClient.FileExists(System.String)')
  - [FileExistsAsync(path,token)](#M-FluentFTP-FtpClient-FileExistsAsync-System-String,System-Threading-CancellationToken- 'FluentFTP.FtpClient.FileExistsAsync(System.String,System.Threading.CancellationToken)')
  - [Finalize()](#M-FluentFTP-FtpClient-Finalize 'FluentFTP.FtpClient.Finalize')
  - [FireValidateCertficate(stream,e)](#M-FluentFTP-FtpClient-FireValidateCertficate-FluentFTP-FtpSocketStream,FluentFTP-FtpSslValidationEventArgs- 'FluentFTP.FtpClient.FireValidateCertficate(FluentFTP.FtpSocketStream,FluentFTP.FtpSslValidationEventArgs)')
  - [GetAbsolutePath()](#M-FluentFTP-FtpClient-GetAbsolutePath-System-String- 'FluentFTP.FtpClient.GetAbsolutePath(System.String)')
  - [GetAbsolutePathAsync()](#M-FluentFTP-FtpClient-GetAbsolutePathAsync-System-String,System-Threading-CancellationToken- 'FluentFTP.FtpClient.GetAbsolutePathAsync(System.String,System.Threading.CancellationToken)')
  - [GetAsyncDelegate\`\`1(ar)](#M-FluentFTP-FtpClient-GetAsyncDelegate``1-System-IAsyncResult- 'FluentFTP.FtpClient.GetAsyncDelegate``1(System.IAsyncResult)')
  - [GetChecksum(path)](#M-FluentFTP-FtpClient-GetChecksum-System-String- 'FluentFTP.FtpClient.GetChecksum(System.String)')
  - [GetChecksumAsync(path,token)](#M-FluentFTP-FtpClient-GetChecksumAsync-System-String,System-Threading-CancellationToken- 'FluentFTP.FtpClient.GetChecksumAsync(System.String,System.Threading.CancellationToken)')
  - [GetChmod(path)](#M-FluentFTP-FtpClient-GetChmod-System-String- 'FluentFTP.FtpClient.GetChmod(System.String)')
  - [GetChmodAsync(path,token)](#M-FluentFTP-FtpClient-GetChmodAsync-System-String,System-Threading-CancellationToken- 'FluentFTP.FtpClient.GetChmodAsync(System.String,System.Threading.CancellationToken)')
  - [GetFeatures(reply)](#M-FluentFTP-FtpClient-GetFeatures-FluentFTP-FtpReply- 'FluentFTP.FtpClient.GetFeatures(FluentFTP.FtpReply)')
  - [GetFilePermissions(path)](#M-FluentFTP-FtpClient-GetFilePermissions-System-String- 'FluentFTP.FtpClient.GetFilePermissions(System.String)')
  - [GetFilePermissionsAsync(path,token)](#M-FluentFTP-FtpClient-GetFilePermissionsAsync-System-String,System-Threading-CancellationToken- 'FluentFTP.FtpClient.GetFilePermissionsAsync(System.String,System.Threading.CancellationToken)')
  - [GetFileSize(path)](#M-FluentFTP-FtpClient-GetFileSize-System-String- 'FluentFTP.FtpClient.GetFileSize(System.String)')
  - [GetFileSizeAsync(path,token)](#M-FluentFTP-FtpClient-GetFileSizeAsync-System-String,System-Threading-CancellationToken- 'FluentFTP.FtpClient.GetFileSizeAsync(System.String,System.Threading.CancellationToken)')
  - [GetFileSizeInternal()](#M-FluentFTP-FtpClient-GetFileSizeInternal-System-String,FluentFTP-FtpSizeReply- 'FluentFTP.FtpClient.GetFileSizeInternal(System.String,FluentFTP.FtpSizeReply)')
  - [GetFileSizeInternalAsync()](#M-FluentFTP-FtpClient-GetFileSizeInternalAsync-System-String,System-Threading-CancellationToken,FluentFTP-FtpSizeReply- 'FluentFTP.FtpClient.GetFileSizeInternalAsync(System.String,System.Threading.CancellationToken,FluentFTP.FtpSizeReply)')
  - [GetFilesToDownload()](#M-FluentFTP-FtpClient-GetFilesToDownload-System-String,System-String,System-Collections-Generic-List{FluentFTP-Rules-FtpRule},System-Collections-Generic-List{FluentFTP-FtpResult},FluentFTP-FtpListItem[],System-Collections-Generic-Dictionary{System-String,System-Boolean}- 'FluentFTP.FtpClient.GetFilesToDownload(System.String,System.String,System.Collections.Generic.List{FluentFTP.Rules.FtpRule},System.Collections.Generic.List{FluentFTP.FtpResult},FluentFTP.FtpListItem[],System.Collections.Generic.Dictionary{System.String,System.Boolean})')
  - [GetFilesToUpload()](#M-FluentFTP-FtpClient-GetFilesToUpload-System-String,System-String,System-Collections-Generic-List{FluentFTP-Rules-FtpRule},System-Collections-Generic-List{FluentFTP-FtpResult},System-Collections-Generic-Dictionary{System-String,System-Boolean},System-String[]- 'FluentFTP.FtpClient.GetFilesToUpload(System.String,System.String,System.Collections.Generic.List{FluentFTP.Rules.FtpRule},System.Collections.Generic.List{FluentFTP.FtpResult},System.Collections.Generic.Dictionary{System.String,System.Boolean},System.String[])')
  - [GetHash(path)](#M-FluentFTP-FtpClient-GetHash-System-String- 'FluentFTP.FtpClient.GetHash(System.String)')
  - [GetHashAlgorithm()](#M-FluentFTP-FtpClient-GetHashAlgorithm 'FluentFTP.FtpClient.GetHashAlgorithm')
  - [GetHashAlgorithmAsync()](#M-FluentFTP-FtpClient-GetHashAlgorithmAsync 'FluentFTP.FtpClient.GetHashAlgorithmAsync')
  - [GetHashAsync(path,token)](#M-FluentFTP-FtpClient-GetHashAsync-System-String,System-Threading-CancellationToken- 'FluentFTP.FtpClient.GetHashAsync(System.String,System.Threading.CancellationToken)')
  - [GetListing()](#M-FluentFTP-FtpClient-GetListing 'FluentFTP.FtpClient.GetListing')
  - [GetListing(path)](#M-FluentFTP-FtpClient-GetListing-System-String- 'FluentFTP.FtpClient.GetListing(System.String)')
  - [GetListing(path,options)](#M-FluentFTP-FtpClient-GetListing-System-String,FluentFTP-FtpListOption- 'FluentFTP.FtpClient.GetListing(System.String,FluentFTP.FtpListOption)')
  - [GetListingAsync(path,options,token)](#M-FluentFTP-FtpClient-GetListingAsync-System-String,FluentFTP-FtpListOption,System-Threading-CancellationToken- 'FluentFTP.FtpClient.GetListingAsync(System.String,FluentFTP.FtpListOption,System.Threading.CancellationToken)')
  - [GetListingAsync(path,token)](#M-FluentFTP-FtpClient-GetListingAsync-System-String,System-Threading-CancellationToken- 'FluentFTP.FtpClient.GetListingAsync(System.String,System.Threading.CancellationToken)')
  - [GetListingAsync()](#M-FluentFTP-FtpClient-GetListingAsync-System-Threading-CancellationToken- 'FluentFTP.FtpClient.GetListingAsync(System.Threading.CancellationToken)')
  - [GetListingInternal()](#M-FluentFTP-FtpClient-GetListingInternal-System-String,FluentFTP-FtpListOption,System-Boolean- 'FluentFTP.FtpClient.GetListingInternal(System.String,FluentFTP.FtpListOption,System.Boolean)')
  - [GetListingInternalAsync()](#M-FluentFTP-FtpClient-GetListingInternalAsync-System-String,FluentFTP-FtpListOption,System-Boolean,System-Threading-CancellationToken- 'FluentFTP.FtpClient.GetListingInternalAsync(System.String,FluentFTP.FtpListOption,System.Boolean,System.Threading.CancellationToken)')
  - [GetListingRecursive(path,options)](#M-FluentFTP-FtpClient-GetListingRecursive-System-String,FluentFTP-FtpListOption- 'FluentFTP.FtpClient.GetListingRecursive(System.String,FluentFTP.FtpListOption)')
  - [GetListingRecursiveAsync(path,options)](#M-FluentFTP-FtpClient-GetListingRecursiveAsync-System-String,FluentFTP-FtpListOption- 'FluentFTP.FtpClient.GetListingRecursiveAsync(System.String,FluentFTP.FtpListOption)')
  - [GetLocalAddress(ip)](#M-FluentFTP-FtpClient-GetLocalAddress-System-Net-IPAddress- 'FluentFTP.FtpClient.GetLocalAddress(System.Net.IPAddress)')
  - [GetMD5(path)](#M-FluentFTP-FtpClient-GetMD5-System-String- 'FluentFTP.FtpClient.GetMD5(System.String)')
  - [GetMD5Async(path,token)](#M-FluentFTP-FtpClient-GetMD5Async-System-String,System-Threading-CancellationToken- 'FluentFTP.FtpClient.GetMD5Async(System.String,System.Threading.CancellationToken)')
  - [GetModifiedTime(path,type)](#M-FluentFTP-FtpClient-GetModifiedTime-System-String,FluentFTP-FtpDate- 'FluentFTP.FtpClient.GetModifiedTime(System.String,FluentFTP.FtpDate)')
  - [GetModifiedTimeAsync(path,type,token)](#M-FluentFTP-FtpClient-GetModifiedTimeAsync-System-String,FluentFTP-FtpDate,System-Threading-CancellationToken- 'FluentFTP.FtpClient.GetModifiedTimeAsync(System.String,FluentFTP.FtpDate,System.Threading.CancellationToken)')
  - [GetNameListing()](#M-FluentFTP-FtpClient-GetNameListing 'FluentFTP.FtpClient.GetNameListing')
  - [GetNameListing(path)](#M-FluentFTP-FtpClient-GetNameListing-System-String- 'FluentFTP.FtpClient.GetNameListing(System.String)')
  - [GetNameListingAsync(path,token)](#M-FluentFTP-FtpClient-GetNameListingAsync-System-String,System-Threading-CancellationToken- 'FluentFTP.FtpClient.GetNameListingAsync(System.String,System.Threading.CancellationToken)')
  - [GetNameListingAsync()](#M-FluentFTP-FtpClient-GetNameListingAsync-System-Threading-CancellationToken- 'FluentFTP.FtpClient.GetNameListingAsync(System.Threading.CancellationToken)')
  - [GetObjectInfo(path,dateModified)](#M-FluentFTP-FtpClient-GetObjectInfo-System-String,System-Boolean- 'FluentFTP.FtpClient.GetObjectInfo(System.String,System.Boolean)')
  - [GetObjectInfoAsync(path,dateModified)](#M-FluentFTP-FtpClient-GetObjectInfoAsync-System-String,System-Boolean- 'FluentFTP.FtpClient.GetObjectInfoAsync(System.String,System.Boolean)')
  - [GetPublicIP()](#M-FluentFTP-FtpClient-GetPublicIP 'FluentFTP.FtpClient.GetPublicIP')
  - [GetReply()](#M-FluentFTP-FtpClient-GetReply 'FluentFTP.FtpClient.GetReply')
  - [GetReplyAsync()](#M-FluentFTP-FtpClient-GetReplyAsync-System-Threading-CancellationToken- 'FluentFTP.FtpClient.GetReplyAsync(System.Threading.CancellationToken)')
  - [GetSubDirectoriesToUpload()](#M-FluentFTP-FtpClient-GetSubDirectoriesToUpload-System-String,System-String,System-Collections-Generic-List{FluentFTP-Rules-FtpRule},System-Collections-Generic-List{FluentFTP-FtpResult},System-String[]- 'FluentFTP.FtpClient.GetSubDirectoriesToUpload(System.String,System.String,System.Collections.Generic.List{FluentFTP.Rules.FtpRule},System.Collections.Generic.List{FluentFTP.FtpResult},System.String[])')
  - [GetWorkingDirectory()](#M-FluentFTP-FtpClient-GetWorkingDirectory 'FluentFTP.FtpClient.GetWorkingDirectory')
  - [GetWorkingDirectoryAsync()](#M-FluentFTP-FtpClient-GetWorkingDirectoryAsync-System-Threading-CancellationToken- 'FluentFTP.FtpClient.GetWorkingDirectoryAsync(System.Threading.CancellationToken)')
  - [GetXCRC(path)](#M-FluentFTP-FtpClient-GetXCRC-System-String- 'FluentFTP.FtpClient.GetXCRC(System.String)')
  - [GetXCRCAsync(path,token)](#M-FluentFTP-FtpClient-GetXCRCAsync-System-String,System-Threading-CancellationToken- 'FluentFTP.FtpClient.GetXCRCAsync(System.String,System.Threading.CancellationToken)')
  - [GetXMD5(path)](#M-FluentFTP-FtpClient-GetXMD5-System-String- 'FluentFTP.FtpClient.GetXMD5(System.String)')
  - [GetXMD5Async(path,token)](#M-FluentFTP-FtpClient-GetXMD5Async-System-String,System-Threading-CancellationToken- 'FluentFTP.FtpClient.GetXMD5Async(System.String,System.Threading.CancellationToken)')
  - [GetXSHA1(path)](#M-FluentFTP-FtpClient-GetXSHA1-System-String- 'FluentFTP.FtpClient.GetXSHA1(System.String)')
  - [GetXSHA1Async(path,token)](#M-FluentFTP-FtpClient-GetXSHA1Async-System-String,System-Threading-CancellationToken- 'FluentFTP.FtpClient.GetXSHA1Async(System.String,System.Threading.CancellationToken)')
  - [GetXSHA256(path)](#M-FluentFTP-FtpClient-GetXSHA256-System-String- 'FluentFTP.FtpClient.GetXSHA256(System.String)')
  - [GetXSHA256Async(path,token)](#M-FluentFTP-FtpClient-GetXSHA256Async-System-String,System-Threading-CancellationToken- 'FluentFTP.FtpClient.GetXSHA256Async(System.String,System.Threading.CancellationToken)')
  - [GetXSHA512(path)](#M-FluentFTP-FtpClient-GetXSHA512-System-String- 'FluentFTP.FtpClient.GetXSHA512(System.String)')
  - [GetXSHA512Async(path,token)](#M-FluentFTP-FtpClient-GetXSHA512Async-System-String,System-Threading-CancellationToken- 'FluentFTP.FtpClient.GetXSHA512Async(System.String,System.Threading.CancellationToken)')
  - [Handshake()](#M-FluentFTP-FtpClient-Handshake 'FluentFTP.FtpClient.Handshake')
  - [HandshakeAsync()](#M-FluentFTP-FtpClient-HandshakeAsync-System-Threading-CancellationToken- 'FluentFTP.FtpClient.HandshakeAsync(System.Threading.CancellationToken)')
  - [HasFeature(cap)](#M-FluentFTP-FtpClient-HasFeature-FluentFTP-FtpCapability- 'FluentFTP.FtpClient.HasFeature(FluentFTP.FtpCapability)')
  - [IsProxy()](#M-FluentFTP-FtpClient-IsProxy 'FluentFTP.FtpClient.IsProxy')
  - [LogFunc(function,args)](#M-FluentFTP-FtpClient-LogFunc-System-String,System-Object[]- 'FluentFTP.FtpClient.LogFunc(System.String,System.Object[])')
  - [LogLine(eventType,message)](#M-FluentFTP-FtpClient-LogLine-FluentFTP-FtpTraceLevel,System-String- 'FluentFTP.FtpClient.LogLine(FluentFTP.FtpTraceLevel,System.String)')
  - [LogStatus(eventType,message)](#M-FluentFTP-FtpClient-LogStatus-FluentFTP-FtpTraceLevel,System-String- 'FluentFTP.FtpClient.LogStatus(FluentFTP.FtpTraceLevel,System.String)')
  - [MoveDirectory(path,dest,existsMode)](#M-FluentFTP-FtpClient-MoveDirectory-System-String,System-String,FluentFTP-FtpRemoteExists- 'FluentFTP.FtpClient.MoveDirectory(System.String,System.String,FluentFTP.FtpRemoteExists)')
  - [MoveDirectoryAsync(path,dest,existsMode,token)](#M-FluentFTP-FtpClient-MoveDirectoryAsync-System-String,System-String,FluentFTP-FtpRemoteExists,System-Threading-CancellationToken- 'FluentFTP.FtpClient.MoveDirectoryAsync(System.String,System.String,FluentFTP.FtpRemoteExists,System.Threading.CancellationToken)')
  - [MoveFile(path,dest,existsMode)](#M-FluentFTP-FtpClient-MoveFile-System-String,System-String,FluentFTP-FtpRemoteExists- 'FluentFTP.FtpClient.MoveFile(System.String,System.String,FluentFTP.FtpRemoteExists)')
  - [MoveFileAsync(path,dest,existsMode,token)](#M-FluentFTP-FtpClient-MoveFileAsync-System-String,System-String,FluentFTP-FtpRemoteExists,System-Threading-CancellationToken- 'FluentFTP.FtpClient.MoveFileAsync(System.String,System.String,FluentFTP.FtpRemoteExists,System.Threading.CancellationToken)')
  - [Noop()](#M-FluentFTP-FtpClient-Noop 'FluentFTP.FtpClient.Noop')
  - [NoopAsync(token)](#M-FluentFTP-FtpClient-NoopAsync-System-Threading-CancellationToken- 'FluentFTP.FtpClient.NoopAsync(System.Threading.CancellationToken)')
  - [OnValidateCertficate(e)](#M-FluentFTP-FtpClient-OnValidateCertficate-FluentFTP-FtpSslValidationEventArgs- 'FluentFTP.FtpClient.OnValidateCertficate(FluentFTP.FtpSslValidationEventArgs)')
  - [OpenActiveDataStream(type,command,restart)](#M-FluentFTP-FtpClient-OpenActiveDataStream-FluentFTP-FtpDataConnectionType,System-String,System-Int64- 'FluentFTP.FtpClient.OpenActiveDataStream(FluentFTP.FtpDataConnectionType,System.String,System.Int64)')
  - [OpenActiveDataStreamAsync(type,command,restart,token)](#M-FluentFTP-FtpClient-OpenActiveDataStreamAsync-FluentFTP-FtpDataConnectionType,System-String,System-Int64,System-Threading-CancellationToken- 'FluentFTP.FtpClient.OpenActiveDataStreamAsync(FluentFTP.FtpDataConnectionType,System.String,System.Int64,System.Threading.CancellationToken)')
  - [OpenAppend(path)](#M-FluentFTP-FtpClient-OpenAppend-System-String- 'FluentFTP.FtpClient.OpenAppend(System.String)')
  - [OpenAppend(path,type)](#M-FluentFTP-FtpClient-OpenAppend-System-String,FluentFTP-FtpDataType- 'FluentFTP.FtpClient.OpenAppend(System.String,FluentFTP.FtpDataType)')
  - [OpenAppend(path,type,checkIfFileExists)](#M-FluentFTP-FtpClient-OpenAppend-System-String,FluentFTP-FtpDataType,System-Boolean- 'FluentFTP.FtpClient.OpenAppend(System.String,FluentFTP.FtpDataType,System.Boolean)')
  - [OpenAppendAsync(path,type,checkIfFileExists,token)](#M-FluentFTP-FtpClient-OpenAppendAsync-System-String,FluentFTP-FtpDataType,System-Boolean,System-Threading-CancellationToken- 'FluentFTP.FtpClient.OpenAppendAsync(System.String,FluentFTP.FtpDataType,System.Boolean,System.Threading.CancellationToken)')
  - [OpenAppendAsync(path,type,token)](#M-FluentFTP-FtpClient-OpenAppendAsync-System-String,FluentFTP-FtpDataType,System-Threading-CancellationToken- 'FluentFTP.FtpClient.OpenAppendAsync(System.String,FluentFTP.FtpDataType,System.Threading.CancellationToken)')
  - [OpenAppendAsync(path,token)](#M-FluentFTP-FtpClient-OpenAppendAsync-System-String,System-Threading-CancellationToken- 'FluentFTP.FtpClient.OpenAppendAsync(System.String,System.Threading.CancellationToken)')
  - [OpenDataStream(command,restart)](#M-FluentFTP-FtpClient-OpenDataStream-System-String,System-Int64- 'FluentFTP.FtpClient.OpenDataStream(System.String,System.Int64)')
  - [OpenDataStreamAsync(command,restart,token)](#M-FluentFTP-FtpClient-OpenDataStreamAsync-System-String,System-Int64,System-Threading-CancellationToken- 'FluentFTP.FtpClient.OpenDataStreamAsync(System.String,System.Int64,System.Threading.CancellationToken)')
  - [OpenPassiveDataStream(type,command,restart)](#M-FluentFTP-FtpClient-OpenPassiveDataStream-FluentFTP-FtpDataConnectionType,System-String,System-Int64- 'FluentFTP.FtpClient.OpenPassiveDataStream(FluentFTP.FtpDataConnectionType,System.String,System.Int64)')
  - [OpenPassiveDataStreamAsync(type,command,restart)](#M-FluentFTP-FtpClient-OpenPassiveDataStreamAsync-FluentFTP-FtpDataConnectionType,System-String,System-Int64,System-Threading-CancellationToken- 'FluentFTP.FtpClient.OpenPassiveDataStreamAsync(FluentFTP.FtpDataConnectionType,System.String,System.Int64,System.Threading.CancellationToken)')
  - [OpenRead(path)](#M-FluentFTP-FtpClient-OpenRead-System-String- 'FluentFTP.FtpClient.OpenRead(System.String)')
  - [OpenRead(path,type)](#M-FluentFTP-FtpClient-OpenRead-System-String,FluentFTP-FtpDataType- 'FluentFTP.FtpClient.OpenRead(System.String,FluentFTP.FtpDataType)')
  - [OpenRead(path,type,checkIfFileExists)](#M-FluentFTP-FtpClient-OpenRead-System-String,FluentFTP-FtpDataType,System-Boolean- 'FluentFTP.FtpClient.OpenRead(System.String,FluentFTP.FtpDataType,System.Boolean)')
  - [OpenRead(path,type,restart)](#M-FluentFTP-FtpClient-OpenRead-System-String,FluentFTP-FtpDataType,System-Int64- 'FluentFTP.FtpClient.OpenRead(System.String,FluentFTP.FtpDataType,System.Int64)')
  - [OpenRead(path,restart)](#M-FluentFTP-FtpClient-OpenRead-System-String,System-Int64- 'FluentFTP.FtpClient.OpenRead(System.String,System.Int64)')
  - [OpenRead(path,restart,checkIfFileExists)](#M-FluentFTP-FtpClient-OpenRead-System-String,System-Int64,System-Boolean- 'FluentFTP.FtpClient.OpenRead(System.String,System.Int64,System.Boolean)')
  - [OpenRead(path,type,restart,checkIfFileExists)](#M-FluentFTP-FtpClient-OpenRead-System-String,FluentFTP-FtpDataType,System-Int64,System-Boolean- 'FluentFTP.FtpClient.OpenRead(System.String,FluentFTP.FtpDataType,System.Int64,System.Boolean)')
  - [OpenReadAsync(path,type,restart,checkIfFileExists,token)](#M-FluentFTP-FtpClient-OpenReadAsync-System-String,FluentFTP-FtpDataType,System-Int64,System-Boolean,System-Threading-CancellationToken- 'FluentFTP.FtpClient.OpenReadAsync(System.String,FluentFTP.FtpDataType,System.Int64,System.Boolean,System.Threading.CancellationToken)')
  - [OpenReadAsync(path,type,restart,token)](#M-FluentFTP-FtpClient-OpenReadAsync-System-String,FluentFTP-FtpDataType,System-Int64,System-Threading-CancellationToken- 'FluentFTP.FtpClient.OpenReadAsync(System.String,FluentFTP.FtpDataType,System.Int64,System.Threading.CancellationToken)')
  - [OpenReadAsync(path,type,token)](#M-FluentFTP-FtpClient-OpenReadAsync-System-String,FluentFTP-FtpDataType,System-Threading-CancellationToken- 'FluentFTP.FtpClient.OpenReadAsync(System.String,FluentFTP.FtpDataType,System.Threading.CancellationToken)')
  - [OpenReadAsync(path,restart,token)](#M-FluentFTP-FtpClient-OpenReadAsync-System-String,System-Int64,System-Threading-CancellationToken- 'FluentFTP.FtpClient.OpenReadAsync(System.String,System.Int64,System.Threading.CancellationToken)')
  - [OpenReadAsync(path,token,token)](#M-FluentFTP-FtpClient-OpenReadAsync-System-String,System-Threading-CancellationToken- 'FluentFTP.FtpClient.OpenReadAsync(System.String,System.Threading.CancellationToken)')
  - [OpenWrite(path)](#M-FluentFTP-FtpClient-OpenWrite-System-String- 'FluentFTP.FtpClient.OpenWrite(System.String)')
  - [OpenWrite(path,type)](#M-FluentFTP-FtpClient-OpenWrite-System-String,FluentFTP-FtpDataType- 'FluentFTP.FtpClient.OpenWrite(System.String,FluentFTP.FtpDataType)')
  - [OpenWrite(path,type,checkIfFileExists)](#M-FluentFTP-FtpClient-OpenWrite-System-String,FluentFTP-FtpDataType,System-Boolean- 'FluentFTP.FtpClient.OpenWrite(System.String,FluentFTP.FtpDataType,System.Boolean)')
  - [OpenWriteAsync(path,type,checkIfFileExists,token)](#M-FluentFTP-FtpClient-OpenWriteAsync-System-String,FluentFTP-FtpDataType,System-Boolean,System-Threading-CancellationToken- 'FluentFTP.FtpClient.OpenWriteAsync(System.String,FluentFTP.FtpDataType,System.Boolean,System.Threading.CancellationToken)')
  - [OpenWriteAsync(path,type,token)](#M-FluentFTP-FtpClient-OpenWriteAsync-System-String,FluentFTP-FtpDataType,System-Threading-CancellationToken- 'FluentFTP.FtpClient.OpenWriteAsync(System.String,FluentFTP.FtpDataType,System.Threading.CancellationToken)')
  - [OpenWriteAsync(path,token,token)](#M-FluentFTP-FtpClient-OpenWriteAsync-System-String,System-Threading-CancellationToken- 'FluentFTP.FtpClient.OpenWriteAsync(System.String,System.Threading.CancellationToken)')
  - [ReadStaleData(closeStream,evenEncrypted,traceData)](#M-FluentFTP-FtpClient-ReadStaleData-System-Boolean,System-Boolean,System-Boolean- 'FluentFTP.FtpClient.ReadStaleData(System.Boolean,System.Boolean,System.Boolean)')
  - [ReadStaleDataAsync(closeStream,evenEncrypted,traceData,token)](#M-FluentFTP-FtpClient-ReadStaleDataAsync-System-Boolean,System-Boolean,System-Boolean,System-Threading-CancellationToken- 'FluentFTP.FtpClient.ReadStaleDataAsync(System.Boolean,System.Boolean,System.Boolean,System.Threading.CancellationToken)')
  - [Rename(path,dest)](#M-FluentFTP-FtpClient-Rename-System-String,System-String- 'FluentFTP.FtpClient.Rename(System.String,System.String)')
  - [RenameAsync(path,dest,token)](#M-FluentFTP-FtpClient-RenameAsync-System-String,System-String,System-Threading-CancellationToken- 'FluentFTP.FtpClient.RenameAsync(System.String,System.String,System.Threading.CancellationToken)')
  - [ReportProgress()](#M-FluentFTP-FtpClient-ReportProgress-System-IProgress{FluentFTP-FtpProgress},System-Int64,System-Int64,System-Int64,System-TimeSpan- 'FluentFTP.FtpClient.ReportProgress(System.IProgress{FluentFTP.FtpProgress},System.Int64,System.Int64,System.Int64,System.TimeSpan)')
  - [ReportProgress()](#M-FluentFTP-FtpClient-ReportProgress-System-Action{FluentFTP-FtpProgress},System-Int64,System-Int64,System-Int64,System-TimeSpan- 'FluentFTP.FtpClient.ReportProgress(System.Action{FluentFTP.FtpProgress},System.Int64,System.Int64,System.Int64,System.TimeSpan)')
  - [ResetStateFlags()](#M-FluentFTP-FtpClient-ResetStateFlags 'FluentFTP.FtpClient.ResetStateFlags')
  - [SetDataType(type)](#M-FluentFTP-FtpClient-SetDataType-FluentFTP-FtpDataType- 'FluentFTP.FtpClient.SetDataType(FluentFTP.FtpDataType)')
  - [SetDataTypeAsync(type,token)](#M-FluentFTP-FtpClient-SetDataTypeAsync-FluentFTP-FtpDataType,System-Threading-CancellationToken- 'FluentFTP.FtpClient.SetDataTypeAsync(FluentFTP.FtpDataType,System.Threading.CancellationToken)')
  - [SetDataTypeNoLock(type)](#M-FluentFTP-FtpClient-SetDataTypeNoLock-FluentFTP-FtpDataType- 'FluentFTP.FtpClient.SetDataTypeNoLock(FluentFTP.FtpDataType)')
  - [SetDataTypeNoLockAsync(type,token)](#M-FluentFTP-FtpClient-SetDataTypeNoLockAsync-FluentFTP-FtpDataType,System-Threading-CancellationToken- 'FluentFTP.FtpClient.SetDataTypeNoLockAsync(FluentFTP.FtpDataType,System.Threading.CancellationToken)')
  - [SetFilePermissions(path,permissions)](#M-FluentFTP-FtpClient-SetFilePermissions-System-String,System-Int32- 'FluentFTP.FtpClient.SetFilePermissions(System.String,System.Int32)')
  - [SetFilePermissions(path,owner,group,other)](#M-FluentFTP-FtpClient-SetFilePermissions-System-String,FluentFTP-FtpPermission,FluentFTP-FtpPermission,FluentFTP-FtpPermission- 'FluentFTP.FtpClient.SetFilePermissions(System.String,FluentFTP.FtpPermission,FluentFTP.FtpPermission,FluentFTP.FtpPermission)')
  - [SetFilePermissionsAsync(path,permissions,token)](#M-FluentFTP-FtpClient-SetFilePermissionsAsync-System-String,System-Int32,System-Threading-CancellationToken- 'FluentFTP.FtpClient.SetFilePermissionsAsync(System.String,System.Int32,System.Threading.CancellationToken)')
  - [SetFilePermissionsAsync(path,owner,group,other,token)](#M-FluentFTP-FtpClient-SetFilePermissionsAsync-System-String,FluentFTP-FtpPermission,FluentFTP-FtpPermission,FluentFTP-FtpPermission,System-Threading-CancellationToken- 'FluentFTP.FtpClient.SetFilePermissionsAsync(System.String,FluentFTP.FtpPermission,FluentFTP.FtpPermission,FluentFTP.FtpPermission,System.Threading.CancellationToken)')
  - [SetHashAlgorithm(type)](#M-FluentFTP-FtpClient-SetHashAlgorithm-FluentFTP-FtpHashAlgorithm- 'FluentFTP.FtpClient.SetHashAlgorithm(FluentFTP.FtpHashAlgorithm)')
  - [SetHashAlgorithmAsync(type)](#M-FluentFTP-FtpClient-SetHashAlgorithmAsync-FluentFTP-FtpHashAlgorithm- 'FluentFTP.FtpClient.SetHashAlgorithmAsync(FluentFTP.FtpHashAlgorithm)')
  - [SetModifiedTime(path,date,type)](#M-FluentFTP-FtpClient-SetModifiedTime-System-String,System-DateTime,FluentFTP-FtpDate- 'FluentFTP.FtpClient.SetModifiedTime(System.String,System.DateTime,FluentFTP.FtpDate)')
  - [SetModifiedTimeAsync(path,date,type,token)](#M-FluentFTP-FtpClient-SetModifiedTimeAsync-System-String,System-DateTime,FluentFTP-FtpDate,System-Threading-CancellationToken- 'FluentFTP.FtpClient.SetModifiedTimeAsync(System.String,System.DateTime,FluentFTP.FtpDate,System.Threading.CancellationToken)')
  - [SetWorkingDirectory(path)](#M-FluentFTP-FtpClient-SetWorkingDirectory-System-String- 'FluentFTP.FtpClient.SetWorkingDirectory(System.String)')
  - [SetWorkingDirectoryAsync(path,token)](#M-FluentFTP-FtpClient-SetWorkingDirectoryAsync-System-String,System-Threading-CancellationToken- 'FluentFTP.FtpClient.SetWorkingDirectoryAsync(System.String,System.Threading.CancellationToken)')
  - [StartListeningOnPort(stream)](#M-FluentFTP-FtpClient-StartListeningOnPort-FluentFTP-FtpDataStream- 'FluentFTP.FtpClient.StartListeningOnPort(FluentFTP.FtpDataStream)')
  - [Upload(fileStream,remotePath,existsMode,createRemoteDir,progress)](#M-FluentFTP-FtpClient-Upload-System-IO-Stream,System-String,FluentFTP-FtpRemoteExists,System-Boolean,System-Action{FluentFTP-FtpProgress}- 'FluentFTP.FtpClient.Upload(System.IO.Stream,System.String,FluentFTP.FtpRemoteExists,System.Boolean,System.Action{FluentFTP.FtpProgress})')
  - [Upload(fileData,remotePath,existsMode,createRemoteDir,progress)](#M-FluentFTP-FtpClient-Upload-System-Byte[],System-String,FluentFTP-FtpRemoteExists,System-Boolean,System-Action{FluentFTP-FtpProgress}- 'FluentFTP.FtpClient.Upload(System.Byte[],System.String,FluentFTP.FtpRemoteExists,System.Boolean,System.Action{FluentFTP.FtpProgress})')
  - [UploadAsync(fileStream,remotePath,existsMode,createRemoteDir,token,progress)](#M-FluentFTP-FtpClient-UploadAsync-System-IO-Stream,System-String,FluentFTP-FtpRemoteExists,System-Boolean,System-IProgress{FluentFTP-FtpProgress},System-Threading-CancellationToken- 'FluentFTP.FtpClient.UploadAsync(System.IO.Stream,System.String,FluentFTP.FtpRemoteExists,System.Boolean,System.IProgress{FluentFTP.FtpProgress},System.Threading.CancellationToken)')
  - [UploadAsync(fileData,remotePath,existsMode,createRemoteDir,token,progress)](#M-FluentFTP-FtpClient-UploadAsync-System-Byte[],System-String,FluentFTP-FtpRemoteExists,System-Boolean,System-IProgress{FluentFTP-FtpProgress},System-Threading-CancellationToken- 'FluentFTP.FtpClient.UploadAsync(System.Byte[],System.String,FluentFTP.FtpRemoteExists,System.Boolean,System.IProgress{FluentFTP.FtpProgress},System.Threading.CancellationToken)')
  - [UploadDirectory(localFolder,remoteFolder,mode,existsMode,verifyOptions,rules,progress)](#M-FluentFTP-FtpClient-UploadDirectory-System-String,System-String,FluentFTP-FtpFolderSyncMode,FluentFTP-FtpRemoteExists,FluentFTP-FtpVerify,System-Collections-Generic-List{FluentFTP-Rules-FtpRule},System-Action{FluentFTP-FtpProgress}- 'FluentFTP.FtpClient.UploadDirectory(System.String,System.String,FluentFTP.FtpFolderSyncMode,FluentFTP.FtpRemoteExists,FluentFTP.FtpVerify,System.Collections.Generic.List{FluentFTP.Rules.FtpRule},System.Action{FluentFTP.FtpProgress})')
  - [UploadDirectoryAsync(localFolder,remoteFolder,mode,existsMode,verifyOptions,rules,progress,token)](#M-FluentFTP-FtpClient-UploadDirectoryAsync-System-String,System-String,FluentFTP-FtpFolderSyncMode,FluentFTP-FtpRemoteExists,FluentFTP-FtpVerify,System-Collections-Generic-List{FluentFTP-Rules-FtpRule},System-IProgress{FluentFTP-FtpProgress},System-Threading-CancellationToken- 'FluentFTP.FtpClient.UploadDirectoryAsync(System.String,System.String,FluentFTP.FtpFolderSyncMode,FluentFTP.FtpRemoteExists,FluentFTP.FtpVerify,System.Collections.Generic.List{FluentFTP.Rules.FtpRule},System.IProgress{FluentFTP.FtpProgress},System.Threading.CancellationToken)')
  - [UploadDirectoryFiles()](#M-FluentFTP-FtpClient-UploadDirectoryFiles-System-Collections-Generic-List{FluentFTP-FtpResult},FluentFTP-FtpRemoteExists,FluentFTP-FtpVerify,System-Action{FluentFTP-FtpProgress},FluentFTP-FtpListItem[]- 'FluentFTP.FtpClient.UploadDirectoryFiles(System.Collections.Generic.List{FluentFTP.FtpResult},FluentFTP.FtpRemoteExists,FluentFTP.FtpVerify,System.Action{FluentFTP.FtpProgress},FluentFTP.FtpListItem[])')
  - [UploadDirectoryFilesAsync()](#M-FluentFTP-FtpClient-UploadDirectoryFilesAsync-System-Collections-Generic-List{FluentFTP-FtpResult},FluentFTP-FtpRemoteExists,FluentFTP-FtpVerify,System-IProgress{FluentFTP-FtpProgress},FluentFTP-FtpListItem[],System-Threading-CancellationToken- 'FluentFTP.FtpClient.UploadDirectoryFilesAsync(System.Collections.Generic.List{FluentFTP.FtpResult},FluentFTP.FtpRemoteExists,FluentFTP.FtpVerify,System.IProgress{FluentFTP.FtpProgress},FluentFTP.FtpListItem[],System.Threading.CancellationToken)')
  - [UploadFile(localPath,remotePath,existsMode,createRemoteDir,verifyOptions,progress)](#M-FluentFTP-FtpClient-UploadFile-System-String,System-String,FluentFTP-FtpRemoteExists,System-Boolean,FluentFTP-FtpVerify,System-Action{FluentFTP-FtpProgress}- 'FluentFTP.FtpClient.UploadFile(System.String,System.String,FluentFTP.FtpRemoteExists,System.Boolean,FluentFTP.FtpVerify,System.Action{FluentFTP.FtpProgress})')
  - [UploadFileAsync(localPath,remotePath,existsMode,createRemoteDir,verifyOptions,token,progress)](#M-FluentFTP-FtpClient-UploadFileAsync-System-String,System-String,FluentFTP-FtpRemoteExists,System-Boolean,FluentFTP-FtpVerify,System-IProgress{FluentFTP-FtpProgress},System-Threading-CancellationToken- 'FluentFTP.FtpClient.UploadFileAsync(System.String,System.String,FluentFTP.FtpRemoteExists,System.Boolean,FluentFTP.FtpVerify,System.IProgress{FluentFTP.FtpProgress},System.Threading.CancellationToken)')
  - [UploadFileInternal()](#M-FluentFTP-FtpClient-UploadFileInternal-System-IO-Stream,System-String,System-Boolean,FluentFTP-FtpRemoteExists,System-Boolean,System-Boolean,System-Action{FluentFTP-FtpProgress}- 'FluentFTP.FtpClient.UploadFileInternal(System.IO.Stream,System.String,System.Boolean,FluentFTP.FtpRemoteExists,System.Boolean,System.Boolean,System.Action{FluentFTP.FtpProgress})')
  - [UploadFileInternalAsync()](#M-FluentFTP-FtpClient-UploadFileInternalAsync-System-IO-Stream,System-String,System-Boolean,FluentFTP-FtpRemoteExists,System-Boolean,System-Boolean,System-IProgress{FluentFTP-FtpProgress},System-Threading-CancellationToken- 'FluentFTP.FtpClient.UploadFileInternalAsync(System.IO.Stream,System.String,System.Boolean,FluentFTP.FtpRemoteExists,System.Boolean,System.Boolean,System.IProgress{FluentFTP.FtpProgress},System.Threading.CancellationToken)')
  - [UploadFiles(localPaths,remoteDir,existsMode,createRemoteDir,verifyOptions,errorHandling)](#M-FluentFTP-FtpClient-UploadFiles-System-Collections-Generic-IEnumerable{System-String},System-String,FluentFTP-FtpRemoteExists,System-Boolean,FluentFTP-FtpVerify,FluentFTP-FtpError- 'FluentFTP.FtpClient.UploadFiles(System.Collections.Generic.IEnumerable{System.String},System.String,FluentFTP.FtpRemoteExists,System.Boolean,FluentFTP.FtpVerify,FluentFTP.FtpError)')
  - [UploadFiles(localFiles,remoteDir,existsMode,createRemoteDir,verifyOptions,errorHandling)](#M-FluentFTP-FtpClient-UploadFiles-System-Collections-Generic-IEnumerable{System-IO-FileInfo},System-String,FluentFTP-FtpRemoteExists,System-Boolean,FluentFTP-FtpVerify,FluentFTP-FtpError- 'FluentFTP.FtpClient.UploadFiles(System.Collections.Generic.IEnumerable{System.IO.FileInfo},System.String,FluentFTP.FtpRemoteExists,System.Boolean,FluentFTP.FtpVerify,FluentFTP.FtpError)')
  - [UploadFilesAsync(localPaths,remoteDir,existsMode,createRemoteDir,verifyOptions,errorHandling,token)](#M-FluentFTP-FtpClient-UploadFilesAsync-System-Collections-Generic-IEnumerable{System-String},System-String,FluentFTP-FtpRemoteExists,System-Boolean,FluentFTP-FtpVerify,FluentFTP-FtpError,System-Threading-CancellationToken- 'FluentFTP.FtpClient.UploadFilesAsync(System.Collections.Generic.IEnumerable{System.String},System.String,FluentFTP.FtpRemoteExists,System.Boolean,FluentFTP.FtpVerify,FluentFTP.FtpError,System.Threading.CancellationToken)')
  - [UploadSubDirectories()](#M-FluentFTP-FtpClient-UploadSubDirectories-System-Collections-Generic-List{FluentFTP-FtpResult}- 'FluentFTP.FtpClient.UploadSubDirectories(System.Collections.Generic.List{FluentFTP.FtpResult})')
  - [UploadSubDirectoriesAsync()](#M-FluentFTP-FtpClient-UploadSubDirectoriesAsync-System-Collections-Generic-List{FluentFTP-FtpResult},System-Threading-CancellationToken- 'FluentFTP.FtpClient.UploadSubDirectoriesAsync(System.Collections.Generic.List{FluentFTP.FtpResult},System.Threading.CancellationToken)')
  - [ValidateHost(host)](#M-FluentFTP-FtpClient-ValidateHost-System-Uri- 'FluentFTP.FtpClient.ValidateHost(System.Uri)')
  - [WasGetListingRecursive(options)](#M-FluentFTP-FtpClient-WasGetListingRecursive-FluentFTP-FtpListOption- 'FluentFTP.FtpClient.WasGetListingRecursive(FluentFTP.FtpListOption)')
- [FtpClientBlueCoatProxy](#T-FluentFTP-Proxy-FtpClientBlueCoatProxy 'FluentFTP.Proxy.FtpClientBlueCoatProxy')
  - [#ctor(proxy)](#M-FluentFTP-Proxy-FtpClientBlueCoatProxy-#ctor-FluentFTP-Proxy-ProxyInfo- 'FluentFTP.Proxy.FtpClientBlueCoatProxy.#ctor(FluentFTP.Proxy.ProxyInfo)')
  - [Create()](#M-FluentFTP-Proxy-FtpClientBlueCoatProxy-Create 'FluentFTP.Proxy.FtpClientBlueCoatProxy.Create')
  - [Handshake()](#M-FluentFTP-Proxy-FtpClientBlueCoatProxy-Handshake 'FluentFTP.Proxy.FtpClientBlueCoatProxy.Handshake')
- [FtpClientHttp11Proxy](#T-FluentFTP-Proxy-FtpClientHttp11Proxy 'FluentFTP.Proxy.FtpClientHttp11Proxy')
  - [#ctor(proxy)](#M-FluentFTP-Proxy-FtpClientHttp11Proxy-#ctor-FluentFTP-Proxy-ProxyInfo- 'FluentFTP.Proxy.FtpClientHttp11Proxy.#ctor(FluentFTP.Proxy.ProxyInfo)')
  - [Connect(stream)](#M-FluentFTP-Proxy-FtpClientHttp11Proxy-Connect-FluentFTP-FtpSocketStream- 'FluentFTP.Proxy.FtpClientHttp11Proxy.Connect(FluentFTP.FtpSocketStream)')
  - [Connect(stream,host,port,ipVersions)](#M-FluentFTP-Proxy-FtpClientHttp11Proxy-Connect-FluentFTP-FtpSocketStream,System-String,System-Int32,FluentFTP-FtpIpVersion- 'FluentFTP.Proxy.FtpClientHttp11Proxy.Connect(FluentFTP.FtpSocketStream,System.String,System.Int32,FluentFTP.FtpIpVersion)')
  - [ConnectAsync(stream)](#M-FluentFTP-Proxy-FtpClientHttp11Proxy-ConnectAsync-FluentFTP-FtpSocketStream,System-Threading-CancellationToken- 'FluentFTP.Proxy.FtpClientHttp11Proxy.ConnectAsync(FluentFTP.FtpSocketStream,System.Threading.CancellationToken)')
  - [ConnectAsync(stream,host,port,ipVersions,token)](#M-FluentFTP-Proxy-FtpClientHttp11Proxy-ConnectAsync-FluentFTP-FtpSocketStream,System-String,System-Int32,FluentFTP-FtpIpVersion,System-Threading-CancellationToken- 'FluentFTP.Proxy.FtpClientHttp11Proxy.ConnectAsync(FluentFTP.FtpSocketStream,System.String,System.Int32,FluentFTP.FtpIpVersion,System.Threading.CancellationToken)')
  - [Create()](#M-FluentFTP-Proxy-FtpClientHttp11Proxy-Create 'FluentFTP.Proxy.FtpClientHttp11Proxy.Create')
  - [Handshake()](#M-FluentFTP-Proxy-FtpClientHttp11Proxy-Handshake 'FluentFTP.Proxy.FtpClientHttp11Proxy.Handshake')
- [FtpClientProxy](#T-FluentFTP-Proxy-FtpClientProxy 'FluentFTP.Proxy.FtpClientProxy')
  - [#ctor(proxy)](#M-FluentFTP-Proxy-FtpClientProxy-#ctor-FluentFTP-Proxy-ProxyInfo- 'FluentFTP.Proxy.FtpClientProxy.#ctor(FluentFTP.Proxy.ProxyInfo)')
  - [Proxy](#P-FluentFTP-Proxy-FtpClientProxy-Proxy 'FluentFTP.Proxy.FtpClientProxy.Proxy')
  - [Connect(stream)](#M-FluentFTP-Proxy-FtpClientProxy-Connect-FluentFTP-FtpSocketStream- 'FluentFTP.Proxy.FtpClientProxy.Connect(FluentFTP.FtpSocketStream)')
  - [ConnectAsync(stream,token)](#M-FluentFTP-Proxy-FtpClientProxy-ConnectAsync-FluentFTP-FtpSocketStream,System-Threading-CancellationToken- 'FluentFTP.Proxy.FtpClientProxy.ConnectAsync(FluentFTP.FtpSocketStream,System.Threading.CancellationToken)')
- [FtpClientUserAtHostProxy](#T-FluentFTP-Proxy-FtpClientUserAtHostProxy 'FluentFTP.Proxy.FtpClientUserAtHostProxy')
  - [#ctor(proxy)](#M-FluentFTP-Proxy-FtpClientUserAtHostProxy-#ctor-FluentFTP-Proxy-ProxyInfo- 'FluentFTP.Proxy.FtpClientUserAtHostProxy.#ctor(FluentFTP.Proxy.ProxyInfo)')
  - [Create()](#M-FluentFTP-Proxy-FtpClientUserAtHostProxy-Create 'FluentFTP.Proxy.FtpClientUserAtHostProxy.Create')
  - [Handshake()](#M-FluentFTP-Proxy-FtpClientUserAtHostProxy-Handshake 'FluentFTP.Proxy.FtpClientUserAtHostProxy.Handshake')
- [FtpCommandException](#T-FluentFTP-FtpCommandException 'FluentFTP.FtpCommandException')
  - [#ctor(code,message)](#M-FluentFTP-FtpCommandException-#ctor-System-String,System-String- 'FluentFTP.FtpCommandException.#ctor(System.String,System.String)')
  - [#ctor(reply)](#M-FluentFTP-FtpCommandException-#ctor-FluentFTP-FtpReply- 'FluentFTP.FtpCommandException.#ctor(FluentFTP.FtpReply)')
  - [#ctor()](#M-FluentFTP-FtpCommandException-#ctor-System-Runtime-Serialization-SerializationInfo,System-Runtime-Serialization-StreamingContext- 'FluentFTP.FtpCommandException.#ctor(System.Runtime.Serialization.SerializationInfo,System.Runtime.Serialization.StreamingContext)')
  - [CompletionCode](#P-FluentFTP-FtpCommandException-CompletionCode 'FluentFTP.FtpCommandException.CompletionCode')
  - [ResponseType](#P-FluentFTP-FtpCommandException-ResponseType 'FluentFTP.FtpCommandException.ResponseType')
- [FtpDataConnectionType](#T-FluentFTP-FtpDataConnectionType 'FluentFTP.FtpDataConnectionType')
  - [AutoActive](#F-FluentFTP-FtpDataConnectionType-AutoActive 'FluentFTP.FtpDataConnectionType.AutoActive')
  - [AutoPassive](#F-FluentFTP-FtpDataConnectionType-AutoPassive 'FluentFTP.FtpDataConnectionType.AutoPassive')
  - [EPRT](#F-FluentFTP-FtpDataConnectionType-EPRT 'FluentFTP.FtpDataConnectionType.EPRT')
  - [EPSV](#F-FluentFTP-FtpDataConnectionType-EPSV 'FluentFTP.FtpDataConnectionType.EPSV')
  - [PASV](#F-FluentFTP-FtpDataConnectionType-PASV 'FluentFTP.FtpDataConnectionType.PASV')
  - [PASVEX](#F-FluentFTP-FtpDataConnectionType-PASVEX 'FluentFTP.FtpDataConnectionType.PASVEX')
  - [PORT](#F-FluentFTP-FtpDataConnectionType-PORT 'FluentFTP.FtpDataConnectionType.PORT')
- [FtpDataStream](#T-FluentFTP-FtpDataStream 'FluentFTP.FtpDataStream')
  - [#ctor(conn)](#M-FluentFTP-FtpDataStream-#ctor-FluentFTP-FtpClient- 'FluentFTP.FtpDataStream.#ctor(FluentFTP.FtpClient)')
  - [CommandStatus](#P-FluentFTP-FtpDataStream-CommandStatus 'FluentFTP.FtpDataStream.CommandStatus')
  - [ControlConnection](#P-FluentFTP-FtpDataStream-ControlConnection 'FluentFTP.FtpDataStream.ControlConnection')
  - [Length](#P-FluentFTP-FtpDataStream-Length 'FluentFTP.FtpDataStream.Length')
  - [Position](#P-FluentFTP-FtpDataStream-Position 'FluentFTP.FtpDataStream.Position')
  - [Close()](#M-FluentFTP-FtpDataStream-Close 'FluentFTP.FtpDataStream.Close')
  - [Finalize()](#M-FluentFTP-FtpDataStream-Finalize 'FluentFTP.FtpDataStream.Finalize')
  - [Read(buffer,offset,count)](#M-FluentFTP-FtpDataStream-Read-System-Byte[],System-Int32,System-Int32- 'FluentFTP.FtpDataStream.Read(System.Byte[],System.Int32,System.Int32)')
  - [ReadAsync(buffer,offset,count,token)](#M-FluentFTP-FtpDataStream-ReadAsync-System-Byte[],System-Int32,System-Int32,System-Threading-CancellationToken- 'FluentFTP.FtpDataStream.ReadAsync(System.Byte[],System.Int32,System.Int32,System.Threading.CancellationToken)')
  - [SetLength(value)](#M-FluentFTP-FtpDataStream-SetLength-System-Int64- 'FluentFTP.FtpDataStream.SetLength(System.Int64)')
  - [SetPosition(pos)](#M-FluentFTP-FtpDataStream-SetPosition-System-Int64- 'FluentFTP.FtpDataStream.SetPosition(System.Int64)')
  - [Write(buffer,offset,count)](#M-FluentFTP-FtpDataStream-Write-System-Byte[],System-Int32,System-Int32- 'FluentFTP.FtpDataStream.Write(System.Byte[],System.Int32,System.Int32)')
  - [WriteAsync(buffer,offset,count,token)](#M-FluentFTP-FtpDataStream-WriteAsync-System-Byte[],System-Int32,System-Int32,System-Threading-CancellationToken- 'FluentFTP.FtpDataStream.WriteAsync(System.Byte[],System.Int32,System.Int32,System.Threading.CancellationToken)')
- [FtpDataType](#T-FluentFTP-FtpDataType 'FluentFTP.FtpDataType')
  - [ASCII](#F-FluentFTP-FtpDataType-ASCII 'FluentFTP.FtpDataType.ASCII')
  - [Binary](#F-FluentFTP-FtpDataType-Binary 'FluentFTP.FtpDataType.Binary')
- [FtpDate](#T-FluentFTP-FtpDate 'FluentFTP.FtpDate')
  - [Local](#F-FluentFTP-FtpDate-Local 'FluentFTP.FtpDate.Local')
  - [Original](#F-FluentFTP-FtpDate-Original 'FluentFTP.FtpDate.Original')
  - [UTC](#F-FluentFTP-FtpDate-UTC 'FluentFTP.FtpDate.UTC')
- [FtpEncryptionMode](#T-FluentFTP-FtpEncryptionMode 'FluentFTP.FtpEncryptionMode')
  - [Explicit](#F-FluentFTP-FtpEncryptionMode-Explicit 'FluentFTP.FtpEncryptionMode.Explicit')
  - [Implicit](#F-FluentFTP-FtpEncryptionMode-Implicit 'FluentFTP.FtpEncryptionMode.Implicit')
  - [None](#F-FluentFTP-FtpEncryptionMode-None 'FluentFTP.FtpEncryptionMode.None')
- [FtpError](#T-FluentFTP-FtpError 'FluentFTP.FtpError')
  - [DeleteProcessed](#F-FluentFTP-FtpError-DeleteProcessed 'FluentFTP.FtpError.DeleteProcessed')
  - [None](#F-FluentFTP-FtpError-None 'FluentFTP.FtpError.None')
  - [Stop](#F-FluentFTP-FtpError-Stop 'FluentFTP.FtpError.Stop')
  - [Throw](#F-FluentFTP-FtpError-Throw 'FluentFTP.FtpError.Throw')
- [FtpException](#T-FluentFTP-FtpException 'FluentFTP.FtpException')
  - [#ctor(message)](#M-FluentFTP-FtpException-#ctor-System-String- 'FluentFTP.FtpException.#ctor(System.String)')
  - [#ctor(message,innerException)](#M-FluentFTP-FtpException-#ctor-System-String,System-Exception- 'FluentFTP.FtpException.#ctor(System.String,System.Exception)')
  - [#ctor()](#M-FluentFTP-FtpException-#ctor-System-Runtime-Serialization-SerializationInfo,System-Runtime-Serialization-StreamingContext- 'FluentFTP.FtpException.#ctor(System.Runtime.Serialization.SerializationInfo,System.Runtime.Serialization.StreamingContext)')
- [FtpExists](#T-FluentFTP-FtpExists 'FluentFTP.FtpExists')
- [FtpExtensions](#T-FluentFTP-FtpExtensions 'FluentFTP.FtpExtensions')
  - [AddOnce\`\`1()](#M-FluentFTP-FtpExtensions-AddOnce``1-System-Collections-Generic-List{``0},``0- 'FluentFTP.FtpExtensions.AddOnce``1(System.Collections.Generic.List{``0},``0)')
  - [AddPrefix()](#M-FluentFTP-FtpExtensions-AddPrefix-System-String[],System-String,System-Boolean- 'FluentFTP.FtpExtensions.AddPrefix(System.String[],System.String,System.Boolean)')
  - [AddPrefix()](#M-FluentFTP-FtpExtensions-AddPrefix-System-Collections-Generic-List{System-String},System-String,System-Boolean- 'FluentFTP.FtpExtensions.AddPrefix(System.Collections.Generic.List{System.String},System.String,System.Boolean)')
  - [CalcChmod()](#M-FluentFTP-FtpExtensions-CalcChmod-FluentFTP-FtpPermission,FluentFTP-FtpPermission,FluentFTP-FtpPermission- 'FluentFTP.FtpExtensions.CalcChmod(FluentFTP.FtpPermission,FluentFTP.FtpPermission,FluentFTP.FtpPermission)')
  - [CalculateChmod()](#M-FluentFTP-FtpExtensions-CalculateChmod-FluentFTP-FtpListItem- 'FluentFTP.FtpExtensions.CalculateChmod(FluentFTP.FtpListItem)')
  - [CalculateFullFtpPath()](#M-FluentFTP-FtpExtensions-CalculateFullFtpPath-FluentFTP-FtpListItem,FluentFTP-FtpClient,System-String,System-Boolean- 'FluentFTP.FtpExtensions.CalculateFullFtpPath(FluentFTP.FtpListItem,FluentFTP.FtpClient,System.String,System.Boolean)')
  - [CalculateUnixPermissions()](#M-FluentFTP-FtpExtensions-CalculateUnixPermissions-FluentFTP-FtpListItem,System-String- 'FluentFTP.FtpExtensions.CalculateUnixPermissions(FluentFTP.FtpListItem,System.String)')
  - [ContainsAny()](#M-FluentFTP-FtpExtensions-ContainsAny-System-String,System-String[],System-Int32- 'FluentFTP.FtpExtensions.ContainsAny(System.String,System.String[],System.Int32)')
  - [EnsureDirectory()](#M-FluentFTP-FtpExtensions-EnsureDirectory-System-String- 'FluentFTP.FtpExtensions.EnsureDirectory(System.String)')
  - [EnsurePostfix()](#M-FluentFTP-FtpExtensions-EnsurePostfix-System-String,System-String- 'FluentFTP.FtpExtensions.EnsurePostfix(System.String,System.String)')
  - [EnsurePrefix()](#M-FluentFTP-FtpExtensions-EnsurePrefix-System-String,System-String- 'FluentFTP.FtpExtensions.EnsurePrefix(System.String,System.String)')
  - [EscapeStringLiteral()](#M-FluentFTP-FtpExtensions-EscapeStringLiteral-System-String- 'FluentFTP.FtpExtensions.EscapeStringLiteral(System.String)')
  - [FileExistsInListing(fileList,path)](#M-FluentFTP-FtpExtensions-FileExistsInListing-FluentFTP-FtpListItem[],System-String- 'FluentFTP.FtpExtensions.FileExistsInListing(FluentFTP.FtpListItem[],System.String)')
  - [FileExistsInNameListing(fileList,path)](#M-FluentFTP-FtpExtensions-FileExistsInNameListing-System-String[],System-String- 'FluentFTP.FtpExtensions.FileExistsInNameListing(System.String[],System.String)')
  - [FileSizeToString()](#M-FluentFTP-FtpExtensions-FileSizeToString-System-Int32- 'FluentFTP.FtpExtensions.FileSizeToString(System.Int32)')
  - [FileSizeToString()](#M-FluentFTP-FtpExtensions-FileSizeToString-System-UInt32- 'FluentFTP.FtpExtensions.FileSizeToString(System.UInt32)')
  - [FileSizeToString()](#M-FluentFTP-FtpExtensions-FileSizeToString-System-UInt64- 'FluentFTP.FtpExtensions.FileSizeToString(System.UInt64)')
  - [FileSizeToString()](#M-FluentFTP-FtpExtensions-FileSizeToString-System-Int64- 'FluentFTP.FtpExtensions.FileSizeToString(System.Int64)')
  - [FromAsync\`\`5(factory,beginMethod,endMethod,arg1,arg2,arg3,arg4,state)](#M-FluentFTP-FtpExtensions-FromAsync``5-System-Threading-Tasks-TaskFactory,System-Func{``0,``1,``2,``3,System-AsyncCallback,System-Object,System-IAsyncResult},System-Func{System-IAsyncResult,``4},``0,``1,``2,``3,System-Object- 'FluentFTP.FtpExtensions.FromAsync``5(System.Threading.Tasks.TaskFactory,System.Func{``0,``1,``2,``3,System.AsyncCallback,System.Object,System.IAsyncResult},System.Func{System.IAsyncResult,``4},``0,``1,``2,``3,System.Object)')
  - [GetFtpDate(date,style)](#M-FluentFTP-FtpExtensions-GetFtpDate-System-String,System-Globalization-DateTimeStyles- 'FluentFTP.FtpExtensions.GetFtpDate(System.String,System.Globalization.DateTimeStyles)')
  - [GetFtpDirectoryName(path)](#M-FluentFTP-FtpExtensions-GetFtpDirectoryName-System-String- 'FluentFTP.FtpExtensions.GetFtpDirectoryName(System.String)')
  - [GetFtpFileName(path)](#M-FluentFTP-FtpExtensions-GetFtpFileName-System-String- 'FluentFTP.FtpExtensions.GetFtpFileName(System.String)')
  - [GetFtpPath(path)](#M-FluentFTP-FtpExtensions-GetFtpPath-System-String- 'FluentFTP.FtpExtensions.GetFtpPath(System.String)')
  - [GetFtpPath(path,segments)](#M-FluentFTP-FtpExtensions-GetFtpPath-System-String,System-String[]- 'FluentFTP.FtpExtensions.GetFtpPath(System.String,System.String[])')
  - [HasPermission()](#M-FluentFTP-FtpExtensions-HasPermission-FluentFTP-FtpPermission,FluentFTP-FtpPermission- 'FluentFTP.FtpExtensions.HasPermission(FluentFTP.FtpPermission,FluentFTP.FtpPermission)')
  - [IsAbsolutePath()](#M-FluentFTP-FtpExtensions-IsAbsolutePath-System-String- 'FluentFTP.FtpExtensions.IsAbsolutePath(System.String)')
  - [IsBlank()](#M-FluentFTP-FtpExtensions-IsBlank-System-String- 'FluentFTP.FtpExtensions.IsBlank(System.String)')
  - [IsBlank()](#M-FluentFTP-FtpExtensions-IsBlank-System-Collections-IList- 'FluentFTP.FtpExtensions.IsBlank(System.Collections.IList)')
  - [IsBlank()](#M-FluentFTP-FtpExtensions-IsBlank-System-Collections-IEnumerable- 'FluentFTP.FtpExtensions.IsBlank(System.Collections.IEnumerable)')
  - [IsFtpRootDirectory(ftppath)](#M-FluentFTP-FtpExtensions-IsFtpRootDirectory-System-String- 'FluentFTP.FtpExtensions.IsFtpRootDirectory(System.String)')
  - [IsKnownError()](#M-FluentFTP-FtpExtensions-IsKnownError-System-String,System-String[]- 'FluentFTP.FtpExtensions.IsKnownError(System.String,System.String[])')
  - [IsNullOrWhiteSpace()](#M-FluentFTP-FtpExtensions-IsNullOrWhiteSpace-System-String- 'FluentFTP.FtpExtensions.IsNullOrWhiteSpace(System.String)')
  - [IsNumeric()](#M-FluentFTP-FtpExtensions-IsNumeric-System-String- 'FluentFTP.FtpExtensions.IsNumeric(System.String)')
  - [IsValidCombination(options)](#M-FluentFTP-FtpExtensions-IsValidCombination-FluentFTP-FtpError- 'FluentFTP.FtpExtensions.IsValidCombination(FluentFTP.FtpError)')
  - [ItemsToString()](#M-FluentFTP-FtpExtensions-ItemsToString-System-Object[]- 'FluentFTP.FtpExtensions.ItemsToString(System.Object[])')
  - [Join()](#M-FluentFTP-FtpExtensions-Join-System-String[],System-String- 'FluentFTP.FtpExtensions.Join(System.String[],System.String)')
  - [Join()](#M-FluentFTP-FtpExtensions-Join-System-Collections-Generic-List{System-String},System-String- 'FluentFTP.FtpExtensions.Join(System.Collections.Generic.List{System.String},System.String)')
  - [SplitString()](#M-FluentFTP-FtpExtensions-SplitString-System-String- 'FluentFTP.FtpExtensions.SplitString(System.String)')
  - [ValidateFtpServer(uri)](#M-FluentFTP-FtpExtensions-ValidateFtpServer-System-Uri- 'FluentFTP.FtpExtensions.ValidateFtpServer(System.Uri)')
- [FtpFileExtensionRule](#T-FluentFTP-Rules-FtpFileExtensionRule 'FluentFTP.Rules.FtpFileExtensionRule')
  - [#ctor(whitelist,exts)](#M-FluentFTP-Rules-FtpFileExtensionRule-#ctor-System-Boolean,System-Collections-Generic-IList{System-String}- 'FluentFTP.Rules.FtpFileExtensionRule.#ctor(System.Boolean,System.Collections.Generic.IList{System.String})')
  - [Exts](#F-FluentFTP-Rules-FtpFileExtensionRule-Exts 'FluentFTP.Rules.FtpFileExtensionRule.Exts')
  - [Whitelist](#F-FluentFTP-Rules-FtpFileExtensionRule-Whitelist 'FluentFTP.Rules.FtpFileExtensionRule.Whitelist')
  - [IsAllowed()](#M-FluentFTP-Rules-FtpFileExtensionRule-IsAllowed-FluentFTP-FtpListItem- 'FluentFTP.Rules.FtpFileExtensionRule.IsAllowed(FluentFTP.FtpListItem)')
- [FtpFileNameRule](#T-FluentFTP-Rules-FtpFileNameRule 'FluentFTP.Rules.FtpFileNameRule')
  - [#ctor(whitelist,names)](#M-FluentFTP-Rules-FtpFileNameRule-#ctor-System-Boolean,System-Collections-Generic-IList{System-String}- 'FluentFTP.Rules.FtpFileNameRule.#ctor(System.Boolean,System.Collections.Generic.IList{System.String})')
  - [Names](#F-FluentFTP-Rules-FtpFileNameRule-Names 'FluentFTP.Rules.FtpFileNameRule.Names')
  - [Whitelist](#F-FluentFTP-Rules-FtpFileNameRule-Whitelist 'FluentFTP.Rules.FtpFileNameRule.Whitelist')
  - [IsAllowed()](#M-FluentFTP-Rules-FtpFileNameRule-IsAllowed-FluentFTP-FtpListItem- 'FluentFTP.Rules.FtpFileNameRule.IsAllowed(FluentFTP.FtpListItem)')
- [FtpFileSystemObjectSubType](#T-FluentFTP-FtpFileSystemObjectSubType 'FluentFTP.FtpFileSystemObjectSubType')
  - [ParentDirectory](#F-FluentFTP-FtpFileSystemObjectSubType-ParentDirectory 'FluentFTP.FtpFileSystemObjectSubType.ParentDirectory')
  - [SelfDirectory](#F-FluentFTP-FtpFileSystemObjectSubType-SelfDirectory 'FluentFTP.FtpFileSystemObjectSubType.SelfDirectory')
  - [SubDirectory](#F-FluentFTP-FtpFileSystemObjectSubType-SubDirectory 'FluentFTP.FtpFileSystemObjectSubType.SubDirectory')
  - [Unknown](#F-FluentFTP-FtpFileSystemObjectSubType-Unknown 'FluentFTP.FtpFileSystemObjectSubType.Unknown')
- [FtpFileSystemObjectType](#T-FluentFTP-FtpFileSystemObjectType 'FluentFTP.FtpFileSystemObjectType')
  - [Directory](#F-FluentFTP-FtpFileSystemObjectType-Directory 'FluentFTP.FtpFileSystemObjectType.Directory')
  - [File](#F-FluentFTP-FtpFileSystemObjectType-File 'FluentFTP.FtpFileSystemObjectType.File')
  - [Link](#F-FluentFTP-FtpFileSystemObjectType-Link 'FluentFTP.FtpFileSystemObjectType.Link')
- [FtpFolderNameRule](#T-FluentFTP-Rules-FtpFolderNameRule 'FluentFTP.Rules.FtpFolderNameRule')
  - [#ctor(whitelist,names)](#M-FluentFTP-Rules-FtpFolderNameRule-#ctor-System-Boolean,System-Collections-Generic-IList{System-String}- 'FluentFTP.Rules.FtpFolderNameRule.#ctor(System.Boolean,System.Collections.Generic.IList{System.String})')
  - [Names](#F-FluentFTP-Rules-FtpFolderNameRule-Names 'FluentFTP.Rules.FtpFolderNameRule.Names')
  - [Whitelist](#F-FluentFTP-Rules-FtpFolderNameRule-Whitelist 'FluentFTP.Rules.FtpFolderNameRule.Whitelist')
  - [IsAllowed()](#M-FluentFTP-Rules-FtpFolderNameRule-IsAllowed-FluentFTP-FtpListItem- 'FluentFTP.Rules.FtpFolderNameRule.IsAllowed(FluentFTP.FtpListItem)')
- [FtpFolderSyncMode](#T-FluentFTP-FtpFolderSyncMode 'FluentFTP.FtpFolderSyncMode')
  - [Mirror](#F-FluentFTP-FtpFolderSyncMode-Mirror 'FluentFTP.FtpFolderSyncMode.Mirror')
  - [Update](#F-FluentFTP-FtpFolderSyncMode-Update 'FluentFTP.FtpFolderSyncMode.Update')
- [FtpHash](#T-FluentFTP-FtpHash 'FluentFTP.FtpHash')
  - [#ctor()](#M-FluentFTP-FtpHash-#ctor 'FluentFTP.FtpHash.#ctor')
  - [Algorithm](#P-FluentFTP-FtpHash-Algorithm 'FluentFTP.FtpHash.Algorithm')
  - [IsValid](#P-FluentFTP-FtpHash-IsValid 'FluentFTP.FtpHash.IsValid')
  - [Value](#P-FluentFTP-FtpHash-Value 'FluentFTP.FtpHash.Value')
  - [Verify(file)](#M-FluentFTP-FtpHash-Verify-System-String- 'FluentFTP.FtpHash.Verify(System.String)')
  - [Verify(istream)](#M-FluentFTP-FtpHash-Verify-System-IO-Stream- 'FluentFTP.FtpHash.Verify(System.IO.Stream)')
- [FtpHashAlgorithm](#T-FluentFTP-FtpHashAlgorithm 'FluentFTP.FtpHashAlgorithm')
  - [CRC](#F-FluentFTP-FtpHashAlgorithm-CRC 'FluentFTP.FtpHashAlgorithm.CRC')
  - [MD5](#F-FluentFTP-FtpHashAlgorithm-MD5 'FluentFTP.FtpHashAlgorithm.MD5')
  - [NONE](#F-FluentFTP-FtpHashAlgorithm-NONE 'FluentFTP.FtpHashAlgorithm.NONE')
  - [SHA1](#F-FluentFTP-FtpHashAlgorithm-SHA1 'FluentFTP.FtpHashAlgorithm.SHA1')
  - [SHA256](#F-FluentFTP-FtpHashAlgorithm-SHA256 'FluentFTP.FtpHashAlgorithm.SHA256')
  - [SHA512](#F-FluentFTP-FtpHashAlgorithm-SHA512 'FluentFTP.FtpHashAlgorithm.SHA512')
- [FtpHashAlgorithms](#T-FluentFTP-Helpers-FtpHashAlgorithms 'FluentFTP.Helpers.FtpHashAlgorithms')
  - [FromString(ftpHashAlgorithm)](#M-FluentFTP-Helpers-FtpHashAlgorithms-FromString-System-String- 'FluentFTP.Helpers.FtpHashAlgorithms.FromString(System.String)')
  - [ToString(ftpHashAlgorithm)](#M-FluentFTP-Helpers-FtpHashAlgorithms-ToString-FluentFTP-FtpHashAlgorithm- 'FluentFTP.Helpers.FtpHashAlgorithms.ToString(FluentFTP.FtpHashAlgorithm)')
- [FtpIBMParser](#T-FluentFTP-Helpers-Parsers-FtpIBMParser 'FluentFTP.Helpers.Parsers.FtpIBMParser')
  - [IsValid()](#M-FluentFTP-Helpers-Parsers-FtpIBMParser-IsValid-FluentFTP-FtpClient,System-String[]- 'FluentFTP.Helpers.Parsers.FtpIBMParser.IsValid(FluentFTP.FtpClient,System.String[])')
  - [Parse(client,record)](#M-FluentFTP-Helpers-Parsers-FtpIBMParser-Parse-FluentFTP-FtpClient,System-String- 'FluentFTP.Helpers.Parsers.FtpIBMParser.Parse(FluentFTP.FtpClient,System.String)')
  - [ParseDateTime()](#M-FluentFTP-Helpers-Parsers-FtpIBMParser-ParseDateTime-FluentFTP-FtpClient,System-String- 'FluentFTP.Helpers.Parsers.FtpIBMParser.ParseDateTime(FluentFTP.FtpClient,System.String)')
- [FtpIpVersion](#T-FluentFTP-FtpIpVersion 'FluentFTP.FtpIpVersion')
  - [ANY](#F-FluentFTP-FtpIpVersion-ANY 'FluentFTP.FtpIpVersion.ANY')
  - [IPv4](#F-FluentFTP-FtpIpVersion-IPv4 'FluentFTP.FtpIpVersion.IPv4')
  - [IPv6](#F-FluentFTP-FtpIpVersion-IPv6 'FluentFTP.FtpIpVersion.IPv6')
- [FtpListItem](#T-FluentFTP-FtpListItem 'FluentFTP.FtpListItem')
  - [#ctor()](#M-FluentFTP-FtpListItem-#ctor 'FluentFTP.FtpListItem.#ctor')
  - [#ctor()](#M-FluentFTP-FtpListItem-#ctor-System-String,System-String,System-Int64,System-Boolean,System-DateTime@- 'FluentFTP.FtpListItem.#ctor(System.String,System.String,System.Int64,System.Boolean,System.DateTime@)')
  - [Chmod](#F-FluentFTP-FtpListItem-Chmod 'FluentFTP.FtpListItem.Chmod')
  - [Created](#F-FluentFTP-FtpListItem-Created 'FluentFTP.FtpListItem.Created')
  - [FullName](#F-FluentFTP-FtpListItem-FullName 'FluentFTP.FtpListItem.FullName')
  - [GroupPermissions](#F-FluentFTP-FtpListItem-GroupPermissions 'FluentFTP.FtpListItem.GroupPermissions')
  - [Input](#F-FluentFTP-FtpListItem-Input 'FluentFTP.FtpListItem.Input')
  - [LinkCount](#F-FluentFTP-FtpListItem-LinkCount 'FluentFTP.FtpListItem.LinkCount')
  - [LinkObject](#F-FluentFTP-FtpListItem-LinkObject 'FluentFTP.FtpListItem.LinkObject')
  - [LinkTarget](#F-FluentFTP-FtpListItem-LinkTarget 'FluentFTP.FtpListItem.LinkTarget')
  - [Modified](#F-FluentFTP-FtpListItem-Modified 'FluentFTP.FtpListItem.Modified')
  - [OthersPermissions](#F-FluentFTP-FtpListItem-OthersPermissions 'FluentFTP.FtpListItem.OthersPermissions')
  - [OwnerPermissions](#F-FluentFTP-FtpListItem-OwnerPermissions 'FluentFTP.FtpListItem.OwnerPermissions')
  - [RawGroup](#F-FluentFTP-FtpListItem-RawGroup 'FluentFTP.FtpListItem.RawGroup')
  - [RawOwner](#F-FluentFTP-FtpListItem-RawOwner 'FluentFTP.FtpListItem.RawOwner')
  - [RawPermissions](#F-FluentFTP-FtpListItem-RawPermissions 'FluentFTP.FtpListItem.RawPermissions')
  - [Size](#F-FluentFTP-FtpListItem-Size 'FluentFTP.FtpListItem.Size')
  - [SpecialPermissions](#F-FluentFTP-FtpListItem-SpecialPermissions 'FluentFTP.FtpListItem.SpecialPermissions')
  - [SubType](#F-FluentFTP-FtpListItem-SubType 'FluentFTP.FtpListItem.SubType')
  - [Type](#F-FluentFTP-FtpListItem-Type 'FluentFTP.FtpListItem.Type')
  - [Name](#P-FluentFTP-FtpListItem-Name 'FluentFTP.FtpListItem.Name')
  - [ToString()](#M-FluentFTP-FtpListItem-ToString 'FluentFTP.FtpListItem.ToString')
- [FtpListOption](#T-FluentFTP-FtpListOption 'FluentFTP.FtpListOption')
  - [AllFiles](#F-FluentFTP-FtpListOption-AllFiles 'FluentFTP.FtpListOption.AllFiles')
  - [Auto](#F-FluentFTP-FtpListOption-Auto 'FluentFTP.FtpListOption.Auto')
  - [DerefLinks](#F-FluentFTP-FtpListOption-DerefLinks 'FluentFTP.FtpListOption.DerefLinks')
  - [ForceList](#F-FluentFTP-FtpListOption-ForceList 'FluentFTP.FtpListOption.ForceList')
  - [ForceNameList](#F-FluentFTP-FtpListOption-ForceNameList 'FluentFTP.FtpListOption.ForceNameList')
  - [IncludeSelfAndParent](#F-FluentFTP-FtpListOption-IncludeSelfAndParent 'FluentFTP.FtpListOption.IncludeSelfAndParent')
  - [Modify](#F-FluentFTP-FtpListOption-Modify 'FluentFTP.FtpListOption.Modify')
  - [NameList](#F-FluentFTP-FtpListOption-NameList 'FluentFTP.FtpListOption.NameList')
  - [NoPath](#F-FluentFTP-FtpListOption-NoPath 'FluentFTP.FtpListOption.NoPath')
  - [Recursive](#F-FluentFTP-FtpListOption-Recursive 'FluentFTP.FtpListOption.Recursive')
  - [Size](#F-FluentFTP-FtpListOption-Size 'FluentFTP.FtpListOption.Size')
  - [SizeModify](#F-FluentFTP-FtpListOption-SizeModify 'FluentFTP.FtpListOption.SizeModify')
  - [UseLS](#F-FluentFTP-FtpListOption-UseLS 'FluentFTP.FtpListOption.UseLS')
  - [UseStat](#F-FluentFTP-FtpListOption-UseStat 'FluentFTP.FtpListOption.UseStat')
- [FtpListParseException](#T-FluentFTP-Exceptions-FtpListParseException 'FluentFTP.Exceptions.FtpListParseException')
  - [#ctor()](#M-FluentFTP-Exceptions-FtpListParseException-#ctor 'FluentFTP.Exceptions.FtpListParseException.#ctor')
- [FtpListParser](#T-FluentFTP-FtpListParser 'FluentFTP.FtpListParser')
  - [#ctor(client)](#M-FluentFTP-FtpListParser-#ctor-FluentFTP-FtpClient- 'FluentFTP.FtpListParser.#ctor(FluentFTP.FtpClient)')
  - [CurrentParser](#F-FluentFTP-FtpListParser-CurrentParser 'FluentFTP.FtpListParser.CurrentParser')
  - [DetectedParser](#F-FluentFTP-FtpListParser-DetectedParser 'FluentFTP.FtpListParser.DetectedParser')
  - [HasTimeOffset](#F-FluentFTP-FtpListParser-HasTimeOffset 'FluentFTP.FtpListParser.HasTimeOffset')
  - [ParserConfirmed](#F-FluentFTP-FtpListParser-ParserConfirmed 'FluentFTP.FtpListParser.ParserConfirmed')
  - [TimeOffset](#F-FluentFTP-FtpListParser-TimeOffset 'FluentFTP.FtpListParser.TimeOffset')
  - [VMSNameHasVersion](#F-FluentFTP-FtpListParser-VMSNameHasVersion 'FluentFTP.FtpListParser.VMSNameHasVersion')
  - [client](#F-FluentFTP-FtpListParser-client 'FluentFTP.FtpListParser.client')
  - [m_parserLock](#F-FluentFTP-FtpListParser-m_parserLock 'FluentFTP.FtpListParser.m_parserLock')
  - [Parsers](#P-FluentFTP-FtpListParser-Parsers 'FluentFTP.FtpListParser.Parsers')
  - [AddParser(parser)](#M-FluentFTP-FtpListParser-AddParser-FluentFTP-FtpListParser-Parser- 'FluentFTP.FtpListParser.AddParser(FluentFTP.FtpListParser.Parser)')
  - [ClearParsers()](#M-FluentFTP-FtpListParser-ClearParsers 'FluentFTP.FtpListParser.ClearParsers')
  - [Init()](#M-FluentFTP-FtpListParser-Init-FluentFTP-FtpOperatingSystem,FluentFTP-FtpParser- 'FluentFTP.FtpListParser.Init(FluentFTP.FtpOperatingSystem,FluentFTP.FtpParser)')
  - [InitParsers()](#M-FluentFTP-FtpListParser-InitParsers 'FluentFTP.FtpListParser.InitParsers')
  - [IsParserValid()](#M-FluentFTP-FtpListParser-IsParserValid-FluentFTP-FtpParser,System-String[]- 'FluentFTP.FtpListParser.IsParserValid(FluentFTP.FtpParser,System.String[])')
  - [ParseLegacy(path,buf,capabilities)](#M-FluentFTP-FtpListParser-ParseLegacy-System-String,System-String,System-Collections-Generic-List{FluentFTP-FtpCapability},FluentFTP-FtpClient- 'FluentFTP.FtpListParser.ParseLegacy(System.String,System.String,System.Collections.Generic.List{FluentFTP.FtpCapability},FluentFTP.FtpClient)')
  - [ParseSingleLine()](#M-FluentFTP-FtpListParser-ParseSingleLine-System-String,System-String,System-Collections-Generic-List{FluentFTP-FtpCapability},System-Boolean- 'FluentFTP.FtpListParser.ParseSingleLine(System.String,System.String,System.Collections.Generic.List{FluentFTP.FtpCapability},System.Boolean)')
  - [RemoveParser(parser)](#M-FluentFTP-FtpListParser-RemoveParser-FluentFTP-FtpListParser-Parser- 'FluentFTP.FtpListParser.RemoveParser(FluentFTP.FtpListParser.Parser)')
  - [ValidateParser()](#M-FluentFTP-FtpListParser-ValidateParser-System-String[]- 'FluentFTP.FtpListParser.ValidateParser(System.String[])')
- [FtpLocalExists](#T-FluentFTP-FtpLocalExists 'FluentFTP.FtpLocalExists')
  - [Append](#F-FluentFTP-FtpLocalExists-Append 'FluentFTP.FtpLocalExists.Append')
  - [Overwrite](#F-FluentFTP-FtpLocalExists-Overwrite 'FluentFTP.FtpLocalExists.Overwrite')
  - [Skip](#F-FluentFTP-FtpLocalExists-Skip 'FluentFTP.FtpLocalExists.Skip')
- [FtpMachineListParser](#T-FluentFTP-Helpers-Parsers-FtpMachineListParser 'FluentFTP.Helpers.Parsers.FtpMachineListParser')
  - [Parse(record,capabilities,client)](#M-FluentFTP-Helpers-Parsers-FtpMachineListParser-Parse-System-String,System-Collections-Generic-List{FluentFTP-FtpCapability},FluentFTP-FtpClient- 'FluentFTP.Helpers.Parsers.FtpMachineListParser.Parse(System.String,System.Collections.Generic.List{FluentFTP.FtpCapability},FluentFTP.FtpClient)')
  - [ParseDateTime()](#M-FluentFTP-Helpers-Parsers-FtpMachineListParser-ParseDateTime-System-String,FluentFTP-FtpListItem,FluentFTP-FtpClient- 'FluentFTP.Helpers.Parsers.FtpMachineListParser.ParseDateTime(System.String,FluentFTP.FtpListItem,FluentFTP.FtpClient)')
  - [ParseFileSize()](#M-FluentFTP-Helpers-Parsers-FtpMachineListParser-ParseFileSize-System-String,FluentFTP-FtpListItem- 'FluentFTP.Helpers.Parsers.FtpMachineListParser.ParseFileSize(System.String,FluentFTP.FtpListItem)')
  - [ParsePermissions()](#M-FluentFTP-Helpers-Parsers-FtpMachineListParser-ParsePermissions-System-String,FluentFTP-FtpListItem- 'FluentFTP.Helpers.Parsers.FtpMachineListParser.ParsePermissions(System.String,FluentFTP.FtpListItem)')
- [FtpMissingSocketException](#T-FluentFTP-Exceptions-FtpMissingSocketException 'FluentFTP.Exceptions.FtpMissingSocketException')
  - [#ctor(innerException)](#M-FluentFTP-Exceptions-FtpMissingSocketException-#ctor-System-Exception- 'FluentFTP.Exceptions.FtpMissingSocketException.#ctor(System.Exception)')
- [FtpNonStopParser](#T-FluentFTP-Helpers-Parsers-FtpNonStopParser 'FluentFTP.Helpers.Parsers.FtpNonStopParser')
  - [IsValid()](#M-FluentFTP-Helpers-Parsers-FtpNonStopParser-IsValid-FluentFTP-FtpClient,System-String[]- 'FluentFTP.Helpers.Parsers.FtpNonStopParser.IsValid(FluentFTP.FtpClient,System.String[])')
  - [Parse(client,record)](#M-FluentFTP-Helpers-Parsers-FtpNonStopParser-Parse-FluentFTP-FtpClient,System-String- 'FluentFTP.Helpers.Parsers.FtpNonStopParser.Parse(FluentFTP.FtpClient,System.String)')
  - [ParseDateTime()](#M-FluentFTP-Helpers-Parsers-FtpNonStopParser-ParseDateTime-FluentFTP-FtpClient,System-String- 'FluentFTP.Helpers.Parsers.FtpNonStopParser.ParseDateTime(FluentFTP.FtpClient,System.String)')
  - [ParseDirAndFileSize()](#M-FluentFTP-Helpers-Parsers-FtpNonStopParser-ParseDirAndFileSize-FluentFTP-FtpClient,System-String[],System-Boolean@,System-Int64@- 'FluentFTP.Helpers.Parsers.FtpNonStopParser.ParseDirAndFileSize(FluentFTP.FtpClient,System.String[],System.Boolean@,System.Int64@)')
- [FtpOperatingSystem](#T-FluentFTP-FtpOperatingSystem 'FluentFTP.FtpOperatingSystem')
  - [IBMOS400](#F-FluentFTP-FtpOperatingSystem-IBMOS400 'FluentFTP.FtpOperatingSystem.IBMOS400')
  - [IBMzOS](#F-FluentFTP-FtpOperatingSystem-IBMzOS 'FluentFTP.FtpOperatingSystem.IBMzOS')
  - [SunOS](#F-FluentFTP-FtpOperatingSystem-SunOS 'FluentFTP.FtpOperatingSystem.SunOS')
  - [Unix](#F-FluentFTP-FtpOperatingSystem-Unix 'FluentFTP.FtpOperatingSystem.Unix')
  - [Unknown](#F-FluentFTP-FtpOperatingSystem-Unknown 'FluentFTP.FtpOperatingSystem.Unknown')
  - [VMS](#F-FluentFTP-FtpOperatingSystem-VMS 'FluentFTP.FtpOperatingSystem.VMS')
  - [Windows](#F-FluentFTP-FtpOperatingSystem-Windows 'FluentFTP.FtpOperatingSystem.Windows')
- [FtpOperator](#T-FluentFTP-FtpOperator 'FluentFTP.FtpOperator')
  - [BetweenRange](#F-FluentFTP-FtpOperator-BetweenRange 'FluentFTP.FtpOperator.BetweenRange')
  - [Equals](#F-FluentFTP-FtpOperator-Equals 'FluentFTP.FtpOperator.Equals')
  - [LessThan](#F-FluentFTP-FtpOperator-LessThan 'FluentFTP.FtpOperator.LessThan')
  - [LessThanOrEquals](#F-FluentFTP-FtpOperator-LessThanOrEquals 'FluentFTP.FtpOperator.LessThanOrEquals')
  - [MoreThan](#F-FluentFTP-FtpOperator-MoreThan 'FluentFTP.FtpOperator.MoreThan')
  - [MoreThanOrEquals](#F-FluentFTP-FtpOperator-MoreThanOrEquals 'FluentFTP.FtpOperator.MoreThanOrEquals')
  - [NotEquals](#F-FluentFTP-FtpOperator-NotEquals 'FluentFTP.FtpOperator.NotEquals')
  - [OutsideRange](#F-FluentFTP-FtpOperator-OutsideRange 'FluentFTP.FtpOperator.OutsideRange')
- [FtpParser](#T-FluentFTP-FtpParser 'FluentFTP.FtpParser')
  - [Auto](#F-FluentFTP-FtpParser-Auto 'FluentFTP.FtpParser.Auto')
  - [IBM](#F-FluentFTP-FtpParser-IBM 'FluentFTP.FtpParser.IBM')
  - [Legacy](#F-FluentFTP-FtpParser-Legacy 'FluentFTP.FtpParser.Legacy')
  - [Machine](#F-FluentFTP-FtpParser-Machine 'FluentFTP.FtpParser.Machine')
  - [NonStop](#F-FluentFTP-FtpParser-NonStop 'FluentFTP.FtpParser.NonStop')
  - [Unix](#F-FluentFTP-FtpParser-Unix 'FluentFTP.FtpParser.Unix')
  - [UnixAlt](#F-FluentFTP-FtpParser-UnixAlt 'FluentFTP.FtpParser.UnixAlt')
  - [VMS](#F-FluentFTP-FtpParser-VMS 'FluentFTP.FtpParser.VMS')
  - [Windows](#F-FluentFTP-FtpParser-Windows 'FluentFTP.FtpParser.Windows')
- [FtpPermission](#T-FluentFTP-FtpPermission 'FluentFTP.FtpPermission')
  - [Execute](#F-FluentFTP-FtpPermission-Execute 'FluentFTP.FtpPermission.Execute')
  - [None](#F-FluentFTP-FtpPermission-None 'FluentFTP.FtpPermission.None')
  - [Read](#F-FluentFTP-FtpPermission-Read 'FluentFTP.FtpPermission.Read')
  - [Write](#F-FluentFTP-FtpPermission-Write 'FluentFTP.FtpPermission.Write')
- [FtpProfile](#T-FluentFTP-FtpProfile 'FluentFTP.FtpProfile')
  - [Credentials](#F-FluentFTP-FtpProfile-Credentials 'FluentFTP.FtpProfile.Credentials')
  - [DataConnection](#F-FluentFTP-FtpProfile-DataConnection 'FluentFTP.FtpProfile.DataConnection')
  - [Encoding](#F-FluentFTP-FtpProfile-Encoding 'FluentFTP.FtpProfile.Encoding')
  - [Encryption](#F-FluentFTP-FtpProfile-Encryption 'FluentFTP.FtpProfile.Encryption')
  - [Host](#F-FluentFTP-FtpProfile-Host 'FluentFTP.FtpProfile.Host')
  - [Protocols](#F-FluentFTP-FtpProfile-Protocols 'FluentFTP.FtpProfile.Protocols')
  - [ToCode()](#M-FluentFTP-FtpProfile-ToCode 'FluentFTP.FtpProfile.ToCode')
- [FtpProgress](#T-FluentFTP-FtpProgress 'FluentFTP.FtpProgress')
  - [#ctor()](#M-FluentFTP-FtpProgress-#ctor-System-Double,System-Double,System-TimeSpan- 'FluentFTP.FtpProgress.#ctor(System.Double,System.Double,System.TimeSpan)')
  - [ETA](#P-FluentFTP-FtpProgress-ETA 'FluentFTP.FtpProgress.ETA')
  - [FileCount](#P-FluentFTP-FtpProgress-FileCount 'FluentFTP.FtpProgress.FileCount')
  - [FileIndex](#P-FluentFTP-FtpProgress-FileIndex 'FluentFTP.FtpProgress.FileIndex')
  - [LocalPath](#P-FluentFTP-FtpProgress-LocalPath 'FluentFTP.FtpProgress.LocalPath')
  - [Progress](#P-FluentFTP-FtpProgress-Progress 'FluentFTP.FtpProgress.Progress')
  - [RemotePath](#P-FluentFTP-FtpProgress-RemotePath 'FluentFTP.FtpProgress.RemotePath')
  - [TransferSpeed](#P-FluentFTP-FtpProgress-TransferSpeed 'FluentFTP.FtpProgress.TransferSpeed')
  - [TransferSpeedToString()](#M-FluentFTP-FtpProgress-TransferSpeedToString 'FluentFTP.FtpProgress.TransferSpeedToString')
- [FtpRemoteExists](#T-FluentFTP-FtpRemoteExists 'FluentFTP.FtpRemoteExists')
  - [Append](#F-FluentFTP-FtpRemoteExists-Append 'FluentFTP.FtpRemoteExists.Append')
  - [AppendNoCheck](#F-FluentFTP-FtpRemoteExists-AppendNoCheck 'FluentFTP.FtpRemoteExists.AppendNoCheck')
  - [NoCheck](#F-FluentFTP-FtpRemoteExists-NoCheck 'FluentFTP.FtpRemoteExists.NoCheck')
  - [Overwrite](#F-FluentFTP-FtpRemoteExists-Overwrite 'FluentFTP.FtpRemoteExists.Overwrite')
  - [Skip](#F-FluentFTP-FtpRemoteExists-Skip 'FluentFTP.FtpRemoteExists.Skip')
- [FtpReply](#T-FluentFTP-FtpReply 'FluentFTP.FtpReply')
  - [Code](#P-FluentFTP-FtpReply-Code 'FluentFTP.FtpReply.Code')
  - [ErrorMessage](#P-FluentFTP-FtpReply-ErrorMessage 'FluentFTP.FtpReply.ErrorMessage')
  - [InfoMessages](#P-FluentFTP-FtpReply-InfoMessages 'FluentFTP.FtpReply.InfoMessages')
  - [Message](#P-FluentFTP-FtpReply-Message 'FluentFTP.FtpReply.Message')
  - [Success](#P-FluentFTP-FtpReply-Success 'FluentFTP.FtpReply.Success')
  - [Type](#P-FluentFTP-FtpReply-Type 'FluentFTP.FtpReply.Type')
- [FtpResponseType](#T-FluentFTP-FtpResponseType 'FluentFTP.FtpResponseType')
  - [None](#F-FluentFTP-FtpResponseType-None 'FluentFTP.FtpResponseType.None')
  - [PermanentNegativeCompletion](#F-FluentFTP-FtpResponseType-PermanentNegativeCompletion 'FluentFTP.FtpResponseType.PermanentNegativeCompletion')
  - [PositiveCompletion](#F-FluentFTP-FtpResponseType-PositiveCompletion 'FluentFTP.FtpResponseType.PositiveCompletion')
  - [PositiveIntermediate](#F-FluentFTP-FtpResponseType-PositiveIntermediate 'FluentFTP.FtpResponseType.PositiveIntermediate')
  - [PositivePreliminary](#F-FluentFTP-FtpResponseType-PositivePreliminary 'FluentFTP.FtpResponseType.PositivePreliminary')
  - [TransientNegativeCompletion](#F-FluentFTP-FtpResponseType-TransientNegativeCompletion 'FluentFTP.FtpResponseType.TransientNegativeCompletion')
- [FtpResult](#T-FluentFTP-FtpResult 'FluentFTP.FtpResult')
  - [Exception](#F-FluentFTP-FtpResult-Exception 'FluentFTP.FtpResult.Exception')
  - [IsDownload](#F-FluentFTP-FtpResult-IsDownload 'FluentFTP.FtpResult.IsDownload')
  - [IsFailed](#F-FluentFTP-FtpResult-IsFailed 'FluentFTP.FtpResult.IsFailed')
  - [IsSkipped](#F-FluentFTP-FtpResult-IsSkipped 'FluentFTP.FtpResult.IsSkipped')
  - [IsSkippedByRule](#F-FluentFTP-FtpResult-IsSkippedByRule 'FluentFTP.FtpResult.IsSkippedByRule')
  - [IsSuccess](#F-FluentFTP-FtpResult-IsSuccess 'FluentFTP.FtpResult.IsSuccess')
  - [Name](#F-FluentFTP-FtpResult-Name 'FluentFTP.FtpResult.Name')
  - [Size](#F-FluentFTP-FtpResult-Size 'FluentFTP.FtpResult.Size')
  - [Type](#F-FluentFTP-FtpResult-Type 'FluentFTP.FtpResult.Type')
  - [LocalPath](#P-FluentFTP-FtpResult-LocalPath 'FluentFTP.FtpResult.LocalPath')
  - [RemotePath](#P-FluentFTP-FtpResult-RemotePath 'FluentFTP.FtpResult.RemotePath')
  - [ToListItem()](#M-FluentFTP-FtpResult-ToListItem-System-Boolean- 'FluentFTP.FtpResult.ToListItem(System.Boolean)')
- [FtpRule](#T-FluentFTP-Rules-FtpRule 'FluentFTP.Rules.FtpRule')
  - [IsAllAllowed()](#M-FluentFTP-Rules-FtpRule-IsAllAllowed-System-Collections-Generic-List{FluentFTP-Rules-FtpRule},FluentFTP-FtpListItem- 'FluentFTP.Rules.FtpRule.IsAllAllowed(System.Collections.Generic.List{FluentFTP.Rules.FtpRule},FluentFTP.FtpListItem)')
  - [IsAllowed()](#M-FluentFTP-Rules-FtpRule-IsAllowed-FluentFTP-FtpListItem- 'FluentFTP.Rules.FtpRule.IsAllowed(FluentFTP.FtpListItem)')
- [FtpSecurityNotAvailableException](#T-FluentFTP-FtpSecurityNotAvailableException 'FluentFTP.FtpSecurityNotAvailableException')
  - [#ctor()](#M-FluentFTP-FtpSecurityNotAvailableException-#ctor 'FluentFTP.FtpSecurityNotAvailableException.#ctor')
  - [#ctor(message)](#M-FluentFTP-FtpSecurityNotAvailableException-#ctor-System-String- 'FluentFTP.FtpSecurityNotAvailableException.#ctor(System.String)')
  - [#ctor()](#M-FluentFTP-FtpSecurityNotAvailableException-#ctor-System-Runtime-Serialization-SerializationInfo,System-Runtime-Serialization-StreamingContext- 'FluentFTP.FtpSecurityNotAvailableException.#ctor(System.Runtime.Serialization.SerializationInfo,System.Runtime.Serialization.StreamingContext)')
- [FtpServer](#T-FluentFTP-FtpServer 'FluentFTP.FtpServer')
  - [BFTPd](#F-FluentFTP-FtpServer-BFTPd 'FluentFTP.FtpServer.BFTPd')
  - [Cerberus](#F-FluentFTP-FtpServer-Cerberus 'FluentFTP.FtpServer.Cerberus')
  - [CrushFTP](#F-FluentFTP-FtpServer-CrushFTP 'FluentFTP.FtpServer.CrushFTP')
  - [FTP2S3Gateway](#F-FluentFTP-FtpServer-FTP2S3Gateway 'FluentFTP.FtpServer.FTP2S3Gateway')
  - [FileZilla](#F-FluentFTP-FtpServer-FileZilla 'FluentFTP.FtpServer.FileZilla')
  - [GlobalScapeEFT](#F-FluentFTP-FtpServer-GlobalScapeEFT 'FluentFTP.FtpServer.GlobalScapeEFT')
  - [HomegateFTP](#F-FluentFTP-FtpServer-HomegateFTP 'FluentFTP.FtpServer.HomegateFTP')
  - [IBMzOSFTP](#F-FluentFTP-FtpServer-IBMzOSFTP 'FluentFTP.FtpServer.IBMzOSFTP')
  - [NonStopTandem](#F-FluentFTP-FtpServer-NonStopTandem 'FluentFTP.FtpServer.NonStopTandem')
  - [OpenVMS](#F-FluentFTP-FtpServer-OpenVMS 'FluentFTP.FtpServer.OpenVMS')
  - [ProFTPD](#F-FluentFTP-FtpServer-ProFTPD 'FluentFTP.FtpServer.ProFTPD')
  - [PureFTPd](#F-FluentFTP-FtpServer-PureFTPd 'FluentFTP.FtpServer.PureFTPd')
  - [ServU](#F-FluentFTP-FtpServer-ServU 'FluentFTP.FtpServer.ServU')
  - [SolarisFTP](#F-FluentFTP-FtpServer-SolarisFTP 'FluentFTP.FtpServer.SolarisFTP')
  - [Unknown](#F-FluentFTP-FtpServer-Unknown 'FluentFTP.FtpServer.Unknown')
  - [VsFTPd](#F-FluentFTP-FtpServer-VsFTPd 'FluentFTP.FtpServer.VsFTPd')
  - [WindowsCE](#F-FluentFTP-FtpServer-WindowsCE 'FluentFTP.FtpServer.WindowsCE')
  - [WindowsServerIIS](#F-FluentFTP-FtpServer-WindowsServerIIS 'FluentFTP.FtpServer.WindowsServerIIS')
  - [WuFTPd](#F-FluentFTP-FtpServer-WuFTPd 'FluentFTP.FtpServer.WuFTPd')
  - [XLight](#F-FluentFTP-FtpServer-XLight 'FluentFTP.FtpServer.XLight')
  - [glFTPd](#F-FluentFTP-FtpServer-glFTPd 'FluentFTP.FtpServer.glFTPd')
- [FtpServerSpecificHandler](#T-FluentFTP-Servers-FtpServerSpecificHandler 'FluentFTP.Servers.FtpServerSpecificHandler')
  - [AssumeCapabilities()](#M-FluentFTP-Servers-FtpServerSpecificHandler-AssumeCapabilities-FluentFTP-FtpClient,System-Collections-Generic-List{FluentFTP-FtpCapability},FluentFTP-FtpHashAlgorithm@- 'FluentFTP.Servers.FtpServerSpecificHandler.AssumeCapabilities(FluentFTP.FtpClient,System.Collections.Generic.List{FluentFTP.FtpCapability},FluentFTP.FtpHashAlgorithm@)')
  - [DetectFtpOSBySyst()](#M-FluentFTP-Servers-FtpServerSpecificHandler-DetectFtpOSBySyst-FluentFTP-FtpClient- 'FluentFTP.Servers.FtpServerSpecificHandler.DetectFtpOSBySyst(FluentFTP.FtpClient)')
  - [DetectFtpServer()](#M-FluentFTP-Servers-FtpServerSpecificHandler-DetectFtpServer-FluentFTP-FtpClient,FluentFTP-FtpReply- 'FluentFTP.Servers.FtpServerSpecificHandler.DetectFtpServer(FluentFTP.FtpClient,FluentFTP.FtpReply)')
  - [DetectFtpServerBySyst()](#M-FluentFTP-Servers-FtpServerSpecificHandler-DetectFtpServerBySyst-FluentFTP-FtpClient- 'FluentFTP.Servers.FtpServerSpecificHandler.DetectFtpServerBySyst(FluentFTP.FtpClient)')
  - [GetFeatures()](#M-FluentFTP-Servers-FtpServerSpecificHandler-GetFeatures-FluentFTP-FtpClient,System-Collections-Generic-List{FluentFTP-FtpCapability},FluentFTP-FtpHashAlgorithm@,System-String[]- 'FluentFTP.Servers.FtpServerSpecificHandler.GetFeatures(FluentFTP.FtpClient,System.Collections.Generic.List{FluentFTP.FtpCapability},FluentFTP.FtpHashAlgorithm@,System.String[])')
  - [IsAbsolutePath()](#M-FluentFTP-Servers-FtpServerSpecificHandler-IsAbsolutePath-FluentFTP-FtpClient,System-String- 'FluentFTP.Servers.FtpServerSpecificHandler.IsAbsolutePath(FluentFTP.FtpClient,System.String)')
  - [SupportsRecursiveList()](#M-FluentFTP-Servers-FtpServerSpecificHandler-SupportsRecursiveList-FluentFTP-FtpClient- 'FluentFTP.Servers.FtpServerSpecificHandler.SupportsRecursiveList(FluentFTP.FtpClient)')
- [FtpServerStrings](#T-FluentFTP-Servers-FtpServerStrings 'FluentFTP.Servers.FtpServerStrings')
  - [fileNotFound](#F-FluentFTP-Servers-FtpServerStrings-fileNotFound 'FluentFTP.Servers.FtpServerStrings.fileNotFound')
  - [fileSizeNotInASCII](#F-FluentFTP-Servers-FtpServerStrings-fileSizeNotInASCII 'FluentFTP.Servers.FtpServerStrings.fileSizeNotInASCII')
  - [folderExists](#F-FluentFTP-Servers-FtpServerStrings-folderExists 'FluentFTP.Servers.FtpServerStrings.folderExists')
  - [unexpectedEOF](#F-FluentFTP-Servers-FtpServerStrings-unexpectedEOF 'FluentFTP.Servers.FtpServerStrings.unexpectedEOF')
- [FtpSizeRule](#T-FluentFTP-Rules-FtpSizeRule 'FluentFTP.Rules.FtpSizeRule')
  - [#ctor(ruleOperator,x,y)](#M-FluentFTP-Rules-FtpSizeRule-#ctor-FluentFTP-FtpOperator,System-Int64,System-Int64- 'FluentFTP.Rules.FtpSizeRule.#ctor(FluentFTP.FtpOperator,System.Int64,System.Int64)')
  - [Operator](#F-FluentFTP-Rules-FtpSizeRule-Operator 'FluentFTP.Rules.FtpSizeRule.Operator')
  - [X](#F-FluentFTP-Rules-FtpSizeRule-X 'FluentFTP.Rules.FtpSizeRule.X')
  - [Y](#F-FluentFTP-Rules-FtpSizeRule-Y 'FluentFTP.Rules.FtpSizeRule.Y')
  - [IsAllowed()](#M-FluentFTP-Rules-FtpSizeRule-IsAllowed-FluentFTP-FtpListItem- 'FluentFTP.Rules.FtpSizeRule.IsAllowed(FluentFTP.FtpListItem)')
- [FtpSocketStream](#T-FluentFTP-FtpSocketStream 'FluentFTP.FtpSocketStream')
  - [m_lastActivity](#F-FluentFTP-FtpSocketStream-m_lastActivity 'FluentFTP.FtpSocketStream.m_lastActivity')
  - [BaseStream](#P-FluentFTP-FtpSocketStream-BaseStream 'FluentFTP.FtpSocketStream.BaseStream')
  - [CanRead](#P-FluentFTP-FtpSocketStream-CanRead 'FluentFTP.FtpSocketStream.CanRead')
  - [CanSeek](#P-FluentFTP-FtpSocketStream-CanSeek 'FluentFTP.FtpSocketStream.CanSeek')
  - [CanWrite](#P-FluentFTP-FtpSocketStream-CanWrite 'FluentFTP.FtpSocketStream.CanWrite')
  - [ConnectTimeout](#P-FluentFTP-FtpSocketStream-ConnectTimeout 'FluentFTP.FtpSocketStream.ConnectTimeout')
  - [IsConnected](#P-FluentFTP-FtpSocketStream-IsConnected 'FluentFTP.FtpSocketStream.IsConnected')
  - [IsEncrypted](#P-FluentFTP-FtpSocketStream-IsEncrypted 'FluentFTP.FtpSocketStream.IsEncrypted')
  - [Length](#P-FluentFTP-FtpSocketStream-Length 'FluentFTP.FtpSocketStream.Length')
  - [LocalEndPoint](#P-FluentFTP-FtpSocketStream-LocalEndPoint 'FluentFTP.FtpSocketStream.LocalEndPoint')
  - [NetworkStream](#P-FluentFTP-FtpSocketStream-NetworkStream 'FluentFTP.FtpSocketStream.NetworkStream')
  - [Position](#P-FluentFTP-FtpSocketStream-Position 'FluentFTP.FtpSocketStream.Position')
  - [ReadTimeout](#P-FluentFTP-FtpSocketStream-ReadTimeout 'FluentFTP.FtpSocketStream.ReadTimeout')
  - [RemoteEndPoint](#P-FluentFTP-FtpSocketStream-RemoteEndPoint 'FluentFTP.FtpSocketStream.RemoteEndPoint')
  - [Socket](#P-FluentFTP-FtpSocketStream-Socket 'FluentFTP.FtpSocketStream.Socket')
  - [SocketDataAvailable](#P-FluentFTP-FtpSocketStream-SocketDataAvailable 'FluentFTP.FtpSocketStream.SocketDataAvailable')
  - [SocketPollInterval](#P-FluentFTP-FtpSocketStream-SocketPollInterval 'FluentFTP.FtpSocketStream.SocketPollInterval')
  - [SslStream](#P-FluentFTP-FtpSocketStream-SslStream 'FluentFTP.FtpSocketStream.SslStream')
  - [Accept()](#M-FluentFTP-FtpSocketStream-Accept 'FluentFTP.FtpSocketStream.Accept')
  - [AcceptAsync()](#M-FluentFTP-FtpSocketStream-AcceptAsync 'FluentFTP.FtpSocketStream.AcceptAsync')
  - [ActivateEncryption(targethost)](#M-FluentFTP-FtpSocketStream-ActivateEncryption-System-String- 'FluentFTP.FtpSocketStream.ActivateEncryption(System.String)')
  - [ActivateEncryption(targethost,clientCerts)](#M-FluentFTP-FtpSocketStream-ActivateEncryption-System-String,System-Security-Cryptography-X509Certificates-X509CertificateCollection- 'FluentFTP.FtpSocketStream.ActivateEncryption(System.String,System.Security.Cryptography.X509Certificates.X509CertificateCollection)')
  - [ActivateEncryption(targethost,clientCerts,sslProtocols)](#M-FluentFTP-FtpSocketStream-ActivateEncryption-System-String,System-Security-Cryptography-X509Certificates-X509CertificateCollection,System-Security-Authentication-SslProtocols- 'FluentFTP.FtpSocketStream.ActivateEncryption(System.String,System.Security.Cryptography.X509Certificates.X509CertificateCollection,System.Security.Authentication.SslProtocols)')
  - [ActivateEncryptionAsync(targethost)](#M-FluentFTP-FtpSocketStream-ActivateEncryptionAsync-System-String- 'FluentFTP.FtpSocketStream.ActivateEncryptionAsync(System.String)')
  - [ActivateEncryptionAsync(targethost,clientCerts)](#M-FluentFTP-FtpSocketStream-ActivateEncryptionAsync-System-String,System-Security-Cryptography-X509Certificates-X509CertificateCollection- 'FluentFTP.FtpSocketStream.ActivateEncryptionAsync(System.String,System.Security.Cryptography.X509Certificates.X509CertificateCollection)')
  - [ActivateEncryptionAsync(targethost,clientCerts,sslProtocols)](#M-FluentFTP-FtpSocketStream-ActivateEncryptionAsync-System-String,System-Security-Cryptography-X509Certificates-X509CertificateCollection,System-Security-Authentication-SslProtocols- 'FluentFTP.FtpSocketStream.ActivateEncryptionAsync(System.String,System.Security.Cryptography.X509Certificates.X509CertificateCollection,System.Security.Authentication.SslProtocols)')
  - [BeginAccept(callback,state)](#M-FluentFTP-FtpSocketStream-BeginAccept-System-AsyncCallback,System-Object- 'FluentFTP.FtpSocketStream.BeginAccept(System.AsyncCallback,System.Object)')
  - [Connect(host,port,ipVersions)](#M-FluentFTP-FtpSocketStream-Connect-System-String,System-Int32,FluentFTP-FtpIpVersion- 'FluentFTP.FtpSocketStream.Connect(System.String,System.Int32,FluentFTP.FtpIpVersion)')
  - [ConnectAsync(host,port,ipVersions,token)](#M-FluentFTP-FtpSocketStream-ConnectAsync-System-String,System-Int32,FluentFTP-FtpIpVersion,System-Threading-CancellationToken- 'FluentFTP.FtpSocketStream.ConnectAsync(System.String,System.Int32,FluentFTP.FtpIpVersion,System.Threading.CancellationToken)')
  - [CreateBufferStream()](#M-FluentFTP-FtpSocketStream-CreateBufferStream 'FluentFTP.FtpSocketStream.CreateBufferStream')
  - [DeactivateEncryption()](#M-FluentFTP-FtpSocketStream-DeactivateEncryption 'FluentFTP.FtpSocketStream.DeactivateEncryption')
  - [Dispose()](#M-FluentFTP-FtpSocketStream-Dispose-System-Boolean- 'FluentFTP.FtpSocketStream.Dispose(System.Boolean)')
  - [EndAccept(ar)](#M-FluentFTP-FtpSocketStream-EndAccept-System-IAsyncResult- 'FluentFTP.FtpSocketStream.EndAccept(System.IAsyncResult)')
  - [Flush()](#M-FluentFTP-FtpSocketStream-Flush 'FluentFTP.FtpSocketStream.Flush')
  - [FlushAsync(token)](#M-FluentFTP-FtpSocketStream-FlushAsync-System-Threading-CancellationToken- 'FluentFTP.FtpSocketStream.FlushAsync(System.Threading.CancellationToken)')
  - [GetBufferStream()](#M-FluentFTP-FtpSocketStream-GetBufferStream 'FluentFTP.FtpSocketStream.GetBufferStream')
  - [Listen(address,port)](#M-FluentFTP-FtpSocketStream-Listen-System-Net-IPAddress,System-Int32- 'FluentFTP.FtpSocketStream.Listen(System.Net.IPAddress,System.Int32)')
  - [OnValidateCertificate(certificate,chain,errors)](#M-FluentFTP-FtpSocketStream-OnValidateCertificate-System-Security-Cryptography-X509Certificates-X509Certificate,System-Security-Cryptography-X509Certificates-X509Chain,System-Net-Security-SslPolicyErrors- 'FluentFTP.FtpSocketStream.OnValidateCertificate(System.Security.Cryptography.X509Certificates.X509Certificate,System.Security.Cryptography.X509Certificates.X509Chain,System.Net.Security.SslPolicyErrors)')
  - [RawSocketRead(buffer)](#M-FluentFTP-FtpSocketStream-RawSocketRead-System-Byte[]- 'FluentFTP.FtpSocketStream.RawSocketRead(System.Byte[])')
  - [RawSocketReadAsync(buffer,token)](#M-FluentFTP-FtpSocketStream-RawSocketReadAsync-System-Byte[],System-Threading-CancellationToken- 'FluentFTP.FtpSocketStream.RawSocketReadAsync(System.Byte[],System.Threading.CancellationToken)')
  - [Read(buffer,offset,count)](#M-FluentFTP-FtpSocketStream-Read-System-Byte[],System-Int32,System-Int32- 'FluentFTP.FtpSocketStream.Read(System.Byte[],System.Int32,System.Int32)')
  - [ReadAllLines(encoding,bufferSize)](#M-FluentFTP-FtpSocketStream-ReadAllLines-System-Text-Encoding,System-Int32- 'FluentFTP.FtpSocketStream.ReadAllLines(System.Text.Encoding,System.Int32)')
  - [ReadAllLinesAsync(encoding,bufferSize)](#M-FluentFTP-FtpSocketStream-ReadAllLinesAsync-System-Text-Encoding,System-Int32,System-Threading-CancellationToken- 'FluentFTP.FtpSocketStream.ReadAllLinesAsync(System.Text.Encoding,System.Int32,System.Threading.CancellationToken)')
  - [ReadAsync(buffer,offset,count,token)](#M-FluentFTP-FtpSocketStream-ReadAsync-System-Byte[],System-Int32,System-Int32,System-Threading-CancellationToken- 'FluentFTP.FtpSocketStream.ReadAsync(System.Byte[],System.Int32,System.Int32,System.Threading.CancellationToken)')
  - [ReadLine(encoding)](#M-FluentFTP-FtpSocketStream-ReadLine-System-Text-Encoding- 'FluentFTP.FtpSocketStream.ReadLine(System.Text.Encoding)')
  - [ReadLineAsync(encoding,token)](#M-FluentFTP-FtpSocketStream-ReadLineAsync-System-Text-Encoding,System-Threading-CancellationToken- 'FluentFTP.FtpSocketStream.ReadLineAsync(System.Text.Encoding,System.Threading.CancellationToken)')
  - [Seek(offset,origin)](#M-FluentFTP-FtpSocketStream-Seek-System-Int64,System-IO-SeekOrigin- 'FluentFTP.FtpSocketStream.Seek(System.Int64,System.IO.SeekOrigin)')
  - [SetLength(value)](#M-FluentFTP-FtpSocketStream-SetLength-System-Int64- 'FluentFTP.FtpSocketStream.SetLength(System.Int64)')
  - [SetSocketOption(level,name,value)](#M-FluentFTP-FtpSocketStream-SetSocketOption-System-Net-Sockets-SocketOptionLevel,System-Net-Sockets-SocketOptionName,System-Boolean- 'FluentFTP.FtpSocketStream.SetSocketOption(System.Net.Sockets.SocketOptionLevel,System.Net.Sockets.SocketOptionName,System.Boolean)')
  - [Write(buffer,offset,count)](#M-FluentFTP-FtpSocketStream-Write-System-Byte[],System-Int32,System-Int32- 'FluentFTP.FtpSocketStream.Write(System.Byte[],System.Int32,System.Int32)')
  - [WriteAsync(buffer,offset,count,token)](#M-FluentFTP-FtpSocketStream-WriteAsync-System-Byte[],System-Int32,System-Int32,System-Threading-CancellationToken- 'FluentFTP.FtpSocketStream.WriteAsync(System.Byte[],System.Int32,System.Int32,System.Threading.CancellationToken)')
  - [WriteLine(encoding,buf)](#M-FluentFTP-FtpSocketStream-WriteLine-System-Text-Encoding,System-String- 'FluentFTP.FtpSocketStream.WriteLine(System.Text.Encoding,System.String)')
  - [WriteLineAsync(encoding,buf,token)](#M-FluentFTP-FtpSocketStream-WriteLineAsync-System-Text-Encoding,System-String,System-Threading-CancellationToken- 'FluentFTP.FtpSocketStream.WriteLineAsync(System.Text.Encoding,System.String,System.Threading.CancellationToken)')
- [FtpSocketStreamSslValidation](#T-FluentFTP-FtpSocketStreamSslValidation 'FluentFTP.FtpSocketStreamSslValidation')
- [FtpSpecialPermissions](#T-FluentFTP-FtpSpecialPermissions 'FluentFTP.FtpSpecialPermissions')
  - [None](#F-FluentFTP-FtpSpecialPermissions-None 'FluentFTP.FtpSpecialPermissions.None')
  - [SetGroupID](#F-FluentFTP-FtpSpecialPermissions-SetGroupID 'FluentFTP.FtpSpecialPermissions.SetGroupID')
  - [SetUserID](#F-FluentFTP-FtpSpecialPermissions-SetUserID 'FluentFTP.FtpSpecialPermissions.SetUserID')
  - [Sticky](#F-FluentFTP-FtpSpecialPermissions-Sticky 'FluentFTP.FtpSpecialPermissions.Sticky')
- [FtpSslStream](#T-FluentFTP-FtpSslStream 'FluentFTP.FtpSslStream')
- [FtpSslValidation](#T-FluentFTP-FtpSslValidation 'FluentFTP.FtpSslValidation')
- [FtpSslValidationEventArgs](#T-FluentFTP-FtpSslValidationEventArgs 'FluentFTP.FtpSslValidationEventArgs')
  - [Accept](#P-FluentFTP-FtpSslValidationEventArgs-Accept 'FluentFTP.FtpSslValidationEventArgs.Accept')
  - [Certificate](#P-FluentFTP-FtpSslValidationEventArgs-Certificate 'FluentFTP.FtpSslValidationEventArgs.Certificate')
  - [Chain](#P-FluentFTP-FtpSslValidationEventArgs-Chain 'FluentFTP.FtpSslValidationEventArgs.Chain')
  - [PolicyErrors](#P-FluentFTP-FtpSslValidationEventArgs-PolicyErrors 'FluentFTP.FtpSslValidationEventArgs.PolicyErrors')
- [FtpTrace](#T-FluentFTP-FtpTrace 'FluentFTP.FtpTrace')
  - [EnableTracing](#P-FluentFTP-FtpTrace-EnableTracing 'FluentFTP.FtpTrace.EnableTracing')
  - [FlushOnWrite](#P-FluentFTP-FtpTrace-FlushOnWrite 'FluentFTP.FtpTrace.FlushOnWrite')
  - [LogFunctions](#P-FluentFTP-FtpTrace-LogFunctions 'FluentFTP.FtpTrace.LogFunctions')
  - [LogIP](#P-FluentFTP-FtpTrace-LogIP 'FluentFTP.FtpTrace.LogIP')
  - [LogPassword](#P-FluentFTP-FtpTrace-LogPassword 'FluentFTP.FtpTrace.LogPassword')
  - [LogPrefix](#P-FluentFTP-FtpTrace-LogPrefix 'FluentFTP.FtpTrace.LogPrefix')
  - [LogUserName](#P-FluentFTP-FtpTrace-LogUserName 'FluentFTP.FtpTrace.LogUserName')
  - [AddListener(listener)](#M-FluentFTP-FtpTrace-AddListener-System-Diagnostics-TraceListener- 'FluentFTP.FtpTrace.AddListener(System.Diagnostics.TraceListener)')
  - [RemoveListener(listener)](#M-FluentFTP-FtpTrace-RemoveListener-System-Diagnostics-TraceListener- 'FluentFTP.FtpTrace.RemoveListener(System.Diagnostics.TraceListener)')
  - [Write(message)](#M-FluentFTP-FtpTrace-Write-System-String- 'FluentFTP.FtpTrace.Write(System.String)')
  - [Write(eventType,message)](#M-FluentFTP-FtpTrace-Write-FluentFTP-FtpTraceLevel,System-String- 'FluentFTP.FtpTrace.Write(FluentFTP.FtpTraceLevel,System.String)')
  - [WriteFunc(function,args)](#M-FluentFTP-FtpTrace-WriteFunc-System-String,System-Object[]- 'FluentFTP.FtpTrace.WriteFunc(System.String,System.Object[])')
  - [WriteLine(message)](#M-FluentFTP-FtpTrace-WriteLine-System-Object- 'FluentFTP.FtpTrace.WriteLine(System.Object)')
  - [WriteLine(eventType,message)](#M-FluentFTP-FtpTrace-WriteLine-FluentFTP-FtpTraceLevel,System-Object- 'FluentFTP.FtpTrace.WriteLine(FluentFTP.FtpTraceLevel,System.Object)')
- [FtpTraceLevel](#T-FluentFTP-FtpTraceLevel 'FluentFTP.FtpTraceLevel')
  - [Error](#F-FluentFTP-FtpTraceLevel-Error 'FluentFTP.FtpTraceLevel.Error')
  - [Info](#F-FluentFTP-FtpTraceLevel-Info 'FluentFTP.FtpTraceLevel.Info')
  - [Verbose](#F-FluentFTP-FtpTraceLevel-Verbose 'FluentFTP.FtpTraceLevel.Verbose')
  - [Warn](#F-FluentFTP-FtpTraceLevel-Warn 'FluentFTP.FtpTraceLevel.Warn')
- [FtpUnixParser](#T-FluentFTP-Helpers-Parsers-FtpUnixParser 'FluentFTP.Helpers.Parsers.FtpUnixParser')
  - [IsValid()](#M-FluentFTP-Helpers-Parsers-FtpUnixParser-IsValid-FluentFTP-FtpClient,System-String[]- 'FluentFTP.Helpers.Parsers.FtpUnixParser.IsValid(FluentFTP.FtpClient,System.String[])')
  - [Parse(client,record)](#M-FluentFTP-Helpers-Parsers-FtpUnixParser-Parse-FluentFTP-FtpClient,System-String- 'FluentFTP.Helpers.Parsers.FtpUnixParser.Parse(FluentFTP.FtpClient,System.String)')
  - [ParseDateTime()](#M-FluentFTP-Helpers-Parsers-FtpUnixParser-ParseDateTime-FluentFTP-FtpClient,System-String[],System-Int32@,System-Int32,System-DateTime@- 'FluentFTP.Helpers.Parsers.FtpUnixParser.ParseDateTime(FluentFTP.FtpClient,System.String[],System.Int32@,System.Int32,System.DateTime@)')
  - [ParseDateTime()](#M-FluentFTP-Helpers-Parsers-FtpUnixParser-ParseDateTime-FluentFTP-FtpClient,System-Text-StringBuilder,System-String[]- 'FluentFTP.Helpers.Parsers.FtpUnixParser.ParseDateTime(FluentFTP.FtpClient,System.Text.StringBuilder,System.String[])')
  - [ParseDayOfMonth()](#M-FluentFTP-Helpers-Parsers-FtpUnixParser-ParseDayOfMonth-System-String[],System-Int32@- 'FluentFTP.Helpers.Parsers.FtpUnixParser.ParseDayOfMonth(System.String[],System.Int32@)')
  - [ParseFileSize()](#M-FluentFTP-Helpers-Parsers-FtpUnixParser-ParseFileSize-FluentFTP-FtpClient,System-String[],System-Int32@- 'FluentFTP.Helpers.Parsers.FtpUnixParser.ParseFileSize(FluentFTP.FtpClient,System.String[],System.Int32@)')
  - [ParseLegacy(record,capabilities,client)](#M-FluentFTP-Helpers-Parsers-FtpUnixParser-ParseLegacy-System-String,System-Collections-Generic-List{FluentFTP-FtpCapability},FluentFTP-FtpClient- 'FluentFTP.Helpers.Parsers.FtpUnixParser.ParseLegacy(System.String,System.Collections.Generic.List{FluentFTP.FtpCapability},FluentFTP.FtpClient)')
  - [ParseLinkCount()](#M-FluentFTP-Helpers-Parsers-FtpUnixParser-ParseLinkCount-FluentFTP-FtpClient,System-String[],System-Int32@- 'FluentFTP.Helpers.Parsers.FtpUnixParser.ParseLinkCount(FluentFTP.FtpClient,System.String[],System.Int32@)')
  - [ParseName()](#M-FluentFTP-Helpers-Parsers-FtpUnixParser-ParseName-FluentFTP-FtpClient,System-String,System-String[],System-Boolean,System-Int32,System-Int32,System-String@,System-String@- 'FluentFTP.Helpers.Parsers.FtpUnixParser.ParseName(FluentFTP.FtpClient,System.String,System.String[],System.Boolean,System.Int32,System.Int32,System.String@,System.String@)')
  - [ParseOwnerGroup()](#M-FluentFTP-Helpers-Parsers-FtpUnixParser-ParseOwnerGroup-System-String[],System-Int32@,System-String@,System-String@- 'FluentFTP.Helpers.Parsers.FtpUnixParser.ParseOwnerGroup(System.String[],System.Int32@,System.String@,System.String@)')
  - [ParsePermissions()](#M-FluentFTP-Helpers-Parsers-FtpUnixParser-ParsePermissions-System-String[],System-Int32@,System-String@,System-Boolean@,System-Boolean@- 'FluentFTP.Helpers.Parsers.FtpUnixParser.ParsePermissions(System.String[],System.Int32@,System.String@,System.Boolean@,System.Boolean@)')
  - [ParseUnixAlt(client,record)](#M-FluentFTP-Helpers-Parsers-FtpUnixParser-ParseUnixAlt-FluentFTP-FtpClient,System-String- 'FluentFTP.Helpers.Parsers.FtpUnixParser.ParseUnixAlt(FluentFTP.FtpClient,System.String)')
  - [ParseYear()](#M-FluentFTP-Helpers-Parsers-FtpUnixParser-ParseYear-FluentFTP-FtpClient,System-Text-StringBuilder,System-String[]- 'FluentFTP.Helpers.Parsers.FtpUnixParser.ParseYear(FluentFTP.FtpClient,System.Text.StringBuilder,System.String[])')
- [FtpVMSParser](#T-FluentFTP-Helpers-Parsers-FtpVMSParser 'FluentFTP.Helpers.Parsers.FtpVMSParser')
  - [IsValid()](#M-FluentFTP-Helpers-Parsers-FtpVMSParser-IsValid-FluentFTP-FtpClient,System-String[]- 'FluentFTP.Helpers.Parsers.FtpVMSParser.IsValid(FluentFTP.FtpClient,System.String[])')
  - [Parse(client,record)](#M-FluentFTP-Helpers-Parsers-FtpVMSParser-Parse-FluentFTP-FtpClient,System-String- 'FluentFTP.Helpers.Parsers.FtpVMSParser.Parse(FluentFTP.FtpClient,System.String)')
  - [ParseDateTime()](#M-FluentFTP-Helpers-Parsers-FtpVMSParser-ParseDateTime-FluentFTP-FtpClient,System-String,System-String- 'FluentFTP.Helpers.Parsers.FtpVMSParser.ParseDateTime(FluentFTP.FtpClient,System.String,System.String)')
  - [ParseFileSize()](#M-FluentFTP-Helpers-Parsers-FtpVMSParser-ParseFileSize-System-String- 'FluentFTP.Helpers.Parsers.FtpVMSParser.ParseFileSize(System.String)')
  - [ParseGroupOwner()](#M-FluentFTP-Helpers-Parsers-FtpVMSParser-ParseGroupOwner-System-String[],System-String@,System-String@- 'FluentFTP.Helpers.Parsers.FtpVMSParser.ParseGroupOwner(System.String[],System.String@,System.String@)')
  - [ParseLegacy()](#M-FluentFTP-Helpers-Parsers-FtpVMSParser-ParseLegacy-System-String,System-Collections-Generic-List{FluentFTP-FtpCapability},FluentFTP-FtpClient- 'FluentFTP.Helpers.Parsers.FtpVMSParser.ParseLegacy(System.String,System.Collections.Generic.List{FluentFTP.FtpCapability},FluentFTP.FtpClient)')
  - [ParsePermissions()](#M-FluentFTP-Helpers-Parsers-FtpVMSParser-ParsePermissions-System-String[]- 'FluentFTP.Helpers.Parsers.FtpVMSParser.ParsePermissions(System.String[])')
- [FtpVerify](#T-FluentFTP-FtpVerify 'FluentFTP.FtpVerify')
  - [Delete](#F-FluentFTP-FtpVerify-Delete 'FluentFTP.FtpVerify.Delete')
  - [None](#F-FluentFTP-FtpVerify-None 'FluentFTP.FtpVerify.None')
  - [OnlyChecksum](#F-FluentFTP-FtpVerify-OnlyChecksum 'FluentFTP.FtpVerify.OnlyChecksum')
  - [Retry](#F-FluentFTP-FtpVerify-Retry 'FluentFTP.FtpVerify.Retry')
  - [Throw](#F-FluentFTP-FtpVerify-Throw 'FluentFTP.FtpVerify.Throw')
- [FtpWindowsParser](#T-FluentFTP-Helpers-Parsers-FtpWindowsParser 'FluentFTP.Helpers.Parsers.FtpWindowsParser')
  - [IsValid()](#M-FluentFTP-Helpers-Parsers-FtpWindowsParser-IsValid-FluentFTP-FtpClient,System-String[]- 'FluentFTP.Helpers.Parsers.FtpWindowsParser.IsValid(FluentFTP.FtpClient,System.String[])')
  - [Parse(client,record)](#M-FluentFTP-Helpers-Parsers-FtpWindowsParser-Parse-FluentFTP-FtpClient,System-String- 'FluentFTP.Helpers.Parsers.FtpWindowsParser.Parse(FluentFTP.FtpClient,System.String)')
  - [ParseDateTime()](#M-FluentFTP-Helpers-Parsers-FtpWindowsParser-ParseDateTime-FluentFTP-FtpClient,System-String- 'FluentFTP.Helpers.Parsers.FtpWindowsParser.ParseDateTime(FluentFTP.FtpClient,System.String)')
  - [ParseLegacy(record,capabilities,client)](#M-FluentFTP-Helpers-Parsers-FtpWindowsParser-ParseLegacy-System-String,System-Collections-Generic-List{FluentFTP-FtpCapability},FluentFTP-FtpClient- 'FluentFTP.Helpers.Parsers.FtpWindowsParser.ParseLegacy(System.String,System.Collections.Generic.List{FluentFTP.FtpCapability},FluentFTP.FtpClient)')
  - [ParseName()](#M-FluentFTP-Helpers-Parsers-FtpWindowsParser-ParseName-FluentFTP-FtpClient,System-String,System-String[]- 'FluentFTP.Helpers.Parsers.FtpWindowsParser.ParseName(FluentFTP.FtpClient,System.String,System.String[])')
  - [ParseTypeAndFileSize()](#M-FluentFTP-Helpers-Parsers-FtpWindowsParser-ParseTypeAndFileSize-FluentFTP-FtpClient,System-String,System-Boolean@,System-Int64@- 'FluentFTP.Helpers.Parsers.FtpWindowsParser.ParseTypeAndFileSize(FluentFTP.FtpClient,System.String,System.Boolean@,System.Int64@)')
- [FtpsBuffering](#T-FluentFTP-FtpsBuffering 'FluentFTP.FtpsBuffering')
  - [Auto](#F-FluentFTP-FtpsBuffering-Auto 'FluentFTP.FtpsBuffering.Auto')
  - [Off](#F-FluentFTP-FtpsBuffering-Off 'FluentFTP.FtpsBuffering.Off')
  - [On](#F-FluentFTP-FtpsBuffering-On 'FluentFTP.FtpsBuffering.On')
- [IFtpClient](#T-FluentFTP-IFtpClient 'FluentFTP.IFtpClient')
- [Parser](#T-FluentFTP-FtpListParser-Parser 'FluentFTP.FtpListParser.Parser')
- [ProxyInfo](#T-FluentFTP-Proxy-ProxyInfo 'FluentFTP.Proxy.ProxyInfo')
  - [Credentials](#P-FluentFTP-Proxy-ProxyInfo-Credentials 'FluentFTP.Proxy.ProxyInfo.Credentials')
  - [Host](#P-FluentFTP-Proxy-ProxyInfo-Host 'FluentFTP.Proxy.ProxyInfo.Host')
  - [Port](#P-FluentFTP-Proxy-ProxyInfo-Port 'FluentFTP.Proxy.ProxyInfo.Port')
- [SslDirectCall](#T-FluentFTP-SslDirectCall 'FluentFTP.SslDirectCall')
  - [CloseNotify(sslStream)](#M-FluentFTP-SslDirectCall-CloseNotify-System-Net-Security-SslStream- 'FluentFTP.SslDirectCall.CloseNotify(System.Net.Security.SslStream)')

<a name='T-FluentFTP-FtpAuthenticationException'></a>
## FtpAuthenticationException

Exception triggered on authentication failures

<a name='M-FluentFTP-FtpAuthenticationException-#ctor-System-String,System-String-'></a>
### #ctor(code,message)

Initializes a new instance of a FtpAuthenticationException

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| code | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Status code |
| message | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Associated message |

<a name='M-FluentFTP-FtpAuthenticationException-#ctor-FluentFTP-FtpReply-'></a>
### #ctor(reply)

Initializes a new instance of a FtpAuthenticationException

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| reply | [FluentFTP.FtpReply](#T-FluentFTP-FtpReply 'FluentFTP.FtpReply') | The FtpReply to build the exception from |

<a name='M-FluentFTP-FtpAuthenticationException-#ctor-System-Runtime-Serialization-SerializationInfo,System-Runtime-Serialization-StreamingContext-'></a>
### #ctor()

Must be implemented so every Serializer can Deserialize the Exception

<a name='T-FluentFTP-FtpCapability'></a>
## FtpCapability

Server features

<a name='F-FluentFTP-FtpCapability-AVBL'></a>
### AVBL

Support for the AVBL (get available space) server-specific command for Serv-U

<a name='F-FluentFTP-FtpCapability-CCC'></a>
### CCC

Support for the CCC (Clear Command Channel) command, which makes a secure FTP channel revert back to plain text.

<a name='F-FluentFTP-FtpCapability-CLNT'></a>
### CLNT

Support for the CLNT command

<a name='F-FluentFTP-FtpCapability-CPSV'></a>
### CPSV

Support for the CPSV command

<a name='F-FluentFTP-FtpCapability-DSIZ'></a>
### DSIZ

Support for the DSIZ (get directory size) server-specific command for Serv-U

<a name='F-FluentFTP-FtpCapability-EPSV'></a>
### EPSV

Support for the EPSV file-transfer command

<a name='F-FluentFTP-FtpCapability-HASH'></a>
### HASH

Support for the HASH command

<a name='F-FluentFTP-FtpCapability-HOST'></a>
### HOST

Support for the HOST (get host) server-specific command for Serv-U

<a name='F-FluentFTP-FtpCapability-LANG'></a>
### LANG

Support for the LANG (language negotiation) command.

<a name='F-FluentFTP-FtpCapability-MD5'></a>
### MD5

Support for the MD5 command

<a name='F-FluentFTP-FtpCapability-MDTM'></a>
### MDTM

Supports the MDTM command

<a name='F-FluentFTP-FtpCapability-MFCT'></a>
### MFCT

Server supports the MFCT command for setting the
created date of an object on the server

<a name='F-FluentFTP-FtpCapability-MFF'></a>
### MFF

Server supports the MFF command for setting certain facts
about file system objects. It typically allows you to modify
the last modification time, creation time, UNIX group/owner/mode of a file.

<a name='F-FluentFTP-FtpCapability-MFMT'></a>
### MFMT

Server supports the MFMT command for setting the
modified date of an object on the server

<a name='F-FluentFTP-FtpCapability-MLSD'></a>
### MLSD

Supports the MLST command

<a name='F-FluentFTP-FtpCapability-MODE_Z'></a>
### MODE_Z

Support for the MODE Z (compression enabled) command, which says that the server supports ZLIB compression for all transfers

<a name='F-FluentFTP-FtpCapability-NONE'></a>
### NONE

This server said it doesn't support anything!

<a name='F-FluentFTP-FtpCapability-NOOP'></a>
### NOOP

Support for the NOOP command

<a name='F-FluentFTP-FtpCapability-PRET'></a>
### PRET

PRET Command used in distributed ftp server software DrFTPD

<a name='F-FluentFTP-FtpCapability-REST'></a>
### REST

Supports download/upload stream resumes

<a name='F-FluentFTP-FtpCapability-RMDA'></a>
### RMDA

Support for the RMDA (remove directory) server-specific command for Serv-U

<a name='F-FluentFTP-FtpCapability-SITE_MKDIR'></a>
### SITE_MKDIR

Support for the SITE MKDIR (make directory) server-specific command for ProFTPd

<a name='F-FluentFTP-FtpCapability-SITE_RMDIR'></a>
### SITE_RMDIR

Support for the SITE RMDIR (remove directory) server-specific command for ProFTPd

<a name='F-FluentFTP-FtpCapability-SITE_SYMLINK'></a>
### SITE_SYMLINK

Support for the SITE SYMLINK server-specific command for ProFTPd

<a name='F-FluentFTP-FtpCapability-SITE_UTIME'></a>
### SITE_UTIME

Support for the SITE UTIME server-specific command for ProFTPd

<a name='F-FluentFTP-FtpCapability-SIZE'></a>
### SIZE

Supports the SIZE command

<a name='F-FluentFTP-FtpCapability-SSCN'></a>
### SSCN

Support for the SSCN command

<a name='F-FluentFTP-FtpCapability-STAT'></a>
### STAT

Server supports the STAT command

<a name='F-FluentFTP-FtpCapability-THMB'></a>
### THMB

Support for the THMB (get image thumbnail) server-specific command for Serv-U

<a name='F-FluentFTP-FtpCapability-UTF8'></a>
### UTF8

Supports UTF8

<a name='F-FluentFTP-FtpCapability-XCRC'></a>
### XCRC

Support for the XCRC command

<a name='F-FluentFTP-FtpCapability-XMD5'></a>
### XMD5

Support for the XMD5 command

<a name='F-FluentFTP-FtpCapability-XSHA1'></a>
### XSHA1

Support for the XSHA1 command

<a name='F-FluentFTP-FtpCapability-XSHA256'></a>
### XSHA256

Support for the XSHA256 command

<a name='F-FluentFTP-FtpCapability-XSHA512'></a>
### XSHA512

Support for the XSHA512 command

<a name='T-FluentFTP-FtpClient'></a>
## FtpClient

A connection to a single FTP server. Interacts with any FTP/FTPS server and provides a high-level and low-level API to work with files and folders.

Debugging problems with FTP is much easier when you enable logging. See the FAQ on our Github project page for more info.

<a name='M-FluentFTP-FtpClient-#ctor'></a>
### #ctor()

Creates a new instance of an FTP Client.

<a name='M-FluentFTP-FtpClient-#ctor-System-String-'></a>
### #ctor()

Creates a new instance of an FTP Client, with the given host.

<a name='M-FluentFTP-FtpClient-#ctor-System-String,System-Net-NetworkCredential-'></a>
### #ctor()

Creates a new instance of an FTP Client, with the given host and credentials.

<a name='M-FluentFTP-FtpClient-#ctor-System-String,System-Int32,System-Net-NetworkCredential-'></a>
### #ctor()

Creates a new instance of an FTP Client, with the given host, port and credentials.

<a name='M-FluentFTP-FtpClient-#ctor-System-String,System-String,System-String-'></a>
### #ctor()

Creates a new instance of an FTP Client, with the given host, username and password.

<a name='M-FluentFTP-FtpClient-#ctor-System-String,System-Int32,System-String,System-String-'></a>
### #ctor()

Creates a new instance of an FTP Client, with the given host, port, username and password.

<a name='M-FluentFTP-FtpClient-#ctor-System-Uri-'></a>
### #ctor()

Creates a new instance of an FTP Client, with the given host.

<a name='M-FluentFTP-FtpClient-#ctor-System-Uri,System-Net-NetworkCredential-'></a>
### #ctor()

Creates a new instance of an FTP Client, with the given host and credentials.

<a name='M-FluentFTP-FtpClient-#ctor-System-Uri,System-String,System-String-'></a>
### #ctor()

Creates a new instance of an FTP Client, with the given host and credentials.

<a name='M-FluentFTP-FtpClient-#ctor-System-Uri,System-Int32,System-String,System-String-'></a>
### #ctor()

Creates a new instance of an FTP Client, with the given host, port and credentials.

<a name='F-FluentFTP-FtpClient-OnLogEvent'></a>
### OnLogEvent

Add a custom listener here to get events every time a message is logged.

<a name='F-FluentFTP-FtpClient-_EPSVNotSupported'></a>
### _EPSVNotSupported

Used to improve performance of OpenPassiveDataStream.
Enhanced-passive mode is tried once, and if not supported, is not tried again.

<a name='F-FluentFTP-FtpClient-_FileSizeASCIINotSupported'></a>
### _FileSizeASCIINotSupported

Used to improve performance of GetFileSize.
SIZE command is tried, and if the server cannot send it in ASCII mode, we switch to binary each time you call GetFileSize.
However most servers will support ASCII, so we can get the file size without switching to binary, improving performance.

<a name='F-FluentFTP-FtpClient-_RecursiveListSupported'></a>
### _RecursiveListSupported

Used to improve performance of GetListing.
You can set this to true by setting the RecursiveList property.

<a name='F-FluentFTP-FtpClient-m_asyncmethods'></a>
### m_asyncmethods

A list of asynchronous methods that are in progress

<a name='F-FluentFTP-FtpClient-m_lastCommandUtc'></a>
### m_lastCommandUtc

When last command was sent (NOOP or other), for having [Noop](#M-FluentFTP-FtpClient-Noop 'FluentFTP.FtpClient.Noop')
respect the [NoopInterval](#P-FluentFTP-FtpClient-NoopInterval 'FluentFTP.FtpClient.NoopInterval').

<a name='F-FluentFTP-FtpClient-m_lock'></a>
### m_lock

Used for internally synchronizing access to this
object from multiple threads

<a name='F-FluentFTP-FtpClient-m_stream'></a>
### m_stream

Control connection socket stream

<a name='P-FluentFTP-FtpClient-ActivePorts'></a>
### ActivePorts

Ports used for Active Data Connection

<a name='P-FluentFTP-FtpClient-AddressResolver'></a>
### AddressResolver

Delegate used for resolving local address, used for active data connections
This can be used in case you're behind a router, but port forwarding is configured to forward the
ports from your router to your internal IP. In that case, we need to send the router's IP instead of our internal IP.
See example: FtpClient.GetPublicIP -> This uses Ipify api to find external IP

<a name='P-FluentFTP-FtpClient-BaseStream'></a>
### BaseStream

Gets the base stream for talking to the server via
the control connection.

<a name='P-FluentFTP-FtpClient-BulkListing'></a>
### BulkListing

If true, increases performance of GetListing by reading multiple lines
of the file listing at once. If false then GetListing will read file
listings line-by-line. If GetListing is having issues with your server,
set it to false.

The number of bytes read is based upon [BulkListingLength](#P-FluentFTP-FtpClient-BulkListingLength 'FluentFTP.FtpClient.BulkListingLength').

<a name='P-FluentFTP-FtpClient-BulkListingLength'></a>
### BulkListingLength

Bytes to read during GetListing. Only honored if [BulkListing](#P-FluentFTP-FtpClient-BulkListing 'FluentFTP.FtpClient.BulkListing') is true.

<a name='P-FluentFTP-FtpClient-Capabilities'></a>
### Capabilities

Gets the server capabilities represented by an array of capability flags

<a name='P-FluentFTP-FtpClient-CheckCapabilities'></a>
### CheckCapabilities

When this value is set to true (default) the control connection
will set which features are available by executing the FEAT command
when the connect method is called.

<a name='P-FluentFTP-FtpClient-ClientCertificates'></a>
### ClientCertificates

Client certificates to be used in SSL authentication process

<a name='P-FluentFTP-FtpClient-ConnectTimeout'></a>
### ConnectTimeout

Gets or sets the length of time in milliseconds to wait for a connection 
attempt to succeed before giving up. Default is 15000 (15 seconds).

<a name='P-FluentFTP-FtpClient-ConnectionType'></a>
### ConnectionType

Gets the connection type

<a name='P-FluentFTP-FtpClient-Credentials'></a>
### Credentials

Credentials used for authentication

<a name='P-FluentFTP-FtpClient-DataConnectionConnectTimeout'></a>
### DataConnectionConnectTimeout

Gets or sets the length of time in milliseconds for a data connection
to be established before giving up. Default is 15000 (15 seconds).

<a name='P-FluentFTP-FtpClient-DataConnectionEncryption'></a>
### DataConnectionEncryption

Indicates if data channel transfers should be encrypted. Only valid if [EncryptionMode](#P-FluentFTP-FtpClient-EncryptionMode 'FluentFTP.FtpClient.EncryptionMode')
property is not equal to [None](#F-FluentFTP-FtpEncryptionMode-None 'FluentFTP.FtpEncryptionMode.None').

<a name='P-FluentFTP-FtpClient-DataConnectionReadTimeout'></a>
### DataConnectionReadTimeout

Gets or sets the length of time in milliseconds the data channel
should wait for the server to send data. Default value is 
15000 (15 seconds).

<a name='P-FluentFTP-FtpClient-DataConnectionType'></a>
### DataConnectionType

Data connection type, default is AutoPassive which tries
a connection with EPSV first and if it fails then tries
PASV before giving up. If you know exactly which kind of
connection you need you can slightly increase performance
by defining a specific type of passive or active data
connection here.

<a name='P-FluentFTP-FtpClient-DownloadDataType'></a>
### DownloadDataType

Controls if the high-level API downloads files in Binary or ASCII mode.

<a name='P-FluentFTP-FtpClient-DownloadRateLimit'></a>
### DownloadRateLimit

Rate limit for downloads in kbytes/s. Set this to 0 for unlimited speed.
Honored by high-level API such as Upload(), Download(), UploadFile(), DownloadFile()..

<a name='P-FluentFTP-FtpClient-EnableThreadSafeDataConnections'></a>
### EnableThreadSafeDataConnections

When this value is set to true (default) the control connection
is cloned and a new connection the server is established for the
data channel operation. This is a thread safe approach to make
asynchronous operations on a single control connection transparent
to the developer.

<a name='P-FluentFTP-FtpClient-Encoding'></a>
### Encoding

Gets or sets the text encoding being used when talking with the server. The default
value is [ASCII](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Text.Encoding.ASCII 'System.Text.Encoding.ASCII') however upon connection, the client checks
for UTF8 support and if it's there this property is switched over to
[UTF8](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Text.Encoding.UTF8 'System.Text.Encoding.UTF8'). Manually setting this value overrides automatic detection
based on the FEAT list; if you change this value it's always used
regardless of what the server advertises, if anything.

<a name='P-FluentFTP-FtpClient-EncryptionMode'></a>
### EncryptionMode

Type of SSL to use, or none. Default is none. Explicit is TLS, Implicit is SSL.

<a name='P-FluentFTP-FtpClient-HashAlgorithms'></a>
### HashAlgorithms

Get the hash types supported by the server, if any. This
is a recent extension to the protocol that is not fully
standardized and is not guaranteed to work. See here for
more details:
http://tools.ietf.org/html/draft-bryan-ftpext-hash-02

<a name='P-FluentFTP-FtpClient-Host'></a>
### Host

The server to connect to

<a name='P-FluentFTP-FtpClient-InternetProtocolVersions'></a>
### InternetProtocolVersions

Flags specifying which versions of the internet protocol to
support when making a connection. All addresses returned during
name resolution are tried until a successful connection is made.
You can fine tune which versions of the internet protocol to use
by adding or removing flags here. I.e., setting this property
to FtpIpVersion.IPv4 will cause the connection process to
ignore IPv6 addresses. The default value is ANY version.

<a name='P-FluentFTP-FtpClient-IsClone'></a>
### IsClone

Gets a value indicating if this control connection is a clone. This property
is used with data streams to determine if the connection should be closed
when the stream is closed. Servers typically only allow 1 data connection
per control connection. If you try to open multiple data connections this
object will be cloned for 2 or more resulting in N new connections to the
server.

<a name='P-FluentFTP-FtpClient-IsConnected'></a>
### IsConnected

Gets a value indicating if the connection is alive

<a name='P-FluentFTP-FtpClient-IsDisposed'></a>
### IsDisposed

Gets a value indicating if this object has already been disposed.

<a name='P-FluentFTP-FtpClient-LastReply'></a>
### LastReply

Gets the last reply received from the server

<a name='P-FluentFTP-FtpClient-ListingCulture'></a>
### ListingCulture

Culture used to parse file listings

<a name='P-FluentFTP-FtpClient-ListingParser'></a>
### ListingParser

File listing parser to be used. 
Automatically calculated based on the type of the server, unless changed.

<a name='P-FluentFTP-FtpClient-Lock'></a>
### Lock

For usage by FTP proxies only

<a name='P-FluentFTP-FtpClient-MaximumDereferenceCount'></a>
### MaximumDereferenceCount

Gets or sets a value that controls the maximum depth
of recursion that [](#o-DereferenceLink 'DereferenceLink') will follow symbolic
links before giving up. You can also specify the value
to be used as one of the overloaded parameters to the
[](#o-DereferenceLink 'DereferenceLink') method. The default value is 20. Specifying
-1 here means indefinitely try to resolve a link. This is
not recommended for obvious reasons (stack overflow).

<a name='P-FluentFTP-FtpClient-NoopInterval'></a>
### NoopInterval

Gets or sets the length of time in milliseconds after last command
(NOOP or other) that a NOOP command is sent by [Noop](#M-FluentFTP-FtpClient-Noop 'FluentFTP.FtpClient.Noop').
This is called during downloading/uploading if
[EnableThreadSafeDataConnections](#P-FluentFTP-FtpClient-EnableThreadSafeDataConnections 'FluentFTP.FtpClient.EnableThreadSafeDataConnections') is false. Setting this
interval to 0 disables [Noop](#M-FluentFTP-FtpClient-Noop 'FluentFTP.FtpClient.Noop') all together.
The default value is 0 (disabled).

<a name='P-FluentFTP-FtpClient-PlainTextEncryption'></a>
### PlainTextEncryption

Indicates if the encryption should be disabled immediately after connecting using a CCC command.
This is useful when you have a FTP firewall that requires plaintext FTP, but your server mandates FTPS connections.

<a name='P-FluentFTP-FtpClient-Port'></a>
### Port

The port to connect to. If this value is set to 0 (Default) the port used
will be determined by the type of SSL used or if no SSL is to be used it 
will automatically connect to port 21.

<a name='P-FluentFTP-FtpClient-ReadTimeout'></a>
### ReadTimeout

Gets or sets the length of time wait in milliseconds for data to be
read from the underlying stream. The default value is 15000 (15 seconds).

<a name='P-FluentFTP-FtpClient-RecursiveList'></a>
### RecursiveList

Detect if your FTP server supports the recursive LIST command (LIST -R).
If you know for sure that this is supported, return true here.

<a name='P-FluentFTP-FtpClient-RetryAttempts'></a>
### RetryAttempts

Gets or sets the retry attempts allowed when a verification failure occurs during download or upload.
This value must be set to 1 or more.

<a name='P-FluentFTP-FtpClient-SendHost'></a>
### SendHost

Controls if the HOST command is sent immediately after the handshake.
Useful when you are using shared hosting and you need to inform the
FTP server which domain you want to connect to.

<a name='P-FluentFTP-FtpClient-SendHostDomain'></a>
### SendHostDomain

Controls which domain is sent with the HOST command.
If this is null, then the Host parameter of the FTP client is sent.

<a name='P-FluentFTP-FtpClient-ServerOS'></a>
### ServerOS

Gets the operating system of the FTP server that we're connected to.

<a name='P-FluentFTP-FtpClient-ServerType'></a>
### ServerType

Gets the type of the FTP server software that we're connected to.

<a name='P-FluentFTP-FtpClient-SocketKeepAlive'></a>
### SocketKeepAlive

Gets or sets a value indicating if [KeepAlive](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Net.Sockets.SocketOptionName.KeepAlive 'System.Net.Sockets.SocketOptionName.KeepAlive') should be set on 
the underlying stream's socket. If the connection is alive, the option is
adjusted in real-time. The value is stored and the KeepAlive option is set
accordingly upon any new connections. The value set here is also applied to
all future data streams. It has no affect on cloned control connections or
data connections already in progress. The default value is false.

<a name='P-FluentFTP-FtpClient-SocketPollInterval'></a>
### SocketPollInterval

Gets or sets the length of time in milliseconds
that must pass since the last socket activity
before calling [Poll](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Net.Sockets.Socket.Poll 'System.Net.Sockets.Socket.Poll(System.Int32,System.Net.Sockets.SelectMode)') 
on the socket to test for connectivity. 
Setting this interval too low will
have a negative impact on performance. Setting this
interval to 0 disables Polling all together.
The default value is 15 seconds.

<a name='P-FluentFTP-FtpClient-SslBuffering'></a>
### SslBuffering

Whether to use SSL Buffering to speed up data transfer during FTP operations

<a name='P-FluentFTP-FtpClient-SslProtocols'></a>
### SslProtocols

Encryption protocols to use. Only valid if EncryptionMode property is not equal to [None](#F-FluentFTP-FtpEncryptionMode-None 'FluentFTP.FtpEncryptionMode.None').
Default value is .NET Framework defaults from the [SslStream](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Net.Security.SslStream 'System.Net.Security.SslStream') class.

<a name='P-FluentFTP-FtpClient-StaleDataCheck'></a>
### StaleDataCheck

Gets or sets a value indicating whether a test should be performed to
see if there is stale (unrequested data) sitting on the socket. In some
cases the control connection may time out but before the server closes
the connection it might send a 4xx response that was unexpected and
can cause synchronization errors with transactions. To avoid this
problem the [](#o-Execute 'Execute') method checks to see if there is any data
available on the socket before executing a command. On Azure hosting
platforms this check can cause an exception to be thrown. In order
to work around the exception you can set this property to false
which will skip the test entirely however doing so eliminates the
best effort attempt of detecting such scenarios. See this thread
for more details about the Azure problem:
https://netftp.codeplex.com/discussions/535879

<a name='P-FluentFTP-FtpClient-SystemType'></a>
### SystemType

Gets the type of system/server that we're connected to. Typically begins with "WINDOWS" or "UNIX".

<a name='P-FluentFTP-FtpClient-TimeConversion'></a>
### TimeConversion

Controls how timestamps returned by the server are converted.
The default setting assumes that all servers return UTC.

<a name='P-FluentFTP-FtpClient-TimeOffset'></a>
### TimeOffset

Time difference between server and client, in hours.
If the server is located in New York and you are in London then the time difference is -5 hours.

<a name='P-FluentFTP-FtpClient-TransferChunkSize'></a>
### TransferChunkSize

Gets or sets the number of bytes transferred in a single chunk (a single FTP command).
Used by [](#o-UploadFile 'UploadFile')/[](#o-UploadFileAsync 'UploadFileAsync') and [](#o-DownloadFile 'DownloadFile')/[](#o-DownloadFileAsync 'DownloadFileAsync')
to transfer large files in multiple chunks.

<a name='P-FluentFTP-FtpClient-UngracefullDisconnection'></a>
### UngracefullDisconnection

Disconnect from the server without sending QUIT. This helps
work around IOExceptions caused by buggy connection resets
when closing the control connection.

<a name='P-FluentFTP-FtpClient-UploadDataType'></a>
### UploadDataType

Controls if the high-level API uploads files in Binary or ASCII mode.

<a name='P-FluentFTP-FtpClient-UploadRateLimit'></a>
### UploadRateLimit

Rate limit for uploads in kbyte/s. Set this to 0 for unlimited speed.
Honored by high-level API such as Upload(), Download(), UploadFile(), DownloadFile()..

<a name='P-FluentFTP-FtpClient-ValidateAnyCertificate'></a>
### ValidateAnyCertificate

Accept any SSL certificate received from the server and skip performing
the validation using the ValidateCertificate callback.
Useful for Powershell users.

<a name='P-FluentFTP-FtpClient-ValidateCertificateRevocation'></a>
### ValidateCertificateRevocation

Indicates if the certificate revocation list is checked during authentication.
Useful when you need to maintain the certificate chain validation,
but skip the certificate revocation check.

<a name='M-FluentFTP-FtpClient-Authenticate'></a>
### Authenticate()

Performs a login on the server. This method is overridable so
that the login procedure can be changed to support, for example,
a FTP proxy.

<a name='M-FluentFTP-FtpClient-Authenticate-System-String,System-String-'></a>
### Authenticate()

Performs a login on the server. This method is overridable so
that the login procedure can be changed to support, for example,
a FTP proxy.

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [FluentFTP.FtpAuthenticationException](#T-FluentFTP-FtpAuthenticationException 'FluentFTP.FtpAuthenticationException') | On authentication failures |

##### Remarks

To handle authentication failures without retries, catch FtpAuthenticationException.

<a name='M-FluentFTP-FtpClient-AuthenticateAsync-System-Threading-CancellationToken-'></a>
### AuthenticateAsync()

Performs a login on the server. This method is overridable so
that the login procedure can be changed to support, for example,
a FTP proxy.

<a name='M-FluentFTP-FtpClient-AuthenticateAsync-System-String,System-String,System-Threading-CancellationToken-'></a>
### AuthenticateAsync()

Performs a login on the server. This method is overridable so
that the login procedure can be changed to support, for example,
a FTP proxy.

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [FluentFTP.FtpAuthenticationException](#T-FluentFTP-FtpAuthenticationException 'FluentFTP.FtpAuthenticationException') | On authentication failures |

##### Remarks

To handle authentication failures without retries, catch FtpAuthenticationException.

<a name='M-FluentFTP-FtpClient-AutoConnect'></a>
### AutoConnect()

Automatic FTP and FTPS connection negotiation.
This method tries every possible combination of the FTP connection properties, and connects to the first successful profile.
Returns the FtpProfile if the connection succeeded, or null if it failed.

<a name='M-FluentFTP-FtpClient-AutoConnectAsync-System-Threading-CancellationToken-'></a>
### AutoConnectAsync()

Automatic FTP and FTPS connection negotiation.
This method tries every possible combination of the FTP connection properties, and connects to the first successful profile.
Returns the FtpProfile if the connection succeeded, or null if it failed.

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

<a name='M-FluentFTP-FtpClient-BeginConnect-System-AsyncCallback,System-Object-'></a>
### BeginConnect(callback,state)

Initiates a connection to the server

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | AsyncCallback method |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State object |

<a name='M-FluentFTP-FtpClient-BeginCreateDirectory-System-String,System-AsyncCallback,System-Object-'></a>
### BeginCreateDirectory(path,callback,state)

Begins an asynchronous operation to create a remote directory. If the preceding
directories do not exist, then they are created.

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the new remote directory |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | Async callback |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State object |

<a name='M-FluentFTP-FtpClient-BeginCreateDirectory-System-String,System-Boolean,System-AsyncCallback,System-Object-'></a>
### BeginCreateDirectory(path,force,callback,state)

Begins an asynchronous operation to create a remote directory

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the new remote directory |
| force | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Try to create the whole path if the preceding directories do not exist |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | Async callback |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State object |

<a name='M-FluentFTP-FtpClient-BeginDeleteDirectory-System-String,System-AsyncCallback,System-Object-'></a>
### BeginDeleteDirectory(path,callback,state)

Begins an asynchronous operation to delete the specified directory and all its contents.

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path of the directory to delete |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | Async callback |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State object |

<a name='M-FluentFTP-FtpClient-BeginDeleteDirectory-System-String,FluentFTP-FtpListOption,System-AsyncCallback,System-Object-'></a>
### BeginDeleteDirectory(path,options,callback,state)

Begins an asynchronous operation to delete the specified directory and all its contents.

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path of the directory to delete |
| options | [FluentFTP.FtpListOption](#T-FluentFTP-FtpListOption 'FluentFTP.FtpListOption') | Useful to delete hidden files or dot-files. |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | Async callback |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State object |

<a name='M-FluentFTP-FtpClient-BeginDeleteFile-System-String,System-AsyncCallback,System-Object-'></a>
### BeginDeleteFile(path,callback,state)

Begins an asynchronous operation to delete the specified file on the server

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the file |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | Async callback |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State object |

<a name='M-FluentFTP-FtpClient-BeginDereferenceLink-FluentFTP-FtpListItem,System-Int32,System-AsyncCallback,System-Object-'></a>
### BeginDereferenceLink(item,recMax,callback,state)

Begins an asynchronous operation to dereference a [FtpListItem](#T-FluentFTP-FtpListItem 'FluentFTP.FtpListItem') object

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| item | [FluentFTP.FtpListItem](#T-FluentFTP-FtpListItem 'FluentFTP.FtpListItem') | The item to dereference |
| recMax | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Maximum recursive calls |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | AsyncCallback |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State Object |

<a name='M-FluentFTP-FtpClient-BeginDereferenceLink-FluentFTP-FtpListItem,System-AsyncCallback,System-Object-'></a>
### BeginDereferenceLink(item,callback,state)

Begins an asynchronous operation to dereference a [FtpListItem](#T-FluentFTP-FtpListItem 'FluentFTP.FtpListItem') object. See the
[MaximumDereferenceCount](#P-FluentFTP-FtpClient-MaximumDereferenceCount 'FluentFTP.FtpClient.MaximumDereferenceCount') property for controlling
how deep this method will recurse before giving up.

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| item | [FluentFTP.FtpListItem](#T-FluentFTP-FtpListItem 'FluentFTP.FtpListItem') | The item to dereference |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | AsyncCallback |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State Object |

<a name='M-FluentFTP-FtpClient-BeginDirectoryExists-System-String,System-AsyncCallback,System-Object-'></a>
### BeginDirectoryExists(path,callback,state)

Begins an asynchronous operation to test if the specified directory exists on the server. 
This method works by trying to change the working directory to
the path specified. If it succeeds, the directory is changed
back to the old working directory and true is returned. False
is returned otherwise and since the CWD failed it is assumed
the working directory is still the same.

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path of the directory to check for |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | Async callback |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State object |

<a name='M-FluentFTP-FtpClient-BeginDisconnect-System-AsyncCallback,System-Object-'></a>
### BeginDisconnect(callback,state)

Initiates a disconnection on the server

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | [AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') method |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State object |

<a name='M-FluentFTP-FtpClient-BeginExecute-System-String,System-AsyncCallback,System-Object-'></a>
### BeginExecute(command,callback,state)

Performs execution of the specified command asynchronously

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| command | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The command to execute |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | The [AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') method |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State object |

<a name='M-FluentFTP-FtpClient-BeginFileExists-System-String,System-AsyncCallback,System-Object-'></a>
### BeginFileExists(path,callback,state)

Begins an asynchronous operation to check if a file exists on the 
server by taking a  file listing of the parent directory in the path
and comparing the results the path supplied.

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the file |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | Async callback |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State object |

<a name='M-FluentFTP-FtpClient-BeginGetChecksum-System-String,System-AsyncCallback,System-Object-'></a>
### BeginGetChecksum(path,callback,state)

Begins an asynchronous operation to retrieve a checksum of the given file using a checksum method that the server supports, if any.

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Full or relative path to remote file |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | AsyncCallback |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State Object |

##### Remarks

The algorithm used goes in this order:
1. HASH command; server preferred algorithm. See [SetHashAlgorithm](#M-FluentFTP-FtpClient-SetHashAlgorithm-FluentFTP-FtpHashAlgorithm- 'FluentFTP.FtpClient.SetHashAlgorithm(FluentFTP.FtpHashAlgorithm)')
2. MD5 / XMD5 commands
3. XSHA1 command
4. XSHA256 command
5. XSHA512 command
6. XCRC command

<a name='M-FluentFTP-FtpClient-BeginGetFileSize-System-String,System-AsyncCallback,System-Object-'></a>
### BeginGetFileSize(path,callback,state)

Begins an asynchronous operation to retrieve the size of a remote file

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path of the file |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | Async callback |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State object |

<a name='M-FluentFTP-FtpClient-BeginGetHash-System-String,System-AsyncCallback,System-Object-'></a>
### BeginGetHash(path,callback,state)

Begins an asynchronous operation to get the hash of an object on the server using the currently selected hash algorithm.

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The file you want the server to compute the hash for |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | AsyncCallback |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State object |

##### Remarks

Supported algorithms, if any, are available in the [HashAlgorithms](#P-FluentFTP-FtpClient-HashAlgorithms 'FluentFTP.FtpClient.HashAlgorithms')
property. You should confirm that it's not equal
to [NONE](#F-FluentFTP-FtpHashAlgorithm-NONE 'FluentFTP.FtpHashAlgorithm.NONE') before calling this method
otherwise the server trigger a [FtpCommandException](#T-FluentFTP-FtpCommandException 'FluentFTP.FtpCommandException')
due to a lack of support for the HASH command. You can
set the algorithm using the [SetHashAlgorithm](#M-FluentFTP-FtpClient-SetHashAlgorithm-FluentFTP-FtpHashAlgorithm- 'FluentFTP.FtpClient.SetHashAlgorithm(FluentFTP.FtpHashAlgorithm)') method and
you can query the server for the current hash algorithm
using the [GetHashAlgorithm](#M-FluentFTP-FtpClient-GetHashAlgorithm 'FluentFTP.FtpClient.GetHashAlgorithm') method.

This feature is experimental and based on the following draft:
http://tools.ietf.org/html/draft-bryan-ftpext-hash-02

<a name='M-FluentFTP-FtpClient-BeginGetHashAlgorithm-System-AsyncCallback,System-Object-'></a>
### BeginGetHashAlgorithm(callback,state)

Begins an asynchronous operation to get the currently selected hash algorithm for the HASH command.

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | Async callback |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State object |

##### Remarks

This feature is experimental. See this link for details:
http://tools.ietf.org/html/draft-bryan-ftpext-hash-02

<a name='M-FluentFTP-FtpClient-BeginGetListing-System-AsyncCallback,System-Object-'></a>
### BeginGetListing(callback,state)

Begins an asynchronous operation to get a file listing from the server. 
Each [FtpListItem](#T-FluentFTP-FtpListItem 'FluentFTP.FtpListItem') object returned contains information about the file that was able to be retrieved.

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | AsyncCallback method |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State object |

##### Remarks

If a [DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') property is equal to [MinValue](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime.MinValue 'System.DateTime.MinValue') then it means the 
date in question was not able to be retrieved. If the [Size](#F-FluentFTP-FtpListItem-Size 'FluentFTP.FtpListItem.Size') property
is equal to 0, then it means the size of the object could also not
be retrieved.

<a name='M-FluentFTP-FtpClient-BeginGetListing-System-String,System-AsyncCallback,System-Object-'></a>
### BeginGetListing(path,callback,state)

Begins an asynchronous operation to get a file listing from the server. 
Each [FtpListItem](#T-FluentFTP-FtpListItem 'FluentFTP.FtpListItem') object returned contains information about the file that was able to be retrieved.

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The path to list |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | AsyncCallback method |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State object |

##### Remarks

If a [DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') property is equal to [MinValue](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime.MinValue 'System.DateTime.MinValue') then it means the 
date in question was not able to be retrieved. If the [Size](#F-FluentFTP-FtpListItem-Size 'FluentFTP.FtpListItem.Size') property
is equal to 0, then it means the size of the object could also not
be retrieved.

<a name='M-FluentFTP-FtpClient-BeginGetListing-System-String,FluentFTP-FtpListOption,System-AsyncCallback,System-Object-'></a>
### BeginGetListing(path,options,callback,state)

Gets a file listing from the server asynchronously

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The path to list |
| options | [FluentFTP.FtpListOption](#T-FluentFTP-FtpListOption 'FluentFTP.FtpListOption') | Options that dictate how the list operation is performed |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | AsyncCallback method |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State object |

<a name='M-FluentFTP-FtpClient-BeginGetMD5-System-String,System-AsyncCallback,System-Object-'></a>
### BeginGetMD5(path,callback,state)

Begins an asynchronous operation to retrieve a MD5 hash. The MD5 command is non-standard
and not guaranteed to work.

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Full or relative path to remote file |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | AsyncCallback |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State Object |

<a name='M-FluentFTP-FtpClient-BeginGetModifiedTime-System-String,FluentFTP-FtpDate,System-AsyncCallback,System-Object-'></a>
### BeginGetModifiedTime(path,type,callback,state)

Begins an asynchronous operation to get the modified time of a remote file

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full path to the file |
| type | [FluentFTP.FtpDate](#T-FluentFTP-FtpDate 'FluentFTP.FtpDate') | Return the date in local timezone or UTC?  Use FtpDate.Original to disable timezone conversion. |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | Async callback |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State object |

<a name='M-FluentFTP-FtpClient-BeginGetNameListing-System-String,System-AsyncCallback,System-Object-'></a>
### BeginGetNameListing(path,callback,state)

Begin an asynchronous operation to return a file/directory listing using the NLST command.

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The path of the directory to list |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | Async Callback |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State object |

<a name='M-FluentFTP-FtpClient-BeginGetNameListing-System-AsyncCallback,System-Object-'></a>
### BeginGetNameListing(callback,state)

Begin an asynchronous operation to return a file/directory listing using the NLST command.

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | Async Callback |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State object |

<a name='M-FluentFTP-FtpClient-BeginGetObjectInfo-System-String,System-Boolean,System-AsyncCallback,System-Object-'></a>
### BeginGetObjectInfo(path,dateModified,callback,state)

Begins an asynchronous operation to return information about a remote file system object.

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Path of the file or folder |
| dateModified | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Get the accurate modified date using another MDTM command |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | Async Callback |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State object |

##### Remarks

You should check the [Capabilities](#P-FluentFTP-FtpClient-Capabilities 'FluentFTP.FtpClient.Capabilities') property for the [MLSD](#F-FluentFTP-FtpCapability-MLSD 'FluentFTP.FtpCapability.MLSD') 
flag before calling this method. Failing to do so will result in an InvalidOperationException
 being thrown when the server does not support machine listings. Returns null if the server response can't
be parsed or the server returns a failure completion code. The error for a failure
is logged with FtpTrace. No exception is thrown on error because that would negate
the usefulness of this method for checking for the existence of an object.

<a name='M-FluentFTP-FtpClient-BeginGetWorkingDirectory-System-AsyncCallback,System-Object-'></a>
### BeginGetWorkingDirectory(callback,state)

Begins an asynchronous operation to get the working directory

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | Async callback |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State object |

<a name='M-FluentFTP-FtpClient-BeginGetXCRC-System-String,System-AsyncCallback,System-Object-'></a>
### BeginGetXCRC(path,callback,state)

Begins an asynchronous operation to retrieve a CRC hash. The XCRC command is non-standard
and not guaranteed to work.

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Full or relative path to remote file |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | AsyncCallback |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State Object |

<a name='M-FluentFTP-FtpClient-BeginGetXMD5-System-String,System-AsyncCallback,System-Object-'></a>
### BeginGetXMD5(path,callback,state)

Begins an asynchronous operation to retrieve a XMD5 hash. The XMD5 command is non-standard
and not guaranteed to work.

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Full or relative path to remote file |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | AsyncCallback |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State Object |

<a name='M-FluentFTP-FtpClient-BeginGetXSHA1-System-String,System-AsyncCallback,System-Object-'></a>
### BeginGetXSHA1(path,callback,state)

Begins an asynchronous operation to retrieve a SHA1 hash. The XSHA1 command is non-standard
and not guaranteed to work.

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Full or relative path to remote file |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | AsyncCallback |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State Object |

<a name='M-FluentFTP-FtpClient-BeginGetXSHA256-System-String,System-AsyncCallback,System-Object-'></a>
### BeginGetXSHA256(path,callback,state)

Begins an asynchronous operation to retrieve a SHA256 hash. The XSHA256 command is non-standard
and not guaranteed to work.

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Full or relative path to remote file |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | AsyncCallback |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State Object |

<a name='M-FluentFTP-FtpClient-BeginGetXSHA512-System-String,System-AsyncCallback,System-Object-'></a>
### BeginGetXSHA512(path,callback,state)

Begins an asynchronous operation to retrieve a SHA512 hash. The XSHA512 command is non-standard
and not guaranteed to work.

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Full or relative path to remote file |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | AsyncCallback |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State Object |

<a name='M-FluentFTP-FtpClient-BeginMoveDirectory-System-String,System-String,FluentFTP-FtpRemoteExists,System-AsyncCallback,System-Object-'></a>
### BeginMoveDirectory(path,dest,existsMode,callback,state)

Begins an asynchronous operation to move a directory on the remote file system, from one directory to another.
Always checks if the source directory exists. Checks if the dest directory exists based on the \`existsMode\` parameter.
Only throws exceptions for critical errors.

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the object |
| dest | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The new full or relative path including the new name of the object |
| existsMode | [FluentFTP.FtpRemoteExists](#T-FluentFTP-FtpRemoteExists 'FluentFTP.FtpRemoteExists') | Should we check if the dest directory exists? And if it does should we overwrite/skip the operation? |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | Async callback |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State object |

<a name='M-FluentFTP-FtpClient-BeginMoveFile-System-String,System-String,FluentFTP-FtpRemoteExists,System-AsyncCallback,System-Object-'></a>
### BeginMoveFile(path,dest,existsMode,callback,state)

Begins an asynchronous operation to move a file on the remote file system, from one directory to another.
Always checks if the source file exists. Checks if the dest file exists based on the \`existsMode\` parameter.
Only throws exceptions for critical errors.

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the object |
| dest | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The new full or relative path including the new name of the object |
| existsMode | [FluentFTP.FtpRemoteExists](#T-FluentFTP-FtpRemoteExists 'FluentFTP.FtpRemoteExists') | Should we check if the dest file exists? And if it does should we overwrite/skip the operation? |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | Async callback |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State object |

<a name='M-FluentFTP-FtpClient-BeginOpenAppend-System-String,System-AsyncCallback,System-Object-'></a>
### BeginOpenAppend(path,callback,state)

Begins an asynchronous operation to open the specified file for appending

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Full or relative path of the file |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | Async callback |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State object |

<a name='M-FluentFTP-FtpClient-BeginOpenAppend-System-String,FluentFTP-FtpDataType,System-AsyncCallback,System-Object-'></a>
### BeginOpenAppend(path,type,callback,state)

Begins an asynchronous operation to open the specified file for appending

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Full or relative path of the file |
| type | [FluentFTP.FtpDataType](#T-FluentFTP-FtpDataType 'FluentFTP.FtpDataType') | ASCII/Binary |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | Async callback |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State object |

<a name='M-FluentFTP-FtpClient-BeginOpenRead-System-String,System-AsyncCallback,System-Object-'></a>
### BeginOpenRead(path,callback,state)

Begins an asynchronous operation to open the specified file for reading

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path of the file |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | Async Callback |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State object |

<a name='M-FluentFTP-FtpClient-BeginOpenRead-System-String,FluentFTP-FtpDataType,System-AsyncCallback,System-Object-'></a>
### BeginOpenRead(path,type,callback,state)

Opens the specified file for reading

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path of the file |
| type | [FluentFTP.FtpDataType](#T-FluentFTP-FtpDataType 'FluentFTP.FtpDataType') | ASCII/Binary |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | Async Callback |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State object |

<a name='M-FluentFTP-FtpClient-BeginOpenRead-System-String,System-Int64,System-AsyncCallback,System-Object-'></a>
### BeginOpenRead(path,restart,callback,state)

Begins an asynchronous operation to open the specified file for reading

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path of the file |
| restart | [System.Int64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int64 'System.Int64') | Resume location |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | Async Callback |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State object |

<a name='M-FluentFTP-FtpClient-BeginOpenRead-System-String,FluentFTP-FtpDataType,System-Int64,System-AsyncCallback,System-Object-'></a>
### BeginOpenRead(path,type,restart,callback,state)

Begins an asynchronous operation to open the specified file for reading

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path of the file |
| type | [FluentFTP.FtpDataType](#T-FluentFTP-FtpDataType 'FluentFTP.FtpDataType') | ASCII/Binary |
| restart | [System.Int64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int64 'System.Int64') | Resume location |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | Async Callback |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State object |

<a name='M-FluentFTP-FtpClient-BeginOpenWrite-System-String,System-AsyncCallback,System-Object-'></a>
### BeginOpenWrite(path,callback,state)

Begins an asynchronous operation to open the specified file for writing

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Full or relative path of the file |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | Async callback |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State object |

<a name='M-FluentFTP-FtpClient-BeginOpenWrite-System-String,FluentFTP-FtpDataType,System-AsyncCallback,System-Object-'></a>
### BeginOpenWrite(path,type,callback,state)

Begins an asynchronous operation to open the specified file for writing

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Full or relative path of the file |
| type | [FluentFTP.FtpDataType](#T-FluentFTP-FtpDataType 'FluentFTP.FtpDataType') | ASCII/Binary |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | Async callback |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State object |

<a name='M-FluentFTP-FtpClient-BeginRename-System-String,System-String,System-AsyncCallback,System-Object-'></a>
### BeginRename(path,dest,callback,state)

Begins an asynchronous operation to rename an object on the remote file system.
Low level method that should NOT be used in most cases. Prefer MoveFile() and MoveDirectory().
Throws exceptions if the file does not exist, or if the destination file already exists.

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the object |
| dest | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The new full or relative path including the new name of the object |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | Async callback |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State object |

<a name='M-FluentFTP-FtpClient-BeginSetDataType-FluentFTP-FtpDataType,System-AsyncCallback,System-Object-'></a>
### BeginSetDataType(type,callback,state)

Begins an asynchronous operation to set the data type of information sent over the data stream

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| type | [FluentFTP.FtpDataType](#T-FluentFTP-FtpDataType 'FluentFTP.FtpDataType') | ASCII/Binary |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | Async callback |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State object |

<a name='M-FluentFTP-FtpClient-BeginSetHashAlgorithm-FluentFTP-FtpHashAlgorithm,System-AsyncCallback,System-Object-'></a>
### BeginSetHashAlgorithm(type,callback,state)

Begins an asynchronous operation to set the hash algorithm on the server to use for the HASH command.

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| type | [FluentFTP.FtpHashAlgorithm](#T-FluentFTP-FtpHashAlgorithm 'FluentFTP.FtpHashAlgorithm') | Hash algorithm to use |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | Async Callback |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State object |

##### Remarks

If you specify an algorithm not listed in [HashAlgorithms](#P-FluentFTP-FtpClient-HashAlgorithms 'FluentFTP.FtpClient.HashAlgorithms')
a [NotImplementedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.NotImplementedException 'System.NotImplementedException') will be thrown
so be sure to query that list of Flags before
selecting a hash algorithm. Support for the
HASH command is experimental. Please see
the following link for more details:
http://tools.ietf.org/html/draft-bryan-ftpext-hash-02

<a name='M-FluentFTP-FtpClient-BeginSetModifiedTime-System-String,System-DateTime,FluentFTP-FtpDate,System-AsyncCallback,System-Object-'></a>
### BeginSetModifiedTime(path,date,type,callback,state)

Begins an asynchronous operation to get the modified time of a remote file

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full path to the file |
| date | [System.DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') | The new modified date/time value |
| type | [FluentFTP.FtpDate](#T-FluentFTP-FtpDate 'FluentFTP.FtpDate') | Is the date provided in local timezone or UTC? Use FtpDate.Original to disable timezone conversion. |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | Async callback |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State object |

<a name='M-FluentFTP-FtpClient-BeginSetWorkingDirectory-System-String,System-AsyncCallback,System-Object-'></a>
### BeginSetWorkingDirectory(path,callback,state)

Begins an asynchronous operation to set the working directory on the server

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The directory to change to |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | Async Callback |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State object |

<a name='M-FluentFTP-FtpClient-Chmod-System-String,System-Int32-'></a>
### Chmod(path,permissions)

Modify the permissions of the given file/folder.
Only works on *NIX systems, and not on Windows/IIS servers.
Only works if the FTP server supports the SITE CHMOD command
(requires the CHMOD extension to be installed and enabled).
Throws FtpCommandException if there is an issue.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the item |
| permissions | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The permissions in CHMOD format |

<a name='M-FluentFTP-FtpClient-Chmod-System-String,FluentFTP-FtpPermission,FluentFTP-FtpPermission,FluentFTP-FtpPermission-'></a>
### Chmod(path,owner,group,other)

Modify the permissions of the given file/folder.
Only works on *NIX systems, and not on Windows/IIS servers.
Only works if the FTP server supports the SITE CHMOD command
(requires the CHMOD extension to be installed and enabled).
Throws FtpCommandException if there is an issue.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the item |
| owner | [FluentFTP.FtpPermission](#T-FluentFTP-FtpPermission 'FluentFTP.FtpPermission') | The owner permissions |
| group | [FluentFTP.FtpPermission](#T-FluentFTP-FtpPermission 'FluentFTP.FtpPermission') | The group permissions |
| other | [FluentFTP.FtpPermission](#T-FluentFTP-FtpPermission 'FluentFTP.FtpPermission') | The other permissions |

<a name='M-FluentFTP-FtpClient-ChmodAsync-System-String,System-Int32,System-Threading-CancellationToken-'></a>
### ChmodAsync(path,permissions,token)

Modify the permissions of the given file/folder.
Only works on *NIX systems, and not on Windows/IIS servers.
Only works if the FTP server supports the SITE CHMOD command
(requires the CHMOD extension to be installed and enabled).
Throws FtpCommandException if there is an issue.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the item |
| permissions | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The permissions in CHMOD format |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

<a name='M-FluentFTP-FtpClient-ChmodAsync-System-String,FluentFTP-FtpPermission,FluentFTP-FtpPermission,FluentFTP-FtpPermission,System-Threading-CancellationToken-'></a>
### ChmodAsync(path,owner,group,other,token)

Modify the permissions of the given file/folder.
Only works on *NIX systems, and not on Windows/IIS servers.
Only works if the FTP server supports the SITE CHMOD command
(requires the CHMOD extension to be installed and enabled).
Throws FtpCommandException if there is an issue.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the item |
| owner | [FluentFTP.FtpPermission](#T-FluentFTP-FtpPermission 'FluentFTP.FtpPermission') | The owner permissions |
| group | [FluentFTP.FtpPermission](#T-FluentFTP-FtpPermission 'FluentFTP.FtpPermission') | The group permissions |
| other | [FluentFTP.FtpPermission](#T-FluentFTP-FtpPermission 'FluentFTP.FtpPermission') | The other permissions |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

<a name='M-FluentFTP-FtpClient-CloneConnection'></a>
### CloneConnection()

Clones the control connection for opening multiple data streams

##### Returns

A new control connection with the same property settings as this one

<a name='M-FluentFTP-FtpClient-CloseDataStream-FluentFTP-FtpDataStream-'></a>
### CloseDataStream(stream)

Disconnects a data stream

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| stream | [FluentFTP.FtpDataStream](#T-FluentFTP-FtpDataStream 'FluentFTP.FtpDataStream') | The data stream to close |

<a name='M-FluentFTP-FtpClient-Connect'></a>
### Connect()

Connect to the server

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | Thrown if this object has been disposed. |

<a name='M-FluentFTP-FtpClient-Connect-FluentFTP-FtpSocketStream-'></a>
### Connect(stream)

Connect to the FTP server. Overwritten in proxy classes.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| stream | [FluentFTP.FtpSocketStream](#T-FluentFTP-FtpSocketStream 'FluentFTP.FtpSocketStream') |  |

<a name='M-FluentFTP-FtpClient-Connect-FluentFTP-FtpSocketStream,System-String,System-Int32,FluentFTP-FtpIpVersion-'></a>
### Connect()

Connect to the FTP server. Overwritten in proxy classes.

<a name='M-FluentFTP-FtpClient-Connect-FluentFTP-FtpProfile-'></a>
### Connect()

Connect to the given server profile.

<a name='M-FluentFTP-FtpClient-Connect-System-Uri,System-Boolean-'></a>
### Connect(uri,checkcertificate)

Connects to the specified URI. If the path specified by the URI ends with a
/ then the working directory is changed to the path specified.

##### Returns

FtpClient object

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| uri | [System.Uri](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Uri 'System.Uri') | The URI to parse |
| checkcertificate | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Indicates if a ssl certificate should be validated when using FTPS schemes |

<a name='M-FluentFTP-FtpClient-Connect-System-Uri-'></a>
### Connect(uri)

Connects to the specified URI. If the path specified by the URI ends with a
/ then the working directory is changed to the path specified.

##### Returns

FtpClient object

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| uri | [System.Uri](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Uri 'System.Uri') | The URI to parse |

<a name='M-FluentFTP-FtpClient-ConnectAsync-System-Threading-CancellationToken-'></a>
### ConnectAsync()

Connect to the server

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | Thrown if this object has been disposed. |

<a name='M-FluentFTP-FtpClient-ConnectAsync-FluentFTP-FtpSocketStream,System-Threading-CancellationToken-'></a>
### ConnectAsync(stream,token)

Connect to the FTP server. Overwritten in proxy classes.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| stream | [FluentFTP.FtpSocketStream](#T-FluentFTP-FtpSocketStream 'FluentFTP.FtpSocketStream') |  |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') |  |

<a name='M-FluentFTP-FtpClient-ConnectAsync-FluentFTP-FtpSocketStream,System-String,System-Int32,FluentFTP-FtpIpVersion,System-Threading-CancellationToken-'></a>
### ConnectAsync()

Connect to the FTP server. Overwritten in proxy classes.

<a name='M-FluentFTP-FtpClient-ConnectAsync-FluentFTP-FtpProfile,System-Threading-CancellationToken-'></a>
### ConnectAsync()

Connect to the given server profile.

<a name='M-FluentFTP-FtpClient-CopyStateFlags-FluentFTP-FtpClient-'></a>
### CopyStateFlags()

These flags must be copied when we quickly clone the connection.

<a name='M-FluentFTP-FtpClient-Create'></a>
### Create()

Creates a new instance of this class. Useful in FTP proxy classes.

##### Returns



<a name='M-FluentFTP-FtpClient-CreateDirectory-System-String-'></a>
### CreateDirectory(path)

Creates a directory on the server. If the preceding
directories do not exist, then they are created.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the new remote directory |

<a name='M-FluentFTP-FtpClient-CreateDirectory-System-String,System-Boolean-'></a>
### CreateDirectory(path,force)

Creates a directory on the server

##### Returns

True if directory was created, false if it was skipped

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the new remote directory |
| force | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Try to force all non-existent pieces of the path to be created |

<a name='M-FluentFTP-FtpClient-CreateDirectoryAsync-System-String,System-Boolean,System-Threading-CancellationToken-'></a>
### CreateDirectoryAsync(path,force,token)

Creates a remote directory asynchronously

##### Returns

True if directory was created, false if it was skipped

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the new remote directory |
| force | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Try to create the whole path if the preceding directories do not exist |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

<a name='M-FluentFTP-FtpClient-CreateDirectoryAsync-System-String,System-Threading-CancellationToken-'></a>
### CreateDirectoryAsync(path,token)

Creates a remote directory asynchronously. If the preceding
directories do not exist, then they are created.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the new remote directory |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

<a name='M-FluentFTP-FtpClient-DeleteDirInternal-System-String,System-Boolean,FluentFTP-FtpListOption-'></a>
### DeleteDirInternal(path,deleteContents,options)

Deletes the specified directory and all its contents.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path of the directory to delete |
| deleteContents | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | If the directory is not empty, remove its contents |
| options | [FluentFTP.FtpListOption](#T-FluentFTP-FtpListOption 'FluentFTP.FtpListOption') | Useful to delete hidden files or dot-files. |

<a name='M-FluentFTP-FtpClient-DeleteDirInternalAsync-System-String,System-Boolean,FluentFTP-FtpListOption,System-Threading-CancellationToken-'></a>
### DeleteDirInternalAsync(path,deleteContents,options,token)

Asynchronously removes a directory. Used by [](#!-DeleteDirectoryAsync-string- 'DeleteDirectoryAsync(string)') and
[](#!-DeleteDirectoryAsync-string, FtpListOption- 'DeleteDirectoryAsync(string, FtpListOption)').

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path of the directory to delete |
| deleteContents | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Delete the contents before deleting the folder |
| options | [FluentFTP.FtpListOption](#T-FluentFTP-FtpListOption 'FluentFTP.FtpListOption') | Useful to delete hidden files or dot-files. |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

<a name='M-FluentFTP-FtpClient-DeleteDirectory-System-String-'></a>
### DeleteDirectory(path)

Deletes the specified directory and all its contents.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path of the directory to delete |

<a name='M-FluentFTP-FtpClient-DeleteDirectory-System-String,FluentFTP-FtpListOption-'></a>
### DeleteDirectory(path,options)

Deletes the specified directory and all its contents.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path of the directory to delete |
| options | [FluentFTP.FtpListOption](#T-FluentFTP-FtpListOption 'FluentFTP.FtpListOption') | Useful to delete hidden files or dot-files. |

<a name='M-FluentFTP-FtpClient-DeleteDirectoryAsync-System-String,System-Threading-CancellationToken-'></a>
### DeleteDirectoryAsync(path,token)

Asynchronously removes a directory and all its contents.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path of the directory to delete |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

<a name='M-FluentFTP-FtpClient-DeleteDirectoryAsync-System-String,FluentFTP-FtpListOption,System-Threading-CancellationToken-'></a>
### DeleteDirectoryAsync(path,options,token)

Asynchronously removes a directory and all its contents.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path of the directory to delete |
| options | [FluentFTP.FtpListOption](#T-FluentFTP-FtpListOption 'FluentFTP.FtpListOption') | Useful to delete hidden files or dot-files. |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

<a name='M-FluentFTP-FtpClient-DeleteExtraLocalFiles-System-String,FluentFTP-FtpFolderSyncMode,System-Collections-Generic-Dictionary{System-String,System-Boolean}-'></a>
### DeleteExtraLocalFiles()

Delete the extra local files if in mirror mode

<a name='M-FluentFTP-FtpClient-DeleteExtraServerFiles-FluentFTP-FtpFolderSyncMode,System-Collections-Generic-Dictionary{System-String,System-Boolean},FluentFTP-FtpListItem[]-'></a>
### DeleteExtraServerFiles()

Delete the extra remote files if in mirror mode and the directory was pre-existing

<a name='M-FluentFTP-FtpClient-DeleteExtraServerFilesAsync-FluentFTP-FtpFolderSyncMode,System-Collections-Generic-Dictionary{System-String,System-Boolean},FluentFTP-FtpListItem[],System-Threading-CancellationToken-'></a>
### DeleteExtraServerFilesAsync()

Delete the extra remote files if in mirror mode and the directory was pre-existing

<a name='M-FluentFTP-FtpClient-DeleteFile-System-String-'></a>
### DeleteFile(path)

Deletes a file on the server

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the file |

<a name='M-FluentFTP-FtpClient-DeleteFileAsync-System-String,System-Threading-CancellationToken-'></a>
### DeleteFileAsync(path,token)

Deletes a file from the server asynchronously

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the file |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

<a name='M-FluentFTP-FtpClient-DereferenceLink-FluentFTP-FtpListItem-'></a>
### DereferenceLink(item)

Recursively dereferences a symbolic link. See the
MaximumDereferenceCount property for controlling
how deep this method will recurse before giving up.

##### Returns

FtpListItem, null if the link can't be dereferenced

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| item | [FluentFTP.FtpListItem](#T-FluentFTP-FtpListItem 'FluentFTP.FtpListItem') | The symbolic link |

<a name='M-FluentFTP-FtpClient-DereferenceLink-FluentFTP-FtpListItem,System-Int32-'></a>
### DereferenceLink(item,recMax)

Recursively dereferences a symbolic link

##### Returns

FtpListItem, null if the link can't be dereferenced

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| item | [FluentFTP.FtpListItem](#T-FluentFTP-FtpListItem 'FluentFTP.FtpListItem') | The symbolic link |
| recMax | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The maximum depth of recursion that can be performed before giving up. |

<a name='M-FluentFTP-FtpClient-DereferenceLink-FluentFTP-FtpListItem,System-Int32,System-Int32@-'></a>
### DereferenceLink(item,recMax,count)

Dereference a FtpListItem object

##### Returns

FtpListItem, null if the link can't be dereferenced

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| item | [FluentFTP.FtpListItem](#T-FluentFTP-FtpListItem 'FluentFTP.FtpListItem') | The item to dereference |
| recMax | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Maximum recursive calls |
| count | [System.Int32@](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32@ 'System.Int32@') | Counter |

<a name='M-FluentFTP-FtpClient-DereferenceLinkAsync-FluentFTP-FtpListItem,System-Int32,FluentFTP-IntRef,System-Threading-CancellationToken-'></a>
### DereferenceLinkAsync(item,recMax,count,token)

Dereference a FtpListItem object

##### Returns

FtpListItem, null if the link can't be dereferenced

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| item | [FluentFTP.FtpListItem](#T-FluentFTP-FtpListItem 'FluentFTP.FtpListItem') | The item to dereference |
| recMax | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Maximum recursive calls |
| count | [FluentFTP.IntRef](#T-FluentFTP-IntRef 'FluentFTP.IntRef') | Counter |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

<a name='M-FluentFTP-FtpClient-DereferenceLinkAsync-FluentFTP-FtpListItem,System-Int32,System-Threading-CancellationToken-'></a>
### DereferenceLinkAsync(item,recMax,token)

Dereference a [FtpListItem](#T-FluentFTP-FtpListItem 'FluentFTP.FtpListItem') object asynchronously

##### Returns

FtpListItem, null if the link can't be dereferenced

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| item | [FluentFTP.FtpListItem](#T-FluentFTP-FtpListItem 'FluentFTP.FtpListItem') | The item to dereference |
| recMax | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Maximum recursive calls |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

<a name='M-FluentFTP-FtpClient-DereferenceLinkAsync-FluentFTP-FtpListItem,System-Threading-CancellationToken-'></a>
### DereferenceLinkAsync(item,token)

Dereference a [FtpListItem](#T-FluentFTP-FtpListItem 'FluentFTP.FtpListItem') object asynchronously

##### Returns

FtpListItem, null if the link can't be dereferenced

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| item | [FluentFTP.FtpListItem](#T-FluentFTP-FtpListItem 'FluentFTP.FtpListItem') | The item to dereference |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

<a name='M-FluentFTP-FtpClient-DirectoryExists-System-String-'></a>
### DirectoryExists(path)

Tests if the specified directory exists on the server. This
method works by trying to change the working directory to
the path specified. If it succeeds, the directory is changed
back to the old working directory and true is returned. False
is returned otherwise and since the CWD failed it is assumed
the working directory is still the same.

##### Returns

True if it exists, false otherwise.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The path of the directory |

<a name='M-FluentFTP-FtpClient-DirectoryExistsAsync-System-String,System-Threading-CancellationToken-'></a>
### DirectoryExistsAsync(path,token)

Tests if the specified directory exists on the server asynchronously. This
method works by trying to change the working directory to
the path specified. If it succeeds, the directory is changed
back to the old working directory and true is returned. False
is returned otherwise and since the CWD failed it is assumed
the working directory is still the same.

##### Returns

True if the directory exists. False otherwise.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path of the directory to check for |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

<a name='M-FluentFTP-FtpClient-DisableUTF8'></a>
### DisableUTF8()

Disables UTF8 support and changes the Encoding property
back to ASCII. If the server returns an error when trying
to turn UTF8 off a FtpCommandException will be thrown.

<a name='M-FluentFTP-FtpClient-Disconnect'></a>
### Disconnect()

Disconnects from the server

<a name='M-FluentFTP-FtpClient-DisconnectAsync-System-Threading-CancellationToken-'></a>
### DisconnectAsync()

Disconnects from the server asynchronously

<a name='M-FluentFTP-FtpClient-Dispose'></a>
### Dispose()

Disconnects from the server, releases resources held by this
object.

<a name='M-FluentFTP-FtpClient-Download-System-IO-Stream,System-String,System-Int64,System-Action{FluentFTP-FtpProgress}-'></a>
### Download(outStream,remotePath,restartPosition,progress)

Downloads the specified file into the specified stream.
High-level API that takes care of various edge cases internally.
Supports very large files since it downloads data in chunks.

##### Returns

If true then the file was downloaded, false otherwise.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| outStream | [System.IO.Stream](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.Stream 'System.IO.Stream') | The stream that the file will be written to. Provide a new MemoryStream if you only want to read the file into memory. |
| remotePath | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the file on the server |
| restartPosition | [System.Int64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int64 'System.Int64') | The size of the existing file in bytes, or 0 if unknown. The download restarts from this byte index. |
| progress | [System.Action{FluentFTP.FtpProgress}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Action 'System.Action{FluentFTP.FtpProgress}') | Provide a callback to track download progress. |

<a name='M-FluentFTP-FtpClient-Download-System-Byte[]@,System-String,System-Int64,System-Action{FluentFTP-FtpProgress}-'></a>
### Download(outBytes,remotePath,restartPosition,progress)

Downloads the specified file and return the raw byte array.
High-level API that takes care of various edge cases internally.
Supports very large files since it downloads data in chunks.

##### Returns

If true then the file was downloaded, false otherwise.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| outBytes | [System.Byte[]@](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte[]@ 'System.Byte[]@') | The variable that will receive the bytes. |
| remotePath | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the file on the server |
| restartPosition | [System.Int64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int64 'System.Int64') | The size of the existing file in bytes, or 0 if unknown. The download restarts from this byte index. |
| progress | [System.Action{FluentFTP.FtpProgress}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Action 'System.Action{FluentFTP.FtpProgress}') | Provide a callback to track download progress. |

<a name='M-FluentFTP-FtpClient-DownloadAsync-System-IO-Stream,System-String,System-Int64,System-IProgress{FluentFTP-FtpProgress},System-Threading-CancellationToken-'></a>
### DownloadAsync(outStream,remotePath,restartPosition,token,progress)

Downloads the specified file into the specified stream asynchronously .
High-level API that takes care of various edge cases internally.
Supports very large files since it downloads data in chunks.

##### Returns

If true then the file was downloaded, false otherwise.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| outStream | [System.IO.Stream](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.Stream 'System.IO.Stream') | The stream that the file will be written to. Provide a new MemoryStream if you only want to read the file into memory. |
| remotePath | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the file on the server |
| restartPosition | [System.Int64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int64 'System.Int64') | The size of the existing file in bytes, or 0 if unknown. The download restarts from this byte index. |
| token | [System.IProgress{FluentFTP.FtpProgress}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IProgress 'System.IProgress{FluentFTP.FtpProgress}') | The token to monitor cancellation requests |
| progress | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Provide an implementation of IProgress to track download progress. |

<a name='M-FluentFTP-FtpClient-DownloadAsync-System-String,System-Int64,System-IProgress{FluentFTP-FtpProgress},System-Threading-CancellationToken-'></a>
### DownloadAsync(remotePath,restartPosition,token,progress)

Downloads the specified file and return the raw byte array.
High-level API that takes care of various edge cases internally.
Supports very large files since it downloads data in chunks.

##### Returns

A byte array containing the contents of the downloaded file if successful, otherwise null.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| remotePath | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the file on the server |
| restartPosition | [System.Int64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int64 'System.Int64') | The size of the existing file in bytes, or 0 if unknown. The download restarts from this byte index. |
| token | [System.IProgress{FluentFTP.FtpProgress}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IProgress 'System.IProgress{FluentFTP.FtpProgress}') | The token to monitor cancellation requests |
| progress | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Provide an implementation of IProgress to track download progress. |

<a name='M-FluentFTP-FtpClient-DownloadAsync-System-String,System-Threading-CancellationToken-'></a>
### DownloadAsync(remotePath,token)

Downloads the specified file into the specified stream asynchronously .
High-level API that takes care of various edge cases internally.
Supports very large files since it downloads data in chunks.

##### Returns

A byte array containing the contents of the downloaded file if successful, otherwise null.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| remotePath | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the file on the server |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

<a name='M-FluentFTP-FtpClient-DownloadDirectory-System-String,System-String,FluentFTP-FtpFolderSyncMode,FluentFTP-FtpLocalExists,FluentFTP-FtpVerify,System-Collections-Generic-List{FluentFTP-Rules-FtpRule},System-Action{FluentFTP-FtpProgress}-'></a>
### DownloadDirectory(localFolder,remoteFolder,mode,existsMode,verifyOptions,rules,progress)

Downloads the specified directory onto the local file system.
In Mirror mode, we will download missing files, and delete any extra files from disk that are not present on the server. This is very useful when creating an exact local backup of an FTP directory.
In Update mode, we will only download missing files and preserve any extra files on disk. This is useful when you want to simply download missing files from an FTP directory.
Only downloads the files and folders matching all the rules provided, if any.
All exceptions during downloading are caught, and the exception is stored in the related FtpResult object.

##### Returns

Returns a listing of all the remote files, indicating if they were downloaded, skipped or overwritten.
Returns a blank list if nothing was transfered. Never returns null.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| localFolder | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full path of the local folder on disk to download into. It is created if it does not exist. |
| remoteFolder | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full path of the remote FTP folder that you want to download. If it does not exist, an empty result list is returned. |
| mode | [FluentFTP.FtpFolderSyncMode](#T-FluentFTP-FtpFolderSyncMode 'FluentFTP.FtpFolderSyncMode') | Mirror or Update mode, as explained above |
| existsMode | [FluentFTP.FtpLocalExists](#T-FluentFTP-FtpLocalExists 'FluentFTP.FtpLocalExists') | If the file exists on disk, should we skip it, resume the download or restart the download? |
| verifyOptions | [FluentFTP.FtpVerify](#T-FluentFTP-FtpVerify 'FluentFTP.FtpVerify') | Sets if checksum verification is required for a successful download and what to do if it fails verification (See Remarks) |
| rules | [System.Collections.Generic.List{FluentFTP.Rules.FtpRule}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.List 'System.Collections.Generic.List{FluentFTP.Rules.FtpRule}') | Only files and folders that pass all these rules are downloaded, and the files that don't pass are skipped. In the Mirror mode, the files that fail the rules are also deleted from the local folder. |
| progress | [System.Action{FluentFTP.FtpProgress}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Action 'System.Action{FluentFTP.FtpProgress}') | Provide a callback to track download progress. |

##### Remarks

If verification is enabled (All options other than [None](#F-FluentFTP-FtpVerify-None 'FluentFTP.FtpVerify.None')) the hash will be checked against the server.  If the server does not support
any hash algorithm, then verification is ignored.  If only [OnlyChecksum](#F-FluentFTP-FtpVerify-OnlyChecksum 'FluentFTP.FtpVerify.OnlyChecksum') is set then the return of this method depends on both a successful 
upload & verification.  Additionally, if any verify option is set and a retry is attempted then overwrite will automatically switch to true for subsequent attempts.
If [Throw](#F-FluentFTP-FtpVerify-Throw 'FluentFTP.FtpVerify.Throw') is set and [Throw](#F-FluentFTP-FtpError-Throw 'FluentFTP.FtpError.Throw') is , then individual verification errors will not cause an exception
to propagate from this method.

<a name='M-FluentFTP-FtpClient-DownloadDirectoryAsync-System-String,System-String,FluentFTP-FtpFolderSyncMode,FluentFTP-FtpLocalExists,FluentFTP-FtpVerify,System-Collections-Generic-List{FluentFTP-Rules-FtpRule},System-IProgress{FluentFTP-FtpProgress},System-Threading-CancellationToken-'></a>
### DownloadDirectoryAsync(localFolder,remoteFolder,mode,existsMode,verifyOptions,rules,progress,token)

Downloads the specified directory onto the local file system.
In Mirror mode, we will download missing files, and delete any extra files from disk that are not present on the server. This is very useful when creating an exact local backup of an FTP directory.
In Update mode, we will only download missing files and preserve any extra files on disk. This is useful when you want to simply download missing files from an FTP directory.
Only downloads the files and folders matching all the rules provided, if any.
All exceptions during downloading are caught, and the exception is stored in the related FtpResult object.

##### Returns

Returns a listing of all the remote files, indicating if they were downloaded, skipped or overwritten.
Returns a blank list if nothing was transfered. Never returns null.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| localFolder | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full path of the local folder on disk to download into. It is created if it does not exist. |
| remoteFolder | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full path of the remote FTP folder that you want to download. If it does not exist, an empty result list is returned. |
| mode | [FluentFTP.FtpFolderSyncMode](#T-FluentFTP-FtpFolderSyncMode 'FluentFTP.FtpFolderSyncMode') | Mirror or Update mode, as explained above |
| existsMode | [FluentFTP.FtpLocalExists](#T-FluentFTP-FtpLocalExists 'FluentFTP.FtpLocalExists') | If the file exists on disk, should we skip it, resume the download or restart the download? |
| verifyOptions | [FluentFTP.FtpVerify](#T-FluentFTP-FtpVerify 'FluentFTP.FtpVerify') | Sets if checksum verification is required for a successful download and what to do if it fails verification (See Remarks) |
| rules | [System.Collections.Generic.List{FluentFTP.Rules.FtpRule}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.List 'System.Collections.Generic.List{FluentFTP.Rules.FtpRule}') | Only files and folders that pass all these rules are downloaded, and the files that don't pass are skipped. In the Mirror mode, the files that fail the rules are also deleted from the local folder. |
| progress | [System.IProgress{FluentFTP.FtpProgress}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IProgress 'System.IProgress{FluentFTP.FtpProgress}') | Provide an implementation of IProgress to track upload progress. |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | The token that can be used to cancel the entire process |

##### Remarks

If verification is enabled (All options other than [None](#F-FluentFTP-FtpVerify-None 'FluentFTP.FtpVerify.None')) the hash will be checked against the server.  If the server does not support
any hash algorithm, then verification is ignored.  If only [OnlyChecksum](#F-FluentFTP-FtpVerify-OnlyChecksum 'FluentFTP.FtpVerify.OnlyChecksum') is set then the return of this method depends on both a successful 
upload & verification.  Additionally, if any verify option is set and a retry is attempted then overwrite will automatically switch to true for subsequent attempts.
If [Throw](#F-FluentFTP-FtpVerify-Throw 'FluentFTP.FtpVerify.Throw') is set and [Throw](#F-FluentFTP-FtpError-Throw 'FluentFTP.FtpError.Throw') is , then individual verification errors will not cause an exception
to propagate from this method.

<a name='M-FluentFTP-FtpClient-DownloadFile-System-String,System-String,FluentFTP-FtpLocalExists,FluentFTP-FtpVerify,System-Action{FluentFTP-FtpProgress}-'></a>
### DownloadFile(localPath,remotePath,existsMode,verifyOptions,progress)

Downloads the specified file onto the local file system.
High-level API that takes care of various edge cases internally.
Supports very large files since it downloads data in chunks.

##### Returns

If true then the file was downloaded, false otherwise.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| localPath | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the file on the local file system |
| remotePath | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the file on the server |
| existsMode | [FluentFTP.FtpLocalExists](#T-FluentFTP-FtpLocalExists 'FluentFTP.FtpLocalExists') | If the file exists on disk, should we skip it, resume the download or restart the download? |
| verifyOptions | [FluentFTP.FtpVerify](#T-FluentFTP-FtpVerify 'FluentFTP.FtpVerify') | Sets if checksum verification is required for a successful download and what to do if it fails verification (See Remarks) |
| progress | [System.Action{FluentFTP.FtpProgress}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Action 'System.Action{FluentFTP.FtpProgress}') | Provide a callback to track download progress. |

##### Remarks

If verification is enabled (All options other than [None](#F-FluentFTP-FtpVerify-None 'FluentFTP.FtpVerify.None')) the hash will be checked against the server.  If the server does not support
any hash algorithm, then verification is ignored.  If only [OnlyChecksum](#F-FluentFTP-FtpVerify-OnlyChecksum 'FluentFTP.FtpVerify.OnlyChecksum') is set then the return of this method depends on both a successful 
upload & verification.  Additionally, if any verify option is set and a retry is attempted then overwrite will automatically be set to true for subsequent attempts.

<a name='M-FluentFTP-FtpClient-DownloadFileAsync-System-String,System-String,FluentFTP-FtpLocalExists,FluentFTP-FtpVerify,System-IProgress{FluentFTP-FtpProgress},System-Threading-CancellationToken-'></a>
### DownloadFileAsync(localPath,remotePath,existsMode,verifyOptions,progress,token)

Downloads the specified file onto the local file system asynchronously.
High-level API that takes care of various edge cases internally.
Supports very large files since it downloads data in chunks.

##### Returns

If true then the file was downloaded, false otherwise.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| localPath | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the file on the local file system |
| remotePath | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the file on the server |
| existsMode | [FluentFTP.FtpLocalExists](#T-FluentFTP-FtpLocalExists 'FluentFTP.FtpLocalExists') | Overwrite if you want the local file to be overwritten if it already exists. Append will also create a new file if it dosen't exists |
| verifyOptions | [FluentFTP.FtpVerify](#T-FluentFTP-FtpVerify 'FluentFTP.FtpVerify') | Sets if checksum verification is required for a successful download and what to do if it fails verification (See Remarks) |
| progress | [System.IProgress{FluentFTP.FtpProgress}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IProgress 'System.IProgress{FluentFTP.FtpProgress}') | Provide an implementation of IProgress to track download progress. |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

##### Remarks

If verification is enabled (All options other than [None](#F-FluentFTP-FtpVerify-None 'FluentFTP.FtpVerify.None')) the hash will be checked against the server.  If the server does not support
any hash algorithm, then verification is ignored.  If only [OnlyChecksum](#F-FluentFTP-FtpVerify-OnlyChecksum 'FluentFTP.FtpVerify.OnlyChecksum') is set then the return of this method depends on both a successful 
upload & verification.  Additionally, if any verify option is set and a retry is attempted then overwrite will automatically be set to true for subsequent attempts.

<a name='M-FluentFTP-FtpClient-DownloadFileInternal-System-String,System-IO-Stream,System-Int64,System-Action{FluentFTP-FtpProgress}-'></a>
### DownloadFileInternal()

Download a file from the server and write the data into the given stream.
Reads data in chunks. Retries if server disconnects midway.

<a name='M-FluentFTP-FtpClient-DownloadFileInternalAsync-System-String,System-IO-Stream,System-Int64,System-IProgress{FluentFTP-FtpProgress},System-Threading-CancellationToken-'></a>
### DownloadFileInternalAsync()

Download a file from the server and write the data into the given stream asynchronously.
Reads data in chunks. Retries if server disconnects midway.

<a name='M-FluentFTP-FtpClient-DownloadFiles-System-String,System-Collections-Generic-IEnumerable{System-String},FluentFTP-FtpLocalExists,FluentFTP-FtpVerify,FluentFTP-FtpError-'></a>
### DownloadFiles(localDir,remotePaths,existsMode,verifyOptions,errorHandling)

Downloads the specified files into a local single directory.
High-level API that takes care of various edge cases internally.
Supports very large files since it downloads data in chunks.
Same speed as [](#o-DownloadFile 'DownloadFile').

##### Returns

The count of how many files were downloaded successfully. When existing files are skipped, they are not counted.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| localDir | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the directory that files will be downloaded into. |
| remotePaths | [System.Collections.Generic.IEnumerable{System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{System.String}') | The full or relative paths to the files on the server |
| existsMode | [FluentFTP.FtpLocalExists](#T-FluentFTP-FtpLocalExists 'FluentFTP.FtpLocalExists') | If the file exists on disk, should we skip it, resume the download or restart the download? |
| verifyOptions | [FluentFTP.FtpVerify](#T-FluentFTP-FtpVerify 'FluentFTP.FtpVerify') | Sets if checksum verification is required for a successful download and what to do if it fails verification (See Remarks) |
| errorHandling | [FluentFTP.FtpError](#T-FluentFTP-FtpError 'FluentFTP.FtpError') | Used to determine how errors are handled |

##### Remarks

If verification is enabled (All options other than [None](#F-FluentFTP-FtpVerify-None 'FluentFTP.FtpVerify.None')) the hash will be checked against the server.  If the server does not support
any hash algorithm, then verification is ignored.  If only [OnlyChecksum](#F-FluentFTP-FtpVerify-OnlyChecksum 'FluentFTP.FtpVerify.OnlyChecksum') is set then the return of this method depends on both a successful 
upload & verification.  Additionally, if any verify option is set and a retry is attempted then overwrite will automatically switch to true for subsequent attempts.
If [Throw](#F-FluentFTP-FtpVerify-Throw 'FluentFTP.FtpVerify.Throw') is set and [Throw](#F-FluentFTP-FtpError-Throw 'FluentFTP.FtpError.Throw') is , then individual verification errors will not cause an exception
to propagate from this method.

<a name='M-FluentFTP-FtpClient-DownloadFilesAsync-System-String,System-Collections-Generic-IEnumerable{System-String},FluentFTP-FtpLocalExists,FluentFTP-FtpVerify,FluentFTP-FtpError,System-Threading-CancellationToken-'></a>
### DownloadFilesAsync(localDir,remotePaths,existsMode,verifyOptions,errorHandling,token)

Downloads the specified files into a local single directory.
High-level API that takes care of various edge cases internally.
Supports very large files since it downloads data in chunks.
Same speed as [](#o-DownloadFile 'DownloadFile').

##### Returns

The count of how many files were downloaded successfully. When existing files are skipped, they are not counted.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| localDir | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the directory that files will be downloaded. |
| remotePaths | [System.Collections.Generic.IEnumerable{System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{System.String}') | The full or relative paths to the files on the server |
| existsMode | [FluentFTP.FtpLocalExists](#T-FluentFTP-FtpLocalExists 'FluentFTP.FtpLocalExists') | Overwrite if you want the local file to be overwritten if it already exists. Append will also create a new file if it dosen't exists |
| verifyOptions | [FluentFTP.FtpVerify](#T-FluentFTP-FtpVerify 'FluentFTP.FtpVerify') | Sets if checksum verification is required for a successful download and what to do if it fails verification (See Remarks) |
| errorHandling | [FluentFTP.FtpError](#T-FluentFTP-FtpError 'FluentFTP.FtpError') | Used to determine how errors are handled |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | The token that can be used to cancel the entire process |

##### Remarks

If verification is enabled (All options other than [None](#F-FluentFTP-FtpVerify-None 'FluentFTP.FtpVerify.None')) the hash will be checked against the server.  If the server does not support
any hash algorithm, then verification is ignored.  If only [OnlyChecksum](#F-FluentFTP-FtpVerify-OnlyChecksum 'FluentFTP.FtpVerify.OnlyChecksum') is set then the return of this method depends on both a successful 
upload & verification.  Additionally, if any verify option is set and a retry is attempted then overwrite will automatically be set to true for subsequent attempts.
If [Throw](#F-FluentFTP-FtpVerify-Throw 'FluentFTP.FtpVerify.Throw') is set and [Throw](#F-FluentFTP-FtpError-Throw 'FluentFTP.FtpError.Throw') is , then individual verification errors will not cause an exception
to propagate from this method.

<a name='M-FluentFTP-FtpClient-DownloadServerFiles-System-Collections-Generic-List{FluentFTP-FtpResult},FluentFTP-FtpLocalExists,FluentFTP-FtpVerify,System-Action{FluentFTP-FtpProgress}-'></a>
### DownloadServerFiles()

Download all the listed files and folders from the main directory

<a name='M-FluentFTP-FtpClient-DownloadServerFilesAsync-System-Collections-Generic-List{FluentFTP-FtpResult},FluentFTP-FtpLocalExists,FluentFTP-FtpVerify,System-IProgress{FluentFTP-FtpProgress},System-Threading-CancellationToken-'></a>
### DownloadServerFilesAsync()

Download all the listed files and folders from the main directory

<a name='M-FluentFTP-FtpClient-EndConnect-System-IAsyncResult-'></a>
### EndConnect(ar)

Ends an asynchronous connection attempt to the server from [BeginConnect](#M-FluentFTP-FtpClient-BeginConnect-System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginConnect(System.AsyncCallback,System.Object)')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ar | [System.IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') | [IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') returned from [BeginConnect](#M-FluentFTP-FtpClient-BeginConnect-System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginConnect(System.AsyncCallback,System.Object)') |

<a name='M-FluentFTP-FtpClient-EndCreateDirectory-System-IAsyncResult-'></a>
### EndCreateDirectory(ar)

Ends a call to [](#o-BeginCreateDirectory 'BeginCreateDirectory')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ar | [System.IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') | IAsyncResult returned from [](#o-BeginCreateDirectory 'BeginCreateDirectory') |

<a name='M-FluentFTP-FtpClient-EndDeleteDirectory-System-IAsyncResult-'></a>
### EndDeleteDirectory(ar)

Ends a call to [](#o-BeginDeleteDirectory 'BeginDeleteDirectory')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ar | [System.IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') | IAsyncResult returned from BeginDeleteDirectory |

<a name='M-FluentFTP-FtpClient-EndDeleteFile-System-IAsyncResult-'></a>
### EndDeleteFile(ar)

Ends a call to [BeginDeleteFile](#M-FluentFTP-FtpClient-BeginDeleteFile-System-String,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginDeleteFile(System.String,System.AsyncCallback,System.Object)')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ar | [System.IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') | IAsyncResult returned from BeginDeleteFile |

<a name='M-FluentFTP-FtpClient-EndDereferenceLink-System-IAsyncResult-'></a>
### EndDereferenceLink(ar)

Ends a call to [](#o-BeginDereferenceLink 'BeginDereferenceLink')

##### Returns

A [FtpListItem](#T-FluentFTP-FtpListItem 'FluentFTP.FtpListItem'), or null if the link can't be dereferenced

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ar | [System.IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') | IAsyncResult |

<a name='M-FluentFTP-FtpClient-EndDirectoryExists-System-IAsyncResult-'></a>
### EndDirectoryExists(ar)

Ends a call to [BeginDirectoryExists](#M-FluentFTP-FtpClient-BeginDirectoryExists-System-String,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginDirectoryExists(System.String,System.AsyncCallback,System.Object)')

##### Returns

True if the directory exists. False otherwise.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ar | [System.IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') | IAsyncResult returned from BeginDirectoryExists |

<a name='M-FluentFTP-FtpClient-EndDisconnect-System-IAsyncResult-'></a>
### EndDisconnect(ar)

Ends a call to [BeginDisconnect](#M-FluentFTP-FtpClient-BeginDisconnect-System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginDisconnect(System.AsyncCallback,System.Object)')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ar | [System.IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') | [IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') returned from [BeginDisconnect](#M-FluentFTP-FtpClient-BeginDisconnect-System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginDisconnect(System.AsyncCallback,System.Object)') |

<a name='M-FluentFTP-FtpClient-EndExecute-System-IAsyncResult-'></a>
### EndExecute(ar)

Ends an asynchronous command

##### Returns

FtpReply object (never null).

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ar | [System.IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') | IAsyncResult returned from BeginExecute |

<a name='M-FluentFTP-FtpClient-EndFileExists-System-IAsyncResult-'></a>
### EndFileExists(ar)

Ends a call to [](#o-BeginFileExists 'BeginFileExists')

##### Returns

True if the file exists, false otherwise

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ar | [System.IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') | IAsyncResult returned from [](#o-BeginFileExists 'BeginFileExists') |

<a name='M-FluentFTP-FtpClient-EndGetChecksum-System-IAsyncResult-'></a>
### EndGetChecksum(ar)

Ends an asynchronous call to [BeginGetChecksum](#M-FluentFTP-FtpClient-BeginGetChecksum-System-String,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginGetChecksum(System.String,System.AsyncCallback,System.Object)')

##### Returns

[FtpHash](#T-FluentFTP-FtpHash 'FluentFTP.FtpHash') object containing the value and algorithm. Use the [IsValid](#P-FluentFTP-FtpHash-IsValid 'FluentFTP.FtpHash.IsValid') property to
determine if this command was successful. [FtpCommandException](#T-FluentFTP-FtpCommandException 'FluentFTP.FtpCommandException')s can be thrown from
the underlying calls.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ar | [System.IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') | IAsyncResult returned from [BeginGetChecksum](#M-FluentFTP-FtpClient-BeginGetChecksum-System-String,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginGetChecksum(System.String,System.AsyncCallback,System.Object)') |

<a name='M-FluentFTP-FtpClient-EndGetFileSize-System-IAsyncResult-'></a>
### EndGetFileSize(ar)

Ends a call to [BeginGetFileSize](#M-FluentFTP-FtpClient-BeginGetFileSize-System-String,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginGetFileSize(System.String,System.AsyncCallback,System.Object)')

##### Returns

The size of the file, -1 if there was a problem.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ar | [System.IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') | IAsyncResult returned from [BeginGetFileSize](#M-FluentFTP-FtpClient-BeginGetFileSize-System-String,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginGetFileSize(System.String,System.AsyncCallback,System.Object)') |

<a name='M-FluentFTP-FtpClient-EndGetHash-System-IAsyncResult-'></a>
### EndGetHash(ar)

Ends an asynchronous call to [BeginGetHash](#M-FluentFTP-FtpClient-BeginGetHash-System-String,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginGetHash(System.String,System.AsyncCallback,System.Object)')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ar | [System.IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') | IAsyncResult returned from [BeginGetHash](#M-FluentFTP-FtpClient-BeginGetHash-System-String,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginGetHash(System.String,System.AsyncCallback,System.Object)') |

<a name='M-FluentFTP-FtpClient-EndGetHashAlgorithm-System-IAsyncResult-'></a>
### EndGetHashAlgorithm(ar)

Ends a call to [BeginGetHashAlgorithm](#M-FluentFTP-FtpClient-BeginGetHashAlgorithm-System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginGetHashAlgorithm(System.AsyncCallback,System.Object)')

##### Returns

The [FtpHashAlgorithm](#T-FluentFTP-FtpHashAlgorithm 'FluentFTP.FtpHashAlgorithm') flag or [NONE](#F-FluentFTP-FtpHashAlgorithm-NONE 'FluentFTP.FtpHashAlgorithm.NONE') if there was a problem.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ar | [System.IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') | IAsyncResult returned from [BeginGetHashAlgorithm](#M-FluentFTP-FtpClient-BeginGetHashAlgorithm-System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginGetHashAlgorithm(System.AsyncCallback,System.Object)') |

<a name='M-FluentFTP-FtpClient-EndGetListing-System-IAsyncResult-'></a>
### EndGetListing(ar)

Ends a call to [](#o-BeginGetListing 'BeginGetListing')

##### Returns

An array of items retrieved in the listing

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ar | [System.IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') | IAsyncResult return from [](#o-BeginGetListing 'BeginGetListing') |

<a name='M-FluentFTP-FtpClient-EndGetMD5-System-IAsyncResult-'></a>
### EndGetMD5(ar)

Ends an asynchronous call to [BeginGetMD5](#M-FluentFTP-FtpClient-BeginGetMD5-System-String,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginGetMD5(System.String,System.AsyncCallback,System.Object)')

##### Returns

The MD5 hash of the specified file.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ar | [System.IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') | IAsyncResult returned from [BeginGetMD5](#M-FluentFTP-FtpClient-BeginGetMD5-System-String,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginGetMD5(System.String,System.AsyncCallback,System.Object)') |

<a name='M-FluentFTP-FtpClient-EndGetModifiedTime-System-IAsyncResult-'></a>
### EndGetModifiedTime(ar)

Ends a call to [BeginGetModifiedTime](#M-FluentFTP-FtpClient-BeginGetModifiedTime-System-String,FluentFTP-FtpDate,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginGetModifiedTime(System.String,FluentFTP.FtpDate,System.AsyncCallback,System.Object)')

##### Returns

The modified time, or [MinValue](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime.MinValue 'System.DateTime.MinValue') if there was a problem

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ar | [System.IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') | IAsyncResult returned from [BeginGetModifiedTime](#M-FluentFTP-FtpClient-BeginGetModifiedTime-System-String,FluentFTP-FtpDate,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginGetModifiedTime(System.String,FluentFTP.FtpDate,System.AsyncCallback,System.Object)') |

<a name='M-FluentFTP-FtpClient-EndGetNameListing-System-IAsyncResult-'></a>
### EndGetNameListing(ar)

Ends a call to [](#o-BeginGetNameListing 'BeginGetNameListing')

##### Returns

An array of file and directory names if any were returned.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ar | [System.IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') | IAsyncResult object returned from [](#o-BeginGetNameListing 'BeginGetNameListing') |

<a name='M-FluentFTP-FtpClient-EndGetObjectInfo-System-IAsyncResult-'></a>
### EndGetObjectInfo(ar)

Ends a call to [BeginGetObjectInfo](#M-FluentFTP-FtpClient-BeginGetObjectInfo-System-String,System-Boolean,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginGetObjectInfo(System.String,System.Boolean,System.AsyncCallback,System.Object)')

##### Returns

A [FtpListItem](#T-FluentFTP-FtpListItem 'FluentFTP.FtpListItem') if the command succeeded, or null if there was a problem.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ar | [System.IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') | IAsyncResult returned from [BeginGetObjectInfo](#M-FluentFTP-FtpClient-BeginGetObjectInfo-System-String,System-Boolean,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginGetObjectInfo(System.String,System.Boolean,System.AsyncCallback,System.Object)') |

<a name='M-FluentFTP-FtpClient-EndGetWorkingDirectory-System-IAsyncResult-'></a>
### EndGetWorkingDirectory(ar)

Ends a call to [BeginGetWorkingDirectory](#M-FluentFTP-FtpClient-BeginGetWorkingDirectory-System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginGetWorkingDirectory(System.AsyncCallback,System.Object)')

##### Returns

The current working directory

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ar | [System.IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') | IAsyncResult returned from [BeginGetWorkingDirectory](#M-FluentFTP-FtpClient-BeginGetWorkingDirectory-System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginGetWorkingDirectory(System.AsyncCallback,System.Object)') |

<a name='M-FluentFTP-FtpClient-EndGetXCRC-System-IAsyncResult-'></a>
### EndGetXCRC(ar)

Ends an asynchronous call to [BeginGetXCRC](#M-FluentFTP-FtpClient-BeginGetXCRC-System-String,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginGetXCRC(System.String,System.AsyncCallback,System.Object)')

##### Returns

The CRC hash of the specified file.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ar | [System.IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') | IAsyncResult returned from [BeginGetXCRC](#M-FluentFTP-FtpClient-BeginGetXCRC-System-String,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginGetXCRC(System.String,System.AsyncCallback,System.Object)') |

<a name='M-FluentFTP-FtpClient-EndGetXMD5-System-IAsyncResult-'></a>
### EndGetXMD5(ar)

Ends an asynchronous call to [BeginGetXMD5](#M-FluentFTP-FtpClient-BeginGetXMD5-System-String,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginGetXMD5(System.String,System.AsyncCallback,System.Object)')

##### Returns

The MD5 hash of the specified file.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ar | [System.IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') | IAsyncResult returned from [BeginGetXMD5](#M-FluentFTP-FtpClient-BeginGetXMD5-System-String,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginGetXMD5(System.String,System.AsyncCallback,System.Object)') |

<a name='M-FluentFTP-FtpClient-EndGetXSHA1-System-IAsyncResult-'></a>
### EndGetXSHA1(ar)

Ends an asynchronous call to [BeginGetXSHA1](#M-FluentFTP-FtpClient-BeginGetXSHA1-System-String,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginGetXSHA1(System.String,System.AsyncCallback,System.Object)')

##### Returns

The SHA-1 hash of the specified file.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ar | [System.IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') | IAsyncResult returned from [BeginGetXSHA1](#M-FluentFTP-FtpClient-BeginGetXSHA1-System-String,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginGetXSHA1(System.String,System.AsyncCallback,System.Object)') |

<a name='M-FluentFTP-FtpClient-EndGetXSHA256-System-IAsyncResult-'></a>
### EndGetXSHA256(ar)

Ends an asynchronous call to [BeginGetXSHA256](#M-FluentFTP-FtpClient-BeginGetXSHA256-System-String,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginGetXSHA256(System.String,System.AsyncCallback,System.Object)')

##### Returns

The SHA-256 hash of the specified file.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ar | [System.IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') | IAsyncResult returned from [BeginGetXSHA256](#M-FluentFTP-FtpClient-BeginGetXSHA256-System-String,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginGetXSHA256(System.String,System.AsyncCallback,System.Object)') |

<a name='M-FluentFTP-FtpClient-EndGetXSHA512-System-IAsyncResult-'></a>
### EndGetXSHA512(ar)

Ends an asynchronous call to [BeginGetXSHA512](#M-FluentFTP-FtpClient-BeginGetXSHA512-System-String,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginGetXSHA512(System.String,System.AsyncCallback,System.Object)')

##### Returns

The SHA-512 hash of the specified file.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ar | [System.IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') | IAsyncResult returned from [BeginGetXSHA512](#M-FluentFTP-FtpClient-BeginGetXSHA512-System-String,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginGetXSHA512(System.String,System.AsyncCallback,System.Object)') |

<a name='M-FluentFTP-FtpClient-EndMoveDirectory-System-IAsyncResult-'></a>
### EndMoveDirectory(ar)

Ends a call to [BeginMoveDirectory](#M-FluentFTP-FtpClient-BeginMoveDirectory-System-String,System-String,FluentFTP-FtpRemoteExists,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginMoveDirectory(System.String,System.String,FluentFTP.FtpRemoteExists,System.AsyncCallback,System.Object)')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ar | [System.IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') | IAsyncResult returned from [BeginMoveDirectory](#M-FluentFTP-FtpClient-BeginMoveDirectory-System-String,System-String,FluentFTP-FtpRemoteExists,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginMoveDirectory(System.String,System.String,FluentFTP.FtpRemoteExists,System.AsyncCallback,System.Object)') |

<a name='M-FluentFTP-FtpClient-EndMoveFile-System-IAsyncResult-'></a>
### EndMoveFile(ar)

Ends a call to [BeginMoveFile](#M-FluentFTP-FtpClient-BeginMoveFile-System-String,System-String,FluentFTP-FtpRemoteExists,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginMoveFile(System.String,System.String,FluentFTP.FtpRemoteExists,System.AsyncCallback,System.Object)')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ar | [System.IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') | IAsyncResult returned from [BeginMoveFile](#M-FluentFTP-FtpClient-BeginMoveFile-System-String,System-String,FluentFTP-FtpRemoteExists,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginMoveFile(System.String,System.String,FluentFTP.FtpRemoteExists,System.AsyncCallback,System.Object)') |

<a name='M-FluentFTP-FtpClient-EndOpenAppend-System-IAsyncResult-'></a>
### EndOpenAppend(ar)

Ends a call to [](#o-BeginOpenAppend 'BeginOpenAppend')

##### Returns

A writable stream

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ar | [System.IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') | [IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') returned from [](#o-BeginOpenAppend 'BeginOpenAppend') |

<a name='M-FluentFTP-FtpClient-EndOpenRead-System-IAsyncResult-'></a>
### EndOpenRead(ar)

Ends a call to [](#o-BeginOpenRead 'BeginOpenRead')

##### Returns

A readable stream of the remote file

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ar | [System.IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') | [IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') returned from [](#o-BeginOpenRead 'BeginOpenRead') |

<a name='M-FluentFTP-FtpClient-EndOpenWrite-System-IAsyncResult-'></a>
### EndOpenWrite(ar)

Ends a call to [](#o-BeginOpenWrite 'BeginOpenWrite')

##### Returns

A writable stream

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ar | [System.IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') | [IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') returned from [](#o-BeginOpenWrite 'BeginOpenWrite') |

<a name='M-FluentFTP-FtpClient-EndRename-System-IAsyncResult-'></a>
### EndRename(ar)

Ends a call to [BeginRename](#M-FluentFTP-FtpClient-BeginRename-System-String,System-String,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginRename(System.String,System.String,System.AsyncCallback,System.Object)')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ar | [System.IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') | IAsyncResult returned from [BeginRename](#M-FluentFTP-FtpClient-BeginRename-System-String,System-String,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginRename(System.String,System.String,System.AsyncCallback,System.Object)') |

<a name='M-FluentFTP-FtpClient-EndSetDataType-System-IAsyncResult-'></a>
### EndSetDataType(ar)

Ends a call to [BeginSetDataType](#M-FluentFTP-FtpClient-BeginSetDataType-FluentFTP-FtpDataType,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginSetDataType(FluentFTP.FtpDataType,System.AsyncCallback,System.Object)')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ar | [System.IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') | IAsyncResult returned from [BeginSetDataType](#M-FluentFTP-FtpClient-BeginSetDataType-FluentFTP-FtpDataType,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginSetDataType(FluentFTP.FtpDataType,System.AsyncCallback,System.Object)') |

<a name='M-FluentFTP-FtpClient-EndSetHashAlgorithm-System-IAsyncResult-'></a>
### EndSetHashAlgorithm(ar)

Ends an asynchronous call to [BeginSetHashAlgorithm](#M-FluentFTP-FtpClient-BeginSetHashAlgorithm-FluentFTP-FtpHashAlgorithm,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginSetHashAlgorithm(FluentFTP.FtpHashAlgorithm,System.AsyncCallback,System.Object)')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ar | [System.IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') | IAsyncResult returned from [BeginSetHashAlgorithm](#M-FluentFTP-FtpClient-BeginSetHashAlgorithm-FluentFTP-FtpHashAlgorithm,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginSetHashAlgorithm(FluentFTP.FtpHashAlgorithm,System.AsyncCallback,System.Object)') |

<a name='M-FluentFTP-FtpClient-EndSetModifiedTime-System-IAsyncResult-'></a>
### EndSetModifiedTime(ar)

Ends a call to [BeginSetModifiedTime](#M-FluentFTP-FtpClient-BeginSetModifiedTime-System-String,System-DateTime,FluentFTP-FtpDate,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginSetModifiedTime(System.String,System.DateTime,FluentFTP.FtpDate,System.AsyncCallback,System.Object)')

##### Returns

The modified time, or [MinValue](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime.MinValue 'System.DateTime.MinValue') if there was a problem

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ar | [System.IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') | IAsyncResult returned from [BeginSetModifiedTime](#M-FluentFTP-FtpClient-BeginSetModifiedTime-System-String,System-DateTime,FluentFTP-FtpDate,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginSetModifiedTime(System.String,System.DateTime,FluentFTP.FtpDate,System.AsyncCallback,System.Object)') |

<a name='M-FluentFTP-FtpClient-EndSetWorkingDirectory-System-IAsyncResult-'></a>
### EndSetWorkingDirectory(ar)

Ends a call to [BeginSetWorkingDirectory](#M-FluentFTP-FtpClient-BeginSetWorkingDirectory-System-String,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginSetWorkingDirectory(System.String,System.AsyncCallback,System.Object)')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ar | [System.IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') | IAsyncResult returned from [BeginSetWorkingDirectory](#M-FluentFTP-FtpClient-BeginSetWorkingDirectory-System-String,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginSetWorkingDirectory(System.String,System.AsyncCallback,System.Object)') |

<a name='M-FluentFTP-FtpClient-Execute-System-String-'></a>
### Execute(command)

Executes a command

##### Returns

The servers reply to the command

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| command | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The command to execute |

<a name='M-FluentFTP-FtpClient-ExecuteAsync-System-String,System-Threading-CancellationToken-'></a>
### ExecuteAsync(command,token)

Performs an asynchronous execution of the specified command

##### Returns

The servers reply to the command

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| command | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The command to execute |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

<a name='M-FluentFTP-FtpClient-FileExists-System-String-'></a>
### FileExists(path)

Checks if a file exists on the server.

##### Returns

True if the file exists

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the file |

<a name='M-FluentFTP-FtpClient-FileExistsAsync-System-String,System-Threading-CancellationToken-'></a>
### FileExistsAsync(path,token)

Checks if a file exists on the server asynchronously.

##### Returns

True if the file exists, false otherwise

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the file |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

<a name='M-FluentFTP-FtpClient-Finalize'></a>
### Finalize()

Finalizer

<a name='M-FluentFTP-FtpClient-FireValidateCertficate-FluentFTP-FtpSocketStream,FluentFTP-FtpSslValidationEventArgs-'></a>
### FireValidateCertficate(stream,e)

Catches the socket stream ssl validation event and fires the event handlers
attached to this object for validating SSL certificates

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| stream | [FluentFTP.FtpSocketStream](#T-FluentFTP-FtpSocketStream 'FluentFTP.FtpSocketStream') | The stream that fired the event |
| e | [FluentFTP.FtpSslValidationEventArgs](#T-FluentFTP-FtpSslValidationEventArgs 'FluentFTP.FtpSslValidationEventArgs') | The event args used to validate the certificate |

<a name='M-FluentFTP-FtpClient-GetAbsolutePath-System-String-'></a>
### GetAbsolutePath()

Ensure a relative path is absolute by appending the working dir

<a name='M-FluentFTP-FtpClient-GetAbsolutePathAsync-System-String,System-Threading-CancellationToken-'></a>
### GetAbsolutePathAsync()

Ensure a relative path is absolute by appending the working dir

<a name='M-FluentFTP-FtpClient-GetAsyncDelegate``1-System-IAsyncResult-'></a>
### GetAsyncDelegate\`\`1(ar)

Retrieves the delegate for the specified IAsyncResult and removes
it from the m_asyncmethods collection if the operation is successful

##### Returns

The delegate that generated the specified IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ar | [System.IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') | The IAsyncResult to retrieve the delegate for |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | Type of delegate to retrieve |

<a name='M-FluentFTP-FtpClient-GetChecksum-System-String-'></a>
### GetChecksum(path)

Retrieves a checksum of the given file using a checksum method that the server supports, if any.

##### Returns

[FtpHash](#T-FluentFTP-FtpHash 'FluentFTP.FtpHash') object containing the value and algorithm. Use the [IsValid](#P-FluentFTP-FtpHash-IsValid 'FluentFTP.FtpHash.IsValid') property to
determine if this command was successful. [FtpCommandException](#T-FluentFTP-FtpCommandException 'FluentFTP.FtpCommandException')s can be thrown from
the underlying calls.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Full or relative path of the file to checksum |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [FluentFTP.FtpCommandException](#T-FluentFTP-FtpCommandException 'FluentFTP.FtpCommandException') | The command fails |

##### Remarks

The algorithm used goes in this order:
1. HASH command; server preferred algorithm. See [SetHashAlgorithm](#M-FluentFTP-FtpClient-SetHashAlgorithm-FluentFTP-FtpHashAlgorithm- 'FluentFTP.FtpClient.SetHashAlgorithm(FluentFTP.FtpHashAlgorithm)')
2. MD5 / XMD5 commands
3. XSHA1 command
4. XSHA256 command
5. XSHA512 command
6. XCRC command

<a name='M-FluentFTP-FtpClient-GetChecksumAsync-System-String,System-Threading-CancellationToken-'></a>
### GetChecksumAsync(path,token)

Retrieves a checksum of the given file using a checksum method that the server supports, if any.

##### Returns

[FtpHash](#T-FluentFTP-FtpHash 'FluentFTP.FtpHash') object containing the value and algorithm. Use the [IsValid](#P-FluentFTP-FtpHash-IsValid 'FluentFTP.FtpHash.IsValid') property to
determine if this command was successful. [FtpCommandException](#T-FluentFTP-FtpCommandException 'FluentFTP.FtpCommandException')s can be thrown from
the underlying calls.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Full or relative path of the file to checksum |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [FluentFTP.FtpCommandException](#T-FluentFTP-FtpCommandException 'FluentFTP.FtpCommandException') | The command fails |

##### Remarks

The algorithm used goes in this order:
1. HASH command; server preferred algorithm. See [SetHashAlgorithm](#M-FluentFTP-FtpClient-SetHashAlgorithm-FluentFTP-FtpHashAlgorithm- 'FluentFTP.FtpClient.SetHashAlgorithm(FluentFTP.FtpHashAlgorithm)')
2. MD5 / XMD5 commands
3. XSHA1 command
4. XSHA256 command
5. XSHA512 command
6. XCRC command

<a name='M-FluentFTP-FtpClient-GetChmod-System-String-'></a>
### GetChmod(path)

Retrieve the permissions of the given file/folder as an integer in the CHMOD format.
Throws FtpCommandException if there is an issue.
Returns 0 if the server did not specify a permission value.
Use \`GetFilePermissions\` if you required the permissions in the FtpPermission format.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the item |

<a name='M-FluentFTP-FtpClient-GetChmodAsync-System-String,System-Threading-CancellationToken-'></a>
### GetChmodAsync(path,token)

Retrieve the permissions of the given file/folder as an integer in the CHMOD format.
Throws FtpCommandException if there is an issue.
Returns 0 if the server did not specify a permission value.
Use \`GetFilePermissions\` if you required the permissions in the FtpPermission format.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the item |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

<a name='M-FluentFTP-FtpClient-GetFeatures-FluentFTP-FtpReply-'></a>
### GetFeatures(reply)

Populates the capabilities flags based on capabilities
supported by this server. This method is overridable
so that new features can be supported

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| reply | [FluentFTP.FtpReply](#T-FluentFTP-FtpReply 'FluentFTP.FtpReply') | The reply object from the FEAT command. The InfoMessages property will
contain a list of the features the server supported delimited by a new line '\n' character. |

<a name='M-FluentFTP-FtpClient-GetFilePermissions-System-String-'></a>
### GetFilePermissions(path)

Retrieve the permissions of the given file/folder as an FtpListItem object with all "Permission" properties set.
Throws FtpCommandException if there is an issue.
Returns null if the server did not specify a permission value.
Use \`GetChmod\` if you required the integer value instead.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the item |

<a name='M-FluentFTP-FtpClient-GetFilePermissionsAsync-System-String,System-Threading-CancellationToken-'></a>
### GetFilePermissionsAsync(path,token)

Retrieve the permissions of the given file/folder as an FtpListItem object with all "Permission" properties set.
Throws FtpCommandException if there is an issue.
Returns null if the server did not specify a permission value.
Use \`GetChmod\` if you required the integer value instead.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the item |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

<a name='M-FluentFTP-FtpClient-GetFileSize-System-String-'></a>
### GetFileSize(path)

Gets the size of a remote file, in bytes.

##### Returns

-1 if the command fails, otherwise the file size

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path of the file |

<a name='M-FluentFTP-FtpClient-GetFileSizeAsync-System-String,System-Threading-CancellationToken-'></a>
### GetFileSizeAsync(path,token)

Asynchronously gets the size of a remote file, in bytes.

##### Returns

The size of the file, -1 if there was a problem.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path of the file |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

<a name='M-FluentFTP-FtpClient-GetFileSizeInternal-System-String,FluentFTP-FtpSizeReply-'></a>
### GetFileSizeInternal()

Gets the file size of an object, without locking

<a name='M-FluentFTP-FtpClient-GetFileSizeInternalAsync-System-String,System-Threading-CancellationToken,FluentFTP-FtpSizeReply-'></a>
### GetFileSizeInternalAsync()

Gets the file size of an object, without locking

<a name='M-FluentFTP-FtpClient-GetFilesToDownload-System-String,System-String,System-Collections-Generic-List{FluentFTP-Rules-FtpRule},System-Collections-Generic-List{FluentFTP-FtpResult},FluentFTP-FtpListItem[],System-Collections-Generic-Dictionary{System-String,System-Boolean}-'></a>
### GetFilesToDownload()

Get a list of all the files and folders that need to be downloaded

<a name='M-FluentFTP-FtpClient-GetFilesToUpload-System-String,System-String,System-Collections-Generic-List{FluentFTP-Rules-FtpRule},System-Collections-Generic-List{FluentFTP-FtpResult},System-Collections-Generic-Dictionary{System-String,System-Boolean},System-String[]-'></a>
### GetFilesToUpload()

Get a list of all the files that need to be uploaded within the main directory

<a name='M-FluentFTP-FtpClient-GetHash-System-String-'></a>
### GetHash(path)

Gets the hash of an object on the server using the currently selected hash algorithm.

##### Returns

The hash of the file.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Full or relative path of the object to compute the hash for. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [FluentFTP.FtpCommandException](#T-FluentFTP-FtpCommandException 'FluentFTP.FtpCommandException') | Thrown if the [HashAlgorithms](#P-FluentFTP-FtpClient-HashAlgorithms 'FluentFTP.FtpClient.HashAlgorithms') property is [NONE](#F-FluentFTP-FtpHashAlgorithm-NONE 'FluentFTP.FtpHashAlgorithm.NONE'), 
the remote path does not exist, or the command cannot be executed. |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | Path argument is null |
| [System.NotImplementedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.NotImplementedException 'System.NotImplementedException') | Thrown when an unknown hash algorithm type is returned by the server |

##### Remarks

Supported algorithms, if any, are available in the [HashAlgorithms](#P-FluentFTP-FtpClient-HashAlgorithms 'FluentFTP.FtpClient.HashAlgorithms')
property. You should confirm that it's not equal
to [NONE](#F-FluentFTP-FtpHashAlgorithm-NONE 'FluentFTP.FtpHashAlgorithm.NONE') before calling this method
otherwise the server trigger a [FtpCommandException](#T-FluentFTP-FtpCommandException 'FluentFTP.FtpCommandException')
due to a lack of support for the HASH command. You can
set the algorithm using the [SetHashAlgorithm](#M-FluentFTP-FtpClient-SetHashAlgorithm-FluentFTP-FtpHashAlgorithm- 'FluentFTP.FtpClient.SetHashAlgorithm(FluentFTP.FtpHashAlgorithm)') method and
you can query the server for the current hash algorithm
using the [GetHashAlgorithm](#M-FluentFTP-FtpClient-GetHashAlgorithm 'FluentFTP.FtpClient.GetHashAlgorithm') method.

This feature is experimental and based on the following draft:
http://tools.ietf.org/html/draft-bryan-ftpext-hash-02

<a name='M-FluentFTP-FtpClient-GetHashAlgorithm'></a>
### GetHashAlgorithm()

Gets the currently selected hash algorithm for the HASH command.

##### Returns

The [FtpHashAlgorithm](#T-FluentFTP-FtpHashAlgorithm 'FluentFTP.FtpHashAlgorithm') flag or [NONE](#F-FluentFTP-FtpHashAlgorithm-NONE 'FluentFTP.FtpHashAlgorithm.NONE') if there was a problem.

##### Remarks

This feature is experimental. See this link for details:
http://tools.ietf.org/html/draft-bryan-ftpext-hash-02

<a name='M-FluentFTP-FtpClient-GetHashAlgorithmAsync'></a>
### GetHashAlgorithmAsync()

Gets the currently selected hash algorithm for the HASH command asynchronously.

##### Returns

The [FtpHashAlgorithm](#T-FluentFTP-FtpHashAlgorithm 'FluentFTP.FtpHashAlgorithm') flag or [NONE](#F-FluentFTP-FtpHashAlgorithm-NONE 'FluentFTP.FtpHashAlgorithm.NONE') if there was a problem.

##### Remarks

This feature is experimental. See this link for details:
http://tools.ietf.org/html/draft-bryan-ftpext-hash-02

<a name='M-FluentFTP-FtpClient-GetHashAsync-System-String,System-Threading-CancellationToken-'></a>
### GetHashAsync(path,token)

Gets the hash of an object on the server using the currently selected hash algorithm asynchronously.

##### Returns

The hash of the file.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The file you want the server to compute the hash for |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [FluentFTP.FtpCommandException](#T-FluentFTP-FtpCommandException 'FluentFTP.FtpCommandException') | Thrown if the [HashAlgorithms](#P-FluentFTP-FtpClient-HashAlgorithms 'FluentFTP.FtpClient.HashAlgorithms') property is [NONE](#F-FluentFTP-FtpHashAlgorithm-NONE 'FluentFTP.FtpHashAlgorithm.NONE'), 
the remote path does not exist, or the command cannot be executed. |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | Path argument is null |
| [System.NotImplementedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.NotImplementedException 'System.NotImplementedException') | Thrown when an unknown hash algorithm type is returned by the server |

##### Remarks

Supported algorithms, if any, are available in the [HashAlgorithms](#P-FluentFTP-FtpClient-HashAlgorithms 'FluentFTP.FtpClient.HashAlgorithms')
property. You should confirm that it's not equal
to [NONE](#F-FluentFTP-FtpHashAlgorithm-NONE 'FluentFTP.FtpHashAlgorithm.NONE') before calling this method
otherwise the server trigger a [FtpCommandException](#T-FluentFTP-FtpCommandException 'FluentFTP.FtpCommandException')
due to a lack of support for the HASH command. You can
set the algorithm using the [SetHashAlgorithm](#M-FluentFTP-FtpClient-SetHashAlgorithm-FluentFTP-FtpHashAlgorithm- 'FluentFTP.FtpClient.SetHashAlgorithm(FluentFTP.FtpHashAlgorithm)') method and
you can query the server for the current hash algorithm
using the [GetHashAlgorithm](#M-FluentFTP-FtpClient-GetHashAlgorithm 'FluentFTP.FtpClient.GetHashAlgorithm') method.

This feature is experimental and based on the following draft:
http://tools.ietf.org/html/draft-bryan-ftpext-hash-02

<a name='M-FluentFTP-FtpClient-GetListing'></a>
### GetListing()

Gets a file listing from the server from the current working directory. Each [FtpListItem](#T-FluentFTP-FtpListItem 'FluentFTP.FtpListItem') object returned
contains information about the file that was able to be retrieved.

##### Returns

An array of FtpListItem objects

##### Remarks

If a [DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') property is equal to [MinValue](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime.MinValue 'System.DateTime.MinValue') then it means the 
date in question was not able to be retrieved. If the [Size](#F-FluentFTP-FtpListItem-Size 'FluentFTP.FtpListItem.Size') property
is equal to 0, then it means the size of the object could also not
be retrieved.

<a name='M-FluentFTP-FtpClient-GetListing-System-String-'></a>
### GetListing(path)

Gets a file listing from the server. Each [FtpListItem](#T-FluentFTP-FtpListItem 'FluentFTP.FtpListItem') object returned
contains information about the file that was able to be retrieved.

##### Returns

An array of FtpListItem objects

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The path of the directory to list |

##### Remarks

If a [DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') property is equal to [MinValue](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime.MinValue 'System.DateTime.MinValue') then it means the 
date in question was not able to be retrieved. If the [Size](#F-FluentFTP-FtpListItem-Size 'FluentFTP.FtpListItem.Size') property
is equal to 0, then it means the size of the object could also not
be retrieved.

<a name='M-FluentFTP-FtpClient-GetListing-System-String,FluentFTP-FtpListOption-'></a>
### GetListing(path,options)

Gets a file listing from the server. Each [FtpListItem](#T-FluentFTP-FtpListItem 'FluentFTP.FtpListItem') object returned
contains information about the file that was able to be retrieved.

##### Returns

An array of FtpListItem objects

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The path of the directory to list |
| options | [FluentFTP.FtpListOption](#T-FluentFTP-FtpListOption 'FluentFTP.FtpListOption') | Options that dictate how a list is performed and what information is gathered. |

##### Remarks

If a [DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') property is equal to [MinValue](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime.MinValue 'System.DateTime.MinValue') then it means the 
date in question was not able to be retrieved. If the [Size](#F-FluentFTP-FtpListItem-Size 'FluentFTP.FtpListItem.Size') property
is equal to 0, then it means the size of the object could also not
be retrieved.

<a name='M-FluentFTP-FtpClient-GetListingAsync-System-String,FluentFTP-FtpListOption,System-Threading-CancellationToken-'></a>
### GetListingAsync(path,options,token)

Gets a file listing from the server asynchronously. Each [FtpListItem](#T-FluentFTP-FtpListItem 'FluentFTP.FtpListItem') object returned
contains information about the file that was able to be retrieved.

##### Returns

An array of items retrieved in the listing

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The path to list |
| options | [FluentFTP.FtpListOption](#T-FluentFTP-FtpListOption 'FluentFTP.FtpListOption') | Options that dictate how the list operation is performed |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

##### Remarks

If a [DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') property is equal to [MinValue](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime.MinValue 'System.DateTime.MinValue') then it means the 
date in question was not able to be retrieved. If the [Size](#F-FluentFTP-FtpListItem-Size 'FluentFTP.FtpListItem.Size') property
is equal to 0, then it means the size of the object could also not
be retrieved.

<a name='M-FluentFTP-FtpClient-GetListingAsync-System-String,System-Threading-CancellationToken-'></a>
### GetListingAsync(path,token)

Gets a file listing from the server asynchronously. Each [FtpListItem](#T-FluentFTP-FtpListItem 'FluentFTP.FtpListItem') object returned
contains information about the file that was able to be retrieved.

##### Returns

An array of items retrieved in the listing

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The path to list |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

##### Remarks

If a [DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') property is equal to [MinValue](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime.MinValue 'System.DateTime.MinValue') then it means the 
date in question was not able to be retrieved. If the [Size](#F-FluentFTP-FtpListItem-Size 'FluentFTP.FtpListItem.Size') property
is equal to 0, then it means the size of the object could also not
be retrieved.

<a name='M-FluentFTP-FtpClient-GetListingAsync-System-Threading-CancellationToken-'></a>
### GetListingAsync()

Gets a file listing from the server asynchronously. Each [FtpListItem](#T-FluentFTP-FtpListItem 'FluentFTP.FtpListItem') object returned
contains information about the file that was able to be retrieved.

##### Returns

An array of items retrieved in the listing

##### Remarks

If a [DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') property is equal to [MinValue](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime.MinValue 'System.DateTime.MinValue') then it means the 
date in question was not able to be retrieved. If the [Size](#F-FluentFTP-FtpListItem-Size 'FluentFTP.FtpListItem.Size') property
is equal to 0, then it means the size of the object could also not
be retrieved.

<a name='M-FluentFTP-FtpClient-GetListingInternal-System-String,FluentFTP-FtpListOption,System-Boolean-'></a>
### GetListingInternal()

Get the records of a file listing and retry if temporary failure.

<a name='M-FluentFTP-FtpClient-GetListingInternalAsync-System-String,FluentFTP-FtpListOption,System-Boolean,System-Threading-CancellationToken-'></a>
### GetListingInternalAsync()

Get the records of a file listing and retry if temporary failure.

<a name='M-FluentFTP-FtpClient-GetListingRecursive-System-String,FluentFTP-FtpListOption-'></a>
### GetListingRecursive(path,options)

Recursive method of GetListing, to recurse through directories on servers that do not natively support recursion.
Automatically called by GetListing where required.
Uses flat recursion instead of head recursion.

##### Returns

An array of FtpListItem objects

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The path of the directory to list |
| options | [FluentFTP.FtpListOption](#T-FluentFTP-FtpListOption 'FluentFTP.FtpListOption') | Options that dictate how a list is performed and what information is gathered. |

<a name='M-FluentFTP-FtpClient-GetListingRecursiveAsync-System-String,FluentFTP-FtpListOption-'></a>
### GetListingRecursiveAsync(path,options)

Recursive method of GetListingAsync, to recurse through directories on servers that do not natively support recursion.
Automatically called by GetListingAsync where required.
Uses flat recursion instead of head recursion.

##### Returns

An array of FtpListItem objects

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The path of the directory to list |
| options | [FluentFTP.FtpListOption](#T-FluentFTP-FtpListOption 'FluentFTP.FtpListOption') | Options that dictate how a list is performed and what information is gathered. |

<a name='M-FluentFTP-FtpClient-GetLocalAddress-System-Net-IPAddress-'></a>
### GetLocalAddress(ip)

Returns the ip address to be sent to the server for the active connection

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ip | [System.Net.IPAddress](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Net.IPAddress 'System.Net.IPAddress') |  |

<a name='M-FluentFTP-FtpClient-GetMD5-System-String-'></a>
### GetMD5(path)

Gets the MD5 hash of the specified file using MD5. This is a non-standard extension
to the protocol and may or may not work. A FtpCommandException will be
thrown if the command fails.

##### Returns

Server response, presumably the MD5 hash.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Full or relative path to remote file |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [FluentFTP.FtpCommandException](#T-FluentFTP-FtpCommandException 'FluentFTP.FtpCommandException') | The command fails |

<a name='M-FluentFTP-FtpClient-GetMD5Async-System-String,System-Threading-CancellationToken-'></a>
### GetMD5Async(path,token)

Gets the MD5 hash of the specified file using MD5 asynchronously. This is a non-standard extension
to the protocol and may or may not work. A FtpCommandException will be
thrown if the command fails.

##### Returns

Server response, presumably the MD5 hash.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Full or relative path to remote file |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [FluentFTP.FtpCommandException](#T-FluentFTP-FtpCommandException 'FluentFTP.FtpCommandException') | The command fails |

<a name='M-FluentFTP-FtpClient-GetModifiedTime-System-String,FluentFTP-FtpDate-'></a>
### GetModifiedTime(path,type)

Gets the modified time of a remote file

##### Returns

The modified time, or [MinValue](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime.MinValue 'System.DateTime.MinValue') if there was a problem

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full path to the file |
| type | [FluentFTP.FtpDate](#T-FluentFTP-FtpDate 'FluentFTP.FtpDate') | Return the date in local timezone or UTC?  Use FtpDate.Original to disable timezone conversion. |

<a name='M-FluentFTP-FtpClient-GetModifiedTimeAsync-System-String,FluentFTP-FtpDate,System-Threading-CancellationToken-'></a>
### GetModifiedTimeAsync(path,type,token)

Gets the modified time of a remote file asynchronously

##### Returns

The modified time, or [MinValue](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime.MinValue 'System.DateTime.MinValue') if there was a problem

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full path to the file |
| type | [FluentFTP.FtpDate](#T-FluentFTP-FtpDate 'FluentFTP.FtpDate') | Return the date in local timezone or UTC?  Use FtpDate.Original to disable timezone conversion. |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

<a name='M-FluentFTP-FtpClient-GetNameListing'></a>
### GetNameListing()

Returns a file/directory listing using the NLST command.

##### Returns

A string array of file and directory names if any were returned.

<a name='M-FluentFTP-FtpClient-GetNameListing-System-String-'></a>
### GetNameListing(path)

Returns a file/directory listing using the NLST command.

##### Returns

A string array of file and directory names if any were returned.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The path of the directory to list |

<a name='M-FluentFTP-FtpClient-GetNameListingAsync-System-String,System-Threading-CancellationToken-'></a>
### GetNameListingAsync(path,token)

Returns a file/directory listing using the NLST command asynchronously

##### Returns

An array of file and directory names if any were returned.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The path of the directory to list |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

<a name='M-FluentFTP-FtpClient-GetNameListingAsync-System-Threading-CancellationToken-'></a>
### GetNameListingAsync()

Returns a file/directory listing using the NLST command asynchronously

##### Returns

An array of file and directory names if any were returned.

<a name='M-FluentFTP-FtpClient-GetObjectInfo-System-String,System-Boolean-'></a>
### GetObjectInfo(path,dateModified)

Returns information about a file system object. Returns null if the server response can't
be parsed or the server returns a failure completion code. The error for a failure
is logged with FtpTrace. No exception is thrown on error because that would negate
the usefulness of this method for checking for the existence of an object.

##### Returns

A FtpListItem object

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The path of the file or folder |
| dateModified | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Get the accurate modified date using another MDTM command |

<a name='M-FluentFTP-FtpClient-GetObjectInfoAsync-System-String,System-Boolean-'></a>
### GetObjectInfoAsync(path,dateModified)

Return information about a remote file system object asynchronously.

##### Returns

A [FtpListItem](#T-FluentFTP-FtpListItem 'FluentFTP.FtpListItem') if the command succeeded, or null if there was a problem.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Path of the item to retrieve information about |
| dateModified | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Get the accurate modified date using another MDTM command |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.InvalidOperationException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.InvalidOperationException 'System.InvalidOperationException') | Thrown if the server does not support this Capability |

##### Remarks

You should check the [Capabilities](#P-FluentFTP-FtpClient-Capabilities 'FluentFTP.FtpClient.Capabilities') property for the [MLSD](#F-FluentFTP-FtpCapability-MLSD 'FluentFTP.FtpCapability.MLSD') 
flag before calling this method. Failing to do so will result in an InvalidOperationException
being thrown when the server does not support machine listings. Returns null if the server response can't
be parsed or the server returns a failure completion code. The error for a failure
is logged with FtpTrace. No exception is thrown on error because that would negate
the usefulness of this method for checking for the existence of an object.

<a name='M-FluentFTP-FtpClient-GetPublicIP'></a>
### GetPublicIP()

Calculate you public internet IP using the ipify service. Returns null if cannot be calculated.

##### Returns

Public IP Address

<a name='M-FluentFTP-FtpClient-GetReply'></a>
### GetReply()

Retrieves a reply from the server. Do not execute this method
unless you are sure that a reply has been sent, i.e., you
executed a command. Doing so will cause the code to hang
indefinitely waiting for a server reply that is never coming.

##### Returns

FtpReply representing the response from the server

<a name='M-FluentFTP-FtpClient-GetReplyAsync-System-Threading-CancellationToken-'></a>
### GetReplyAsync()

Retrieves a reply from the server. Do not execute this method
unless you are sure that a reply has been sent, i.e., you
executed a command. Doing so will cause the code to hang
indefinitely waiting for a server reply that is never coming.

##### Returns

FtpReply representing the response from the server

<a name='M-FluentFTP-FtpClient-GetSubDirectoriesToUpload-System-String,System-String,System-Collections-Generic-List{FluentFTP-Rules-FtpRule},System-Collections-Generic-List{FluentFTP-FtpResult},System-String[]-'></a>
### GetSubDirectoriesToUpload()

Get a list of all the sub directories that need to be created within the main directory

<a name='M-FluentFTP-FtpClient-GetWorkingDirectory'></a>
### GetWorkingDirectory()

Gets the current working directory

##### Returns

The current working directory, ./ if the response couldn't be parsed.

<a name='M-FluentFTP-FtpClient-GetWorkingDirectoryAsync-System-Threading-CancellationToken-'></a>
### GetWorkingDirectoryAsync()

Gets the current working directory asynchronously

##### Returns

The current working directory, ./ if the response couldn't be parsed.

<a name='M-FluentFTP-FtpClient-GetXCRC-System-String-'></a>
### GetXCRC(path)

Get the CRC value of the specified file. This is a non-standard extension of the protocol 
and may throw a FtpCommandException if the server does not support it.

##### Returns

The response from the server, typically the XCRC value. FtpCommandException thrown on error

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The path of the file you'd like the server to compute the CRC value for. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [FluentFTP.FtpCommandException](#T-FluentFTP-FtpCommandException 'FluentFTP.FtpCommandException') | The command fails |

<a name='M-FluentFTP-FtpClient-GetXCRCAsync-System-String,System-Threading-CancellationToken-'></a>
### GetXCRCAsync(path,token)

Gets the CRC hash of the specified file using XCRC asynchronously. This is a non-standard extension
to the protocol and may or may not work. A FtpCommandException will be
thrown if the command fails.

##### Returns

Server response, presumably the CRC hash.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Full or relative path to remote file |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [FluentFTP.FtpCommandException](#T-FluentFTP-FtpCommandException 'FluentFTP.FtpCommandException') | The command fails |

<a name='M-FluentFTP-FtpClient-GetXMD5-System-String-'></a>
### GetXMD5(path)

Gets the MD5 hash of the specified file using XMD5. This is a non-standard extension
to the protocol and may or may not work. A FtpCommandException will be
thrown if the command fails.

##### Returns

Server response, presumably the MD5 hash.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Full or relative path to remote file |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [FluentFTP.FtpCommandException](#T-FluentFTP-FtpCommandException 'FluentFTP.FtpCommandException') | The command fails |

<a name='M-FluentFTP-FtpClient-GetXMD5Async-System-String,System-Threading-CancellationToken-'></a>
### GetXMD5Async(path,token)

Gets the MD5 hash of the specified file using XMD5 asynchronously. This is a non-standard extension
to the protocol and may or may not work. A FtpCommandException will be
thrown if the command fails.

##### Returns

Server response, presumably the MD5 hash.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Full or relative path to remote file |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [FluentFTP.FtpCommandException](#T-FluentFTP-FtpCommandException 'FluentFTP.FtpCommandException') | The command fails |

<a name='M-FluentFTP-FtpClient-GetXSHA1-System-String-'></a>
### GetXSHA1(path)

Gets the SHA-1 hash of the specified file using XSHA1. This is a non-standard extension
to the protocol and may or may not work. A FtpCommandException will be
thrown if the command fails.

##### Returns

Server response, presumably the SHA-1 hash.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Full or relative path to remote file |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [FluentFTP.FtpCommandException](#T-FluentFTP-FtpCommandException 'FluentFTP.FtpCommandException') | The command fails |

<a name='M-FluentFTP-FtpClient-GetXSHA1Async-System-String,System-Threading-CancellationToken-'></a>
### GetXSHA1Async(path,token)

Gets the SHA-1 hash of the specified file using XSHA1 asynchronously. This is a non-standard extension
to the protocol and may or may not work. A FtpCommandException will be
thrown if the command fails.

##### Returns

Server response, presumably the SHA-1 hash.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Full or relative path to remote file |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [FluentFTP.FtpCommandException](#T-FluentFTP-FtpCommandException 'FluentFTP.FtpCommandException') | The command fails |

<a name='M-FluentFTP-FtpClient-GetXSHA256-System-String-'></a>
### GetXSHA256(path)

Gets the SHA-256 hash of the specified file using XSHA256. This is a non-standard extension
to the protocol and may or may not work. A FtpCommandException will be
thrown if the command fails.

##### Returns

Server response, presumably the SHA-256 hash.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Full or relative path to remote file |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [FluentFTP.FtpCommandException](#T-FluentFTP-FtpCommandException 'FluentFTP.FtpCommandException') | The command fails |

<a name='M-FluentFTP-FtpClient-GetXSHA256Async-System-String,System-Threading-CancellationToken-'></a>
### GetXSHA256Async(path,token)

Gets the SHA-256 hash of the specified file using XSHA256 asynchronously. This is a non-standard extension
to the protocol and may or may not work. A FtpCommandException will be
thrown if the command fails.

##### Returns

Server response, presumably the SHA-256 hash.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Full or relative path to remote file |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [FluentFTP.FtpCommandException](#T-FluentFTP-FtpCommandException 'FluentFTP.FtpCommandException') | The command fails |

<a name='M-FluentFTP-FtpClient-GetXSHA512-System-String-'></a>
### GetXSHA512(path)

Gets the SHA-512 hash of the specified file using XSHA512. This is a non-standard extension
to the protocol and may or may not work. A FtpCommandException will be
thrown if the command fails.

##### Returns

Server response, presumably the SHA-512 hash.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Full or relative path to remote file |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [FluentFTP.FtpCommandException](#T-FluentFTP-FtpCommandException 'FluentFTP.FtpCommandException') | The command fails |

<a name='M-FluentFTP-FtpClient-GetXSHA512Async-System-String,System-Threading-CancellationToken-'></a>
### GetXSHA512Async(path,token)

Gets the SHA-512 hash of the specified file using XSHA512 asynchronously. This is a non-standard extension
to the protocol and may or may not work. A FtpCommandException will be
thrown if the command fails.

##### Returns

Server response, presumably the SHA-512 hash.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Full or relative path to remote file |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [FluentFTP.FtpCommandException](#T-FluentFTP-FtpCommandException 'FluentFTP.FtpCommandException') | The command fails |

<a name='M-FluentFTP-FtpClient-Handshake'></a>
### Handshake()

Called during Connect(). Typically extended by FTP proxies.

<a name='M-FluentFTP-FtpClient-HandshakeAsync-System-Threading-CancellationToken-'></a>
### HandshakeAsync()

Called during [](#!-ConnectAsync-- 'ConnectAsync()'). Typically extended by FTP proxies.

<a name='M-FluentFTP-FtpClient-HasFeature-FluentFTP-FtpCapability-'></a>
### HasFeature(cap)

Performs a bitwise and to check if the specified
flag is set on the [Capabilities](#P-FluentFTP-FtpClient-Capabilities 'FluentFTP.FtpClient.Capabilities') property.

##### Returns

True if the feature was found, false otherwise

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| cap | [FluentFTP.FtpCapability](#T-FluentFTP-FtpCapability 'FluentFTP.FtpCapability') | The [FtpCapability](#T-FluentFTP-FtpCapability 'FluentFTP.FtpCapability') to check for |

<a name='M-FluentFTP-FtpClient-IsProxy'></a>
### IsProxy()

Checks if this FTP/FTPS connection is made through a proxy.

<a name='M-FluentFTP-FtpClient-LogFunc-System-String,System-Object[]-'></a>
### LogFunc(function,args)

Log a function call with relevant arguments

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| function | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The name of the API function |
| args | [System.Object[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object[] 'System.Object[]') | The args passed to the function |

<a name='M-FluentFTP-FtpClient-LogLine-FluentFTP-FtpTraceLevel,System-String-'></a>
### LogLine(eventType,message)

Log a message

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| eventType | [FluentFTP.FtpTraceLevel](#T-FluentFTP-FtpTraceLevel 'FluentFTP.FtpTraceLevel') | The type of tracing event |
| message | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The message to write |

<a name='M-FluentFTP-FtpClient-LogStatus-FluentFTP-FtpTraceLevel,System-String-'></a>
### LogStatus(eventType,message)

Log a message, adding an automatic prefix to the message based on the \`eventType\`

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| eventType | [FluentFTP.FtpTraceLevel](#T-FluentFTP-FtpTraceLevel 'FluentFTP.FtpTraceLevel') | The type of tracing event |
| message | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The message to write |

<a name='M-FluentFTP-FtpClient-MoveDirectory-System-String,System-String,FluentFTP-FtpRemoteExists-'></a>
### MoveDirectory(path,dest,existsMode)

Moves a directory on the remote file system from one directory to another.
Always checks if the source directory exists. Checks if the dest directory exists based on the \`existsMode\` parameter.
Only throws exceptions for critical errors.

##### Returns

Whether the directory was moved

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the object |
| dest | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The new full or relative path including the new name of the object |
| existsMode | [FluentFTP.FtpRemoteExists](#T-FluentFTP-FtpRemoteExists 'FluentFTP.FtpRemoteExists') | Should we check if the dest directory exists? And if it does should we overwrite/skip the operation? |

<a name='M-FluentFTP-FtpClient-MoveDirectoryAsync-System-String,System-String,FluentFTP-FtpRemoteExists,System-Threading-CancellationToken-'></a>
### MoveDirectoryAsync(path,dest,existsMode,token)

Moves a directory asynchronously on the remote file system from one directory to another.
Always checks if the source directory exists. Checks if the dest directory exists based on the \`existsMode\` parameter.
Only throws exceptions for critical errors.

##### Returns

Whether the directory was moved

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the object |
| dest | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The new full or relative path including the new name of the object |
| existsMode | [FluentFTP.FtpRemoteExists](#T-FluentFTP-FtpRemoteExists 'FluentFTP.FtpRemoteExists') | Should we check if the dest directory exists? And if it does should we overwrite/skip the operation? |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

<a name='M-FluentFTP-FtpClient-MoveFile-System-String,System-String,FluentFTP-FtpRemoteExists-'></a>
### MoveFile(path,dest,existsMode)

Moves a file on the remote file system from one directory to another.
Always checks if the source file exists. Checks if the dest file exists based on the \`existsMode\` parameter.
Only throws exceptions for critical errors.

##### Returns

Whether the file was moved

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the object |
| dest | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The new full or relative path including the new name of the object |
| existsMode | [FluentFTP.FtpRemoteExists](#T-FluentFTP-FtpRemoteExists 'FluentFTP.FtpRemoteExists') | Should we check if the dest file exists? And if it does should we overwrite/skip the operation? |

<a name='M-FluentFTP-FtpClient-MoveFileAsync-System-String,System-String,FluentFTP-FtpRemoteExists,System-Threading-CancellationToken-'></a>
### MoveFileAsync(path,dest,existsMode,token)

Moves a file asynchronously on the remote file system from one directory to another.
Always checks if the source file exists. Checks if the dest file exists based on the \`existsMode\` parameter.
Only throws exceptions for critical errors.

##### Returns

Whether the file was moved

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the object |
| dest | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The new full or relative path including the new name of the object |
| existsMode | [FluentFTP.FtpRemoteExists](#T-FluentFTP-FtpRemoteExists 'FluentFTP.FtpRemoteExists') | Should we check if the dest file exists? And if it does should we overwrite/skip the operation? |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

<a name='M-FluentFTP-FtpClient-Noop'></a>
### Noop()

Sends the NOOP command according to [NoopInterval](#P-FluentFTP-FtpClient-NoopInterval 'FluentFTP.FtpClient.NoopInterval') (effectively a no-op if 0).
Please call [GetReply](#M-FluentFTP-FtpClient-GetReply 'FluentFTP.FtpClient.GetReply') as needed to read the "OK" command sent by the server and prevent stale data on the socket.
Note that response is not guaranteed by all FTP servers when sent during file transfers.

##### Returns

true if NOOP command was sent

<a name='M-FluentFTP-FtpClient-NoopAsync-System-Threading-CancellationToken-'></a>
### NoopAsync(token)

Sends the NOOP command according to [NoopInterval](#P-FluentFTP-FtpClient-NoopInterval 'FluentFTP.FtpClient.NoopInterval') (effectively a no-op if 0).
Please call [GetReplyAsync](#M-FluentFTP-FtpClient-GetReplyAsync-System-Threading-CancellationToken- 'FluentFTP.FtpClient.GetReplyAsync(System.Threading.CancellationToken)') as needed to read the "OK" command sent by the server and prevent stale data on the socket.
Note that response is not guaranteed by all FTP servers when sent during file transfers.

##### Returns

true if NOOP command was sent

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') |  |

<a name='M-FluentFTP-FtpClient-OnValidateCertficate-FluentFTP-FtpSslValidationEventArgs-'></a>
### OnValidateCertficate(e)

Fires the SSL validation event

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| e | [FluentFTP.FtpSslValidationEventArgs](#T-FluentFTP-FtpSslValidationEventArgs 'FluentFTP.FtpSslValidationEventArgs') | Event Args |

<a name='M-FluentFTP-FtpClient-OpenActiveDataStream-FluentFTP-FtpDataConnectionType,System-String,System-Int64-'></a>
### OpenActiveDataStream(type,command,restart)

Opens the specified type of active data stream

##### Returns

A data stream ready to be used

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| type | [FluentFTP.FtpDataConnectionType](#T-FluentFTP-FtpDataConnectionType 'FluentFTP.FtpDataConnectionType') | Type of passive data stream to open |
| command | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The command to execute that requires a data stream |
| restart | [System.Int64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int64 'System.Int64') | Restart location in bytes for file transfer |

<a name='M-FluentFTP-FtpClient-OpenActiveDataStreamAsync-FluentFTP-FtpDataConnectionType,System-String,System-Int64,System-Threading-CancellationToken-'></a>
### OpenActiveDataStreamAsync(type,command,restart,token)

Opens the specified type of active data stream

##### Returns

A data stream ready to be used

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| type | [FluentFTP.FtpDataConnectionType](#T-FluentFTP-FtpDataConnectionType 'FluentFTP.FtpDataConnectionType') | Type of passive data stream to open |
| command | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The command to execute that requires a data stream |
| restart | [System.Int64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int64 'System.Int64') | Restart location in bytes for file transfer |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

<a name='M-FluentFTP-FtpClient-OpenAppend-System-String-'></a>
### OpenAppend(path)

Opens the specified file for appending. Please call GetReply() after you have successfully transfered the file to read the "OK" command sent by the server and prevent stale data on the socket.

##### Returns

A stream for writing to the file on the server

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the file to be opened |

<a name='M-FluentFTP-FtpClient-OpenAppend-System-String,FluentFTP-FtpDataType-'></a>
### OpenAppend(path,type)

Opens the specified file for appending. Please call GetReply() after you have successfully transfered the file to read the "OK" command sent by the server and prevent stale data on the socket.

##### Returns

A stream for writing to the file on the server

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the file to be opened |
| type | [FluentFTP.FtpDataType](#T-FluentFTP-FtpDataType 'FluentFTP.FtpDataType') | ASCII/Binary |

<a name='M-FluentFTP-FtpClient-OpenAppend-System-String,FluentFTP-FtpDataType,System-Boolean-'></a>
### OpenAppend(path,type,checkIfFileExists)

Opens the specified file for appending. Please call GetReply() after you have successfully transfered the file to read the "OK" command sent by the server and prevent stale data on the socket.

##### Returns

A stream for writing to the file on the server

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the file to be opened |
| type | [FluentFTP.FtpDataType](#T-FluentFTP-FtpDataType 'FluentFTP.FtpDataType') | ASCII/Binary |
| checkIfFileExists | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Only set this to false if you are SURE that the file does not exist. If true, it reads the file size and saves it into the stream length. |

<a name='M-FluentFTP-FtpClient-OpenAppendAsync-System-String,FluentFTP-FtpDataType,System-Boolean,System-Threading-CancellationToken-'></a>
### OpenAppendAsync(path,type,checkIfFileExists,token)

Opens the specified file to be appended asynchronously

##### Returns

A stream for writing to the file on the server

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Full or relative path of the file |
| type | [FluentFTP.FtpDataType](#T-FluentFTP-FtpDataType 'FluentFTP.FtpDataType') | ASCII/Binary |
| checkIfFileExists | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Only set this to false if you are SURE that the file does not exist. If true, it reads the file size and saves it into the stream length. |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

<a name='M-FluentFTP-FtpClient-OpenAppendAsync-System-String,FluentFTP-FtpDataType,System-Threading-CancellationToken-'></a>
### OpenAppendAsync(path,type,token)

Opens the specified file to be appended asynchronously

##### Returns

A stream for writing to the file on the server

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Full or relative path of the file |
| type | [FluentFTP.FtpDataType](#T-FluentFTP-FtpDataType 'FluentFTP.FtpDataType') | ASCII/Binary |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

<a name='M-FluentFTP-FtpClient-OpenAppendAsync-System-String,System-Threading-CancellationToken-'></a>
### OpenAppendAsync(path,token)

Opens the specified file to be appended asynchronously

##### Returns

A stream for writing to the file on the server

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Full or relative path of the file |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

<a name='M-FluentFTP-FtpClient-OpenDataStream-System-String,System-Int64-'></a>
### OpenDataStream(command,restart)

Opens a data stream.

##### Returns

The data stream.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| command | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The command to execute that requires a data stream |
| restart | [System.Int64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int64 'System.Int64') | Restart location in bytes for file transfer |

<a name='M-FluentFTP-FtpClient-OpenDataStreamAsync-System-String,System-Int64,System-Threading-CancellationToken-'></a>
### OpenDataStreamAsync(command,restart,token)

Opens a data stream.

##### Returns

The data stream.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| command | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The command to execute that requires a data stream |
| restart | [System.Int64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int64 'System.Int64') | Restart location in bytes for file transfer |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

<a name='M-FluentFTP-FtpClient-OpenPassiveDataStream-FluentFTP-FtpDataConnectionType,System-String,System-Int64-'></a>
### OpenPassiveDataStream(type,command,restart)

Opens the specified type of passive data stream

##### Returns

A data stream ready to be used

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| type | [FluentFTP.FtpDataConnectionType](#T-FluentFTP-FtpDataConnectionType 'FluentFTP.FtpDataConnectionType') | Type of passive data stream to open |
| command | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The command to execute that requires a data stream |
| restart | [System.Int64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int64 'System.Int64') | Restart location in bytes for file transfer |

<a name='M-FluentFTP-FtpClient-OpenPassiveDataStreamAsync-FluentFTP-FtpDataConnectionType,System-String,System-Int64,System-Threading-CancellationToken-'></a>
### OpenPassiveDataStreamAsync(type,command,restart)

Opens the specified type of passive data stream

##### Returns

A data stream ready to be used

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| type | [FluentFTP.FtpDataConnectionType](#T-FluentFTP-FtpDataConnectionType 'FluentFTP.FtpDataConnectionType') | Type of passive data stream to open |
| command | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The command to execute that requires a data stream |
| restart | [System.Int64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int64 'System.Int64') | Restart location in bytes for file transfer |

<a name='M-FluentFTP-FtpClient-OpenRead-System-String-'></a>
### OpenRead(path)

Opens the specified file for reading

##### Returns

A stream for reading the file on the server

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path of the file |

<a name='M-FluentFTP-FtpClient-OpenRead-System-String,FluentFTP-FtpDataType-'></a>
### OpenRead(path,type)

Opens the specified file for reading

##### Returns

A stream for reading the file on the server

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path of the file |
| type | [FluentFTP.FtpDataType](#T-FluentFTP-FtpDataType 'FluentFTP.FtpDataType') | ASCII/Binary |

<a name='M-FluentFTP-FtpClient-OpenRead-System-String,FluentFTP-FtpDataType,System-Boolean-'></a>
### OpenRead(path,type,checkIfFileExists)

Opens the specified file for reading

##### Returns

A stream for reading the file on the server

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path of the file |
| type | [FluentFTP.FtpDataType](#T-FluentFTP-FtpDataType 'FluentFTP.FtpDataType') | ASCII/Binary |
| checkIfFileExists | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Only set this to false if you are SURE that the file does not exist. If true, it reads the file size and saves it into the stream length. |

<a name='M-FluentFTP-FtpClient-OpenRead-System-String,FluentFTP-FtpDataType,System-Int64-'></a>
### OpenRead(path,type,restart)

Opens the specified file for reading

##### Returns

A stream for reading the file on the server

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path of the file |
| type | [FluentFTP.FtpDataType](#T-FluentFTP-FtpDataType 'FluentFTP.FtpDataType') | ASCII/Binary |
| restart | [System.Int64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int64 'System.Int64') | Resume location |

<a name='M-FluentFTP-FtpClient-OpenRead-System-String,System-Int64-'></a>
### OpenRead(path,restart)

Opens the specified file for reading

##### Returns

A stream for reading the file on the server

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path of the file |
| restart | [System.Int64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int64 'System.Int64') | Resume location |

<a name='M-FluentFTP-FtpClient-OpenRead-System-String,System-Int64,System-Boolean-'></a>
### OpenRead(path,restart,checkIfFileExists)

Opens the specified file for reading

##### Returns

A stream for reading the file on the server

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path of the file |
| restart | [System.Int64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int64 'System.Int64') | Resume location |
| checkIfFileExists | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Only set this to false if you are SURE that the file does not exist. If true, it reads the file size and saves it into the stream length. |

<a name='M-FluentFTP-FtpClient-OpenRead-System-String,FluentFTP-FtpDataType,System-Int64,System-Boolean-'></a>
### OpenRead(path,type,restart,checkIfFileExists)

Opens the specified file for reading

##### Returns

A stream for reading the file on the server

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path of the file |
| type | [FluentFTP.FtpDataType](#T-FluentFTP-FtpDataType 'FluentFTP.FtpDataType') | ASCII/Binary |
| restart | [System.Int64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int64 'System.Int64') | Resume location |
| checkIfFileExists | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Only set this to false if you are SURE that the file does not exist. If true, it reads the file size and saves it into the stream length. |

<a name='M-FluentFTP-FtpClient-OpenReadAsync-System-String,FluentFTP-FtpDataType,System-Int64,System-Boolean,System-Threading-CancellationToken-'></a>
### OpenReadAsync(path,type,restart,checkIfFileExists,token)

Opens the specified file for reading asynchronously

##### Returns

A stream for reading the file on the server

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path of the file |
| type | [FluentFTP.FtpDataType](#T-FluentFTP-FtpDataType 'FluentFTP.FtpDataType') | ASCII/Binary |
| restart | [System.Int64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int64 'System.Int64') | Resume location |
| checkIfFileExists | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Only set this to false if you are SURE that the file does not exist. If true, it reads the file size and saves it into the stream length. |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

<a name='M-FluentFTP-FtpClient-OpenReadAsync-System-String,FluentFTP-FtpDataType,System-Int64,System-Threading-CancellationToken-'></a>
### OpenReadAsync(path,type,restart,token)

Opens the specified file for reading asynchronously

##### Returns

A readable stream of the remote file

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path of the file |
| type | [FluentFTP.FtpDataType](#T-FluentFTP-FtpDataType 'FluentFTP.FtpDataType') | ASCII/Binary |
| restart | [System.Int64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int64 'System.Int64') | Resume location |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

<a name='M-FluentFTP-FtpClient-OpenReadAsync-System-String,FluentFTP-FtpDataType,System-Threading-CancellationToken-'></a>
### OpenReadAsync(path,type,token)

Opens the specified file for reading asynchronously

##### Returns

A readable stream of the remote file

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path of the file |
| type | [FluentFTP.FtpDataType](#T-FluentFTP-FtpDataType 'FluentFTP.FtpDataType') | ASCII/Binary |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

<a name='M-FluentFTP-FtpClient-OpenReadAsync-System-String,System-Int64,System-Threading-CancellationToken-'></a>
### OpenReadAsync(path,restart,token)

Opens the specified file for reading asynchronously

##### Returns

A readable stream of the remote file

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path of the file |
| restart | [System.Int64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int64 'System.Int64') | Resume location |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

<a name='M-FluentFTP-FtpClient-OpenReadAsync-System-String,System-Threading-CancellationToken-'></a>
### OpenReadAsync(path,token,token)

Opens the specified file for reading asynchronously

##### Returns

A readable stream of the remote file

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path of the file |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

<a name='M-FluentFTP-FtpClient-OpenWrite-System-String-'></a>
### OpenWrite(path)

Opens the specified file for writing. Please call GetReply() after you have successfully transfered the file to read the "OK" command sent by the server and prevent stale data on the socket.

##### Returns

A stream for writing to the file on the server

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Full or relative path of the file |

<a name='M-FluentFTP-FtpClient-OpenWrite-System-String,FluentFTP-FtpDataType-'></a>
### OpenWrite(path,type)

Opens the specified file for writing. Please call GetReply() after you have successfully transfered the file to read the "OK" command sent by the server and prevent stale data on the socket.

##### Returns

A stream for writing to the file on the server

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Full or relative path of the file |
| type | [FluentFTP.FtpDataType](#T-FluentFTP-FtpDataType 'FluentFTP.FtpDataType') | ASCII/Binary |

<a name='M-FluentFTP-FtpClient-OpenWrite-System-String,FluentFTP-FtpDataType,System-Boolean-'></a>
### OpenWrite(path,type,checkIfFileExists)

Opens the specified file for writing. Please call GetReply() after you have successfully transfered the file to read the "OK" command sent by the server and prevent stale data on the socket.

##### Returns

A stream for writing to the file on the server

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Full or relative path of the file |
| type | [FluentFTP.FtpDataType](#T-FluentFTP-FtpDataType 'FluentFTP.FtpDataType') | ASCII/Binary |
| checkIfFileExists | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Only set this to false if you are SURE that the file does not exist. If true, it reads the file size and saves it into the stream length. |

<a name='M-FluentFTP-FtpClient-OpenWriteAsync-System-String,FluentFTP-FtpDataType,System-Boolean,System-Threading-CancellationToken-'></a>
### OpenWriteAsync(path,type,checkIfFileExists,token)

Opens the specified file for writing. Please call GetReply() after you have successfully transfered the file to read the "OK" command sent by the server and prevent stale data on the socket.

##### Returns

A stream for writing to the file on the server

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Full or relative path of the file |
| type | [FluentFTP.FtpDataType](#T-FluentFTP-FtpDataType 'FluentFTP.FtpDataType') | ASCII/Binary |
| checkIfFileExists | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Only set this to false if you are SURE that the file does not exist. If true, it reads the file size and saves it into the stream length. |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

<a name='M-FluentFTP-FtpClient-OpenWriteAsync-System-String,FluentFTP-FtpDataType,System-Threading-CancellationToken-'></a>
### OpenWriteAsync(path,type,token)

Opens the specified file for writing. Please call GetReply() after you have successfully transfered the file to read the "OK" command sent by the server and prevent stale data on the socket. asynchronously

##### Returns

A stream for writing to the file on the server

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Full or relative path of the file |
| type | [FluentFTP.FtpDataType](#T-FluentFTP-FtpDataType 'FluentFTP.FtpDataType') | ASCII/Binary |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

<a name='M-FluentFTP-FtpClient-OpenWriteAsync-System-String,System-Threading-CancellationToken-'></a>
### OpenWriteAsync(path,token,token)

Opens the specified file for writing. Please call GetReply() after you have successfully transfered the file to read the "OK" command sent by the server and prevent stale data on the socket. asynchronously

##### Returns

A stream for writing to the file on the server

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Full or relative path of the file |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

<a name='M-FluentFTP-FtpClient-ReadStaleData-System-Boolean,System-Boolean,System-Boolean-'></a>
### ReadStaleData(closeStream,evenEncrypted,traceData)

Data shouldn't be on the socket, if it is it probably
means we've been disconnected. Read and discard
whatever is there and close the connection (optional).

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| closeStream | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | close the connection? |
| evenEncrypted | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | even read encrypted data? |
| traceData | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | trace data to logs? |

<a name='M-FluentFTP-FtpClient-ReadStaleDataAsync-System-Boolean,System-Boolean,System-Boolean,System-Threading-CancellationToken-'></a>
### ReadStaleDataAsync(closeStream,evenEncrypted,traceData,token)

Data shouldn't be on the socket, if it is it probably
means we've been disconnected. Read and discard
whatever is there and close the connection (optional).

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| closeStream | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | close the connection? |
| evenEncrypted | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | even read encrypted data? |
| traceData | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | trace data to logs? |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

<a name='M-FluentFTP-FtpClient-Rename-System-String,System-String-'></a>
### Rename(path,dest)

Renames an object on the remote file system.
Low level method that should NOT be used in most cases. Prefer MoveFile() and MoveDirectory().
Throws exceptions if the file does not exist, or if the destination file already exists.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the object |
| dest | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The new full or relative path including the new name of the object |

<a name='M-FluentFTP-FtpClient-RenameAsync-System-String,System-String,System-Threading-CancellationToken-'></a>
### RenameAsync(path,dest,token)

Renames an object on the remote file system asynchronously.
Low level method that should NOT be used in most cases. Prefer MoveFile() and MoveDirectory().
Throws exceptions if the file does not exist, or if the destination file already exists.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the object |
| dest | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The new full or relative path including the new name of the object |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

<a name='M-FluentFTP-FtpClient-ReportProgress-System-IProgress{FluentFTP-FtpProgress},System-Int64,System-Int64,System-Int64,System-TimeSpan-'></a>
### ReportProgress()

Sends progress to the user, either a value between 0-100 indicating percentage complete, or -1 for indeterminate.

<a name='M-FluentFTP-FtpClient-ReportProgress-System-Action{FluentFTP-FtpProgress},System-Int64,System-Int64,System-Int64,System-TimeSpan-'></a>
### ReportProgress()

Sends progress to the user, either a value between 0-100 indicating percentage complete, or -1 for indeterminate.

<a name='M-FluentFTP-FtpClient-ResetStateFlags'></a>
### ResetStateFlags()

These flags must be reset every time we connect, to allow for users to connect to
different FTP servers with the same client object.

<a name='M-FluentFTP-FtpClient-SetDataType-FluentFTP-FtpDataType-'></a>
### SetDataType(type)

Sets the data type of information sent over the data stream

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| type | [FluentFTP.FtpDataType](#T-FluentFTP-FtpDataType 'FluentFTP.FtpDataType') | ASCII/Binary |

<a name='M-FluentFTP-FtpClient-SetDataTypeAsync-FluentFTP-FtpDataType,System-Threading-CancellationToken-'></a>
### SetDataTypeAsync(type,token)

Sets the data type of information sent over the data stream asynchronously

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| type | [FluentFTP.FtpDataType](#T-FluentFTP-FtpDataType 'FluentFTP.FtpDataType') | ASCII/Binary |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

<a name='M-FluentFTP-FtpClient-SetDataTypeNoLock-FluentFTP-FtpDataType-'></a>
### SetDataTypeNoLock(type)

Internal method that handles actually setting the data type.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| type | [FluentFTP.FtpDataType](#T-FluentFTP-FtpDataType 'FluentFTP.FtpDataType') | ASCII/Binary. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [FluentFTP.FtpCommandException](#T-FluentFTP-FtpCommandException 'FluentFTP.FtpCommandException') | Thrown when a FTP Command error condition occurs. |
| [FluentFTP.FtpException](#T-FluentFTP-FtpException 'FluentFTP.FtpException') | Thrown when a FTP error condition occurs. |

##### Remarks

This method doesn't do any locking to prevent recursive lock scenarios.  Callers must do their own locking.

<a name='M-FluentFTP-FtpClient-SetDataTypeNoLockAsync-FluentFTP-FtpDataType,System-Threading-CancellationToken-'></a>
### SetDataTypeNoLockAsync(type,token)

Sets the data type of information sent over the data stream asynchronously

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| type | [FluentFTP.FtpDataType](#T-FluentFTP-FtpDataType 'FluentFTP.FtpDataType') | ASCII/Binary |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

<a name='M-FluentFTP-FtpClient-SetFilePermissions-System-String,System-Int32-'></a>
### SetFilePermissions(path,permissions)

Modify the permissions of the given file/folder.
Only works on *NIX systems, and not on Windows/IIS servers.
Only works if the FTP server supports the SITE CHMOD command
(requires the CHMOD extension to be installed and enabled).
Throws FtpCommandException if there is an issue.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the item |
| permissions | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The permissions in CHMOD format |

<a name='M-FluentFTP-FtpClient-SetFilePermissions-System-String,FluentFTP-FtpPermission,FluentFTP-FtpPermission,FluentFTP-FtpPermission-'></a>
### SetFilePermissions(path,owner,group,other)

Modify the permissions of the given file/folder.
Only works on *NIX systems, and not on Windows/IIS servers.
Only works if the FTP server supports the SITE CHMOD command
(requires the CHMOD extension to be installed and enabled).
Throws FtpCommandException if there is an issue.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the item |
| owner | [FluentFTP.FtpPermission](#T-FluentFTP-FtpPermission 'FluentFTP.FtpPermission') | The owner permissions |
| group | [FluentFTP.FtpPermission](#T-FluentFTP-FtpPermission 'FluentFTP.FtpPermission') | The group permissions |
| other | [FluentFTP.FtpPermission](#T-FluentFTP-FtpPermission 'FluentFTP.FtpPermission') | The other permissions |

<a name='M-FluentFTP-FtpClient-SetFilePermissionsAsync-System-String,System-Int32,System-Threading-CancellationToken-'></a>
### SetFilePermissionsAsync(path,permissions,token)

Modify the permissions of the given file/folder.
Only works on *NIX systems, and not on Windows/IIS servers.
Only works if the FTP server supports the SITE CHMOD command
(requires the CHMOD extension to be installed and enabled).
Throws FtpCommandException if there is an issue.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the item |
| permissions | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The permissions in CHMOD format |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

<a name='M-FluentFTP-FtpClient-SetFilePermissionsAsync-System-String,FluentFTP-FtpPermission,FluentFTP-FtpPermission,FluentFTP-FtpPermission,System-Threading-CancellationToken-'></a>
### SetFilePermissionsAsync(path,owner,group,other,token)

Modify the permissions of the given file/folder.
Only works on *NIX systems, and not on Windows/IIS servers.
Only works if the FTP server supports the SITE CHMOD command
(requires the CHMOD extension to be installed and enabled).
Throws FtpCommandException if there is an issue.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the item |
| owner | [FluentFTP.FtpPermission](#T-FluentFTP-FtpPermission 'FluentFTP.FtpPermission') | The owner permissions |
| group | [FluentFTP.FtpPermission](#T-FluentFTP-FtpPermission 'FluentFTP.FtpPermission') | The group permissions |
| other | [FluentFTP.FtpPermission](#T-FluentFTP-FtpPermission 'FluentFTP.FtpPermission') | The other permissions |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

<a name='M-FluentFTP-FtpClient-SetHashAlgorithm-FluentFTP-FtpHashAlgorithm-'></a>
### SetHashAlgorithm(type)

Sets the hash algorithm on the server to use for the HASH command.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| type | [FluentFTP.FtpHashAlgorithm](#T-FluentFTP-FtpHashAlgorithm 'FluentFTP.FtpHashAlgorithm') | Hash Algorithm |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.NotImplementedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.NotImplementedException 'System.NotImplementedException') | Thrown if the selected algorithm is not available on the server |

##### Remarks

If you specify an algorithm not listed in [HashAlgorithms](#P-FluentFTP-FtpClient-HashAlgorithms 'FluentFTP.FtpClient.HashAlgorithms')
a [NotImplementedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.NotImplementedException 'System.NotImplementedException') will be thrown
so be sure to query that list of Flags before
selecting a hash algorithm. Support for the
HASH command is experimental. Please see
the following link for more details:
http://tools.ietf.org/html/draft-bryan-ftpext-hash-02

<a name='M-FluentFTP-FtpClient-SetHashAlgorithmAsync-FluentFTP-FtpHashAlgorithm-'></a>
### SetHashAlgorithmAsync(type)

Sets the hash algorithm on the server to be used with the HASH command asynchronously.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| type | [FluentFTP.FtpHashAlgorithm](#T-FluentFTP-FtpHashAlgorithm 'FluentFTP.FtpHashAlgorithm') | Hash algorithm to use |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.NotImplementedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.NotImplementedException 'System.NotImplementedException') | Thrown if the selected algorithm is not available on the server |

<a name='M-FluentFTP-FtpClient-SetModifiedTime-System-String,System-DateTime,FluentFTP-FtpDate-'></a>
### SetModifiedTime(path,date,type)

Changes the modified time of a remote file

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full path to the file |
| date | [System.DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') | The new modified date/time value |
| type | [FluentFTP.FtpDate](#T-FluentFTP-FtpDate 'FluentFTP.FtpDate') | Is the date provided in local timezone or UTC? Use FtpDate.Original to disable timezone conversion. |

<a name='M-FluentFTP-FtpClient-SetModifiedTimeAsync-System-String,System-DateTime,FluentFTP-FtpDate,System-Threading-CancellationToken-'></a>
### SetModifiedTimeAsync(path,date,type,token)

Gets the modified time of a remote file asynchronously

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full path to the file |
| date | [System.DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') | The new modified date/time value |
| type | [FluentFTP.FtpDate](#T-FluentFTP-FtpDate 'FluentFTP.FtpDate') | Is the date provided in local timezone or UTC? Use FtpDate.Original to disable timezone conversion. |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

<a name='M-FluentFTP-FtpClient-SetWorkingDirectory-System-String-'></a>
### SetWorkingDirectory(path)

Sets the work directory on the server

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The path of the directory to change to |

<a name='M-FluentFTP-FtpClient-SetWorkingDirectoryAsync-System-String,System-Threading-CancellationToken-'></a>
### SetWorkingDirectoryAsync(path,token)

Sets the working directory on the server asynchronously

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The directory to change to |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

<a name='M-FluentFTP-FtpClient-StartListeningOnPort-FluentFTP-FtpDataStream-'></a>
### StartListeningOnPort(stream)

Open a local port on the given ActivePort or a random port.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| stream | [FluentFTP.FtpDataStream](#T-FluentFTP-FtpDataStream 'FluentFTP.FtpDataStream') |  |

<a name='M-FluentFTP-FtpClient-Upload-System-IO-Stream,System-String,FluentFTP-FtpRemoteExists,System-Boolean,System-Action{FluentFTP-FtpProgress}-'></a>
### Upload(fileStream,remotePath,existsMode,createRemoteDir,progress)

Uploads the specified stream as a file onto the server.
High-level API that takes care of various edge cases internally.
Supports very large files since it uploads data in chunks.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| fileStream | [System.IO.Stream](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.Stream 'System.IO.Stream') | The full data of the file, as a stream |
| remotePath | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the file on the server |
| existsMode | [FluentFTP.FtpRemoteExists](#T-FluentFTP-FtpRemoteExists 'FluentFTP.FtpRemoteExists') | What to do if the file already exists? Skip, overwrite or append? Set this to [NoCheck](#F-FluentFTP-FtpRemoteExists-NoCheck 'FluentFTP.FtpRemoteExists.NoCheck') for fastest performance
but only if you are SURE that the files do not exist on the server. |
| createRemoteDir | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Create the remote directory if it does not exist. Slows down upload due to additional checks required. |
| progress | [System.Action{FluentFTP.FtpProgress}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Action 'System.Action{FluentFTP.FtpProgress}') | Provide a callback to track upload progress. |

<a name='M-FluentFTP-FtpClient-Upload-System-Byte[],System-String,FluentFTP-FtpRemoteExists,System-Boolean,System-Action{FluentFTP-FtpProgress}-'></a>
### Upload(fileData,remotePath,existsMode,createRemoteDir,progress)

Uploads the specified byte array as a file onto the server.
High-level API that takes care of various edge cases internally.
Supports very large files since it uploads data in chunks.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| fileData | [System.Byte[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte[] 'System.Byte[]') | The full data of the file, as a byte array |
| remotePath | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the file on the server |
| existsMode | [FluentFTP.FtpRemoteExists](#T-FluentFTP-FtpRemoteExists 'FluentFTP.FtpRemoteExists') | What to do if the file already exists? Skip, overwrite or append? Set this to [NoCheck](#F-FluentFTP-FtpRemoteExists-NoCheck 'FluentFTP.FtpRemoteExists.NoCheck') for fastest performance 
but only if you are SURE that the files do not exist on the server. |
| createRemoteDir | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Create the remote directory if it does not exist. Slows down upload due to additional checks required. |
| progress | [System.Action{FluentFTP.FtpProgress}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Action 'System.Action{FluentFTP.FtpProgress}') | Provide a callback to track upload progress. |

<a name='M-FluentFTP-FtpClient-UploadAsync-System-IO-Stream,System-String,FluentFTP-FtpRemoteExists,System-Boolean,System-IProgress{FluentFTP-FtpProgress},System-Threading-CancellationToken-'></a>
### UploadAsync(fileStream,remotePath,existsMode,createRemoteDir,token,progress)

Uploads the specified stream as a file onto the server asynchronously.
High-level API that takes care of various edge cases internally.
Supports very large files since it uploads data in chunks.

##### Returns

If true then the file was uploaded, false otherwise.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| fileStream | [System.IO.Stream](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.Stream 'System.IO.Stream') | The full data of the file, as a stream |
| remotePath | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the file on the server |
| existsMode | [FluentFTP.FtpRemoteExists](#T-FluentFTP-FtpRemoteExists 'FluentFTP.FtpRemoteExists') | What to do if the file already exists? Skip, overwrite or append? Set this to [NoCheck](#F-FluentFTP-FtpRemoteExists-NoCheck 'FluentFTP.FtpRemoteExists.NoCheck') for fastest performance,
 but only if you are SURE that the files do not exist on the server. |
| createRemoteDir | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Create the remote directory if it does not exist. Slows down upload due to additional checks required. |
| token | [System.IProgress{FluentFTP.FtpProgress}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IProgress 'System.IProgress{FluentFTP.FtpProgress}') | The token that can be used to cancel the entire process. |
| progress | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Provide an implementation of IProgress to track upload progress. |

<a name='M-FluentFTP-FtpClient-UploadAsync-System-Byte[],System-String,FluentFTP-FtpRemoteExists,System-Boolean,System-IProgress{FluentFTP-FtpProgress},System-Threading-CancellationToken-'></a>
### UploadAsync(fileData,remotePath,existsMode,createRemoteDir,token,progress)

Uploads the specified byte array as a file onto the server asynchronously.
High-level API that takes care of various edge cases internally.
Supports very large files since it uploads data in chunks.

##### Returns

If true then the file was uploaded, false otherwise.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| fileData | [System.Byte[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte[] 'System.Byte[]') | The full data of the file, as a byte array |
| remotePath | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the file on the server |
| existsMode | [FluentFTP.FtpRemoteExists](#T-FluentFTP-FtpRemoteExists 'FluentFTP.FtpRemoteExists') | What to do if the file already exists? Skip, overwrite or append? Set this to [NoCheck](#F-FluentFTP-FtpRemoteExists-NoCheck 'FluentFTP.FtpRemoteExists.NoCheck') for fastest performance,
 but only if you are SURE that the files do not exist on the server. |
| createRemoteDir | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Create the remote directory if it does not exist. Slows down upload due to additional checks required. |
| token | [System.IProgress{FluentFTP.FtpProgress}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IProgress 'System.IProgress{FluentFTP.FtpProgress}') | The token that can be used to cancel the entire process. |
| progress | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Provide an implementation of IProgress to track upload progress. |

<a name='M-FluentFTP-FtpClient-UploadDirectory-System-String,System-String,FluentFTP-FtpFolderSyncMode,FluentFTP-FtpRemoteExists,FluentFTP-FtpVerify,System-Collections-Generic-List{FluentFTP-Rules-FtpRule},System-Action{FluentFTP-FtpProgress}-'></a>
### UploadDirectory(localFolder,remoteFolder,mode,existsMode,verifyOptions,rules,progress)

Uploads the specified directory onto the server.
In Mirror mode, we will upload missing files, and delete any extra files from the server that are not present on disk. This is very useful when publishing an exact copy of a local folder onto an FTP server.
In Update mode, we will only upload missing files and preserve any extra files on the server. This is useful when you want to simply upload missing files to a server.
Only uploads the files and folders matching all the rules provided, if any.
All exceptions during uploading are caught, and the exception is stored in the related FtpResult object.

##### Returns

Returns a listing of all the remote files, indicating if they were downloaded, skipped or overwritten.
Returns a blank list if nothing was transfered. Never returns null.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| localFolder | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full path of the local folder on disk that you want to upload. If it does not exist, an empty result list is returned. |
| remoteFolder | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full path of the remote FTP folder to upload into. It is created if it does not exist. |
| mode | [FluentFTP.FtpFolderSyncMode](#T-FluentFTP-FtpFolderSyncMode 'FluentFTP.FtpFolderSyncMode') | Mirror or Update mode, as explained above |
| existsMode | [FluentFTP.FtpRemoteExists](#T-FluentFTP-FtpRemoteExists 'FluentFTP.FtpRemoteExists') | If the file exists on disk, should we skip it, resume the upload or restart the upload? |
| verifyOptions | [FluentFTP.FtpVerify](#T-FluentFTP-FtpVerify 'FluentFTP.FtpVerify') | Sets if checksum verification is required for a successful upload and what to do if it fails verification (See Remarks) |
| rules | [System.Collections.Generic.List{FluentFTP.Rules.FtpRule}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.List 'System.Collections.Generic.List{FluentFTP.Rules.FtpRule}') | Only files and folders that pass all these rules are downloaded, and the files that don't pass are skipped. In the Mirror mode, the files that fail the rules are also deleted from the local folder. |
| progress | [System.Action{FluentFTP.FtpProgress}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Action 'System.Action{FluentFTP.FtpProgress}') | Provide a callback to track upload progress. |

##### Remarks

If verification is enabled (All options other than [None](#F-FluentFTP-FtpVerify-None 'FluentFTP.FtpVerify.None')) the hash will be checked against the server.  If the server does not support
any hash algorithm, then verification is ignored.  If only [OnlyChecksum](#F-FluentFTP-FtpVerify-OnlyChecksum 'FluentFTP.FtpVerify.OnlyChecksum') is set then the return of this method depends on both a successful 
upload & verification.  Additionally, if any verify option is set and a retry is attempted then overwrite will automatically switch to true for subsequent attempts.
If [Throw](#F-FluentFTP-FtpVerify-Throw 'FluentFTP.FtpVerify.Throw') is set and [Throw](#F-FluentFTP-FtpError-Throw 'FluentFTP.FtpError.Throw') is , then individual verification errors will not cause an exception
to propagate from this method.

<a name='M-FluentFTP-FtpClient-UploadDirectoryAsync-System-String,System-String,FluentFTP-FtpFolderSyncMode,FluentFTP-FtpRemoteExists,FluentFTP-FtpVerify,System-Collections-Generic-List{FluentFTP-Rules-FtpRule},System-IProgress{FluentFTP-FtpProgress},System-Threading-CancellationToken-'></a>
### UploadDirectoryAsync(localFolder,remoteFolder,mode,existsMode,verifyOptions,rules,progress,token)

Uploads the specified directory onto the server.
In Mirror mode, we will upload missing files, and delete any extra files from the server that are not present on disk. This is very useful when publishing an exact copy of a local folder onto an FTP server.
In Update mode, we will only upload missing files and preserve any extra files on the server. This is useful when you want to simply upload missing files to a server.
Only uploads the files and folders matching all the rules provided, if any.
All exceptions during uploading are caught, and the exception is stored in the related FtpResult object.

##### Returns

Returns a listing of all the remote files, indicating if they were downloaded, skipped or overwritten.
Returns a blank list if nothing was transfered. Never returns null.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| localFolder | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full path of the local folder on disk that you want to upload. If it does not exist, an empty result list is returned. |
| remoteFolder | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full path of the remote FTP folder to upload into. It is created if it does not exist. |
| mode | [FluentFTP.FtpFolderSyncMode](#T-FluentFTP-FtpFolderSyncMode 'FluentFTP.FtpFolderSyncMode') | Mirror or Update mode, as explained above |
| existsMode | [FluentFTP.FtpRemoteExists](#T-FluentFTP-FtpRemoteExists 'FluentFTP.FtpRemoteExists') | If the file exists on disk, should we skip it, resume the upload or restart the upload? |
| verifyOptions | [FluentFTP.FtpVerify](#T-FluentFTP-FtpVerify 'FluentFTP.FtpVerify') | Sets if checksum verification is required for a successful upload and what to do if it fails verification (See Remarks) |
| rules | [System.Collections.Generic.List{FluentFTP.Rules.FtpRule}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.List 'System.Collections.Generic.List{FluentFTP.Rules.FtpRule}') | Only files and folders that pass all these rules are downloaded, and the files that don't pass are skipped. In the Mirror mode, the files that fail the rules are also deleted from the local folder. |
| progress | [System.IProgress{FluentFTP.FtpProgress}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IProgress 'System.IProgress{FluentFTP.FtpProgress}') | Provide an implementation of IProgress to track upload progress. |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | The token that can be used to cancel the entire process |

##### Remarks

If verification is enabled (All options other than [None](#F-FluentFTP-FtpVerify-None 'FluentFTP.FtpVerify.None')) the hash will be checked against the server.  If the server does not support
any hash algorithm, then verification is ignored.  If only [OnlyChecksum](#F-FluentFTP-FtpVerify-OnlyChecksum 'FluentFTP.FtpVerify.OnlyChecksum') is set then the return of this method depends on both a successful 
upload & verification.  Additionally, if any verify option is set and a retry is attempted then overwrite will automatically switch to true for subsequent attempts.
If [Throw](#F-FluentFTP-FtpVerify-Throw 'FluentFTP.FtpVerify.Throw') is set and [Throw](#F-FluentFTP-FtpError-Throw 'FluentFTP.FtpError.Throw') is , then individual verification errors will not cause an exception
to propagate from this method.

<a name='M-FluentFTP-FtpClient-UploadDirectoryFiles-System-Collections-Generic-List{FluentFTP-FtpResult},FluentFTP-FtpRemoteExists,FluentFTP-FtpVerify,System-Action{FluentFTP-FtpProgress},FluentFTP-FtpListItem[]-'></a>
### UploadDirectoryFiles()

Upload all the files within the main directory

<a name='M-FluentFTP-FtpClient-UploadDirectoryFilesAsync-System-Collections-Generic-List{FluentFTP-FtpResult},FluentFTP-FtpRemoteExists,FluentFTP-FtpVerify,System-IProgress{FluentFTP-FtpProgress},FluentFTP-FtpListItem[],System-Threading-CancellationToken-'></a>
### UploadDirectoryFilesAsync()

Upload all the files within the main directory

<a name='M-FluentFTP-FtpClient-UploadFile-System-String,System-String,FluentFTP-FtpRemoteExists,System-Boolean,FluentFTP-FtpVerify,System-Action{FluentFTP-FtpProgress}-'></a>
### UploadFile(localPath,remotePath,existsMode,createRemoteDir,verifyOptions,progress)

Uploads the specified file directly onto the server.
High-level API that takes care of various edge cases internally.
Supports very large files since it uploads data in chunks.

##### Returns

If true then the file was uploaded, false otherwise.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| localPath | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the file on the local file system |
| remotePath | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the file on the server |
| existsMode | [FluentFTP.FtpRemoteExists](#T-FluentFTP-FtpRemoteExists 'FluentFTP.FtpRemoteExists') | What to do if the file already exists? Skip, overwrite or append? Set this to  [NoCheck](#F-FluentFTP-FtpRemoteExists-NoCheck 'FluentFTP.FtpRemoteExists.NoCheck') for fastest performance 
but only if you are SURE that the files do not exist on the server. |
| createRemoteDir | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Create the remote directory if it does not exist. Slows down upload due to additional checks required. |
| verifyOptions | [FluentFTP.FtpVerify](#T-FluentFTP-FtpVerify 'FluentFTP.FtpVerify') | Sets if checksum verification is required for a successful upload and what to do if it fails verification (See Remarks) |
| progress | [System.Action{FluentFTP.FtpProgress}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Action 'System.Action{FluentFTP.FtpProgress}') | Provide a callback to track download progress. |

##### Remarks

If verification is enabled (All options other than [None](#F-FluentFTP-FtpVerify-None 'FluentFTP.FtpVerify.None')) the hash will be checked against the server.  If the server does not support
any hash algorithm, then verification is ignored.  If only [OnlyChecksum](#F-FluentFTP-FtpVerify-OnlyChecksum 'FluentFTP.FtpVerify.OnlyChecksum') is set then the return of this method depends on both a successful 
upload & verification.  Additionally, if any verify option is set and a retry is attempted the existsMode will automatically be set to [Overwrite](#F-FluentFTP-FtpRemoteExists-Overwrite 'FluentFTP.FtpRemoteExists.Overwrite').

<a name='M-FluentFTP-FtpClient-UploadFileAsync-System-String,System-String,FluentFTP-FtpRemoteExists,System-Boolean,FluentFTP-FtpVerify,System-IProgress{FluentFTP-FtpProgress},System-Threading-CancellationToken-'></a>
### UploadFileAsync(localPath,remotePath,existsMode,createRemoteDir,verifyOptions,token,progress)

Uploads the specified file directly onto the server asynchronously.
High-level API that takes care of various edge cases internally.
Supports very large files since it uploads data in chunks.

##### Returns

If true then the file was uploaded, false otherwise.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| localPath | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the file on the local file system |
| remotePath | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the file on the server |
| existsMode | [FluentFTP.FtpRemoteExists](#T-FluentFTP-FtpRemoteExists 'FluentFTP.FtpRemoteExists') | What to do if the file already exists? Skip, overwrite or append? Set this to  [NoCheck](#F-FluentFTP-FtpRemoteExists-NoCheck 'FluentFTP.FtpRemoteExists.NoCheck') for fastest performance
 but only if you are SURE that the files do not exist on the server. |
| createRemoteDir | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Create the remote directory if it does not exist. Slows down upload due to additional checks required. |
| verifyOptions | [FluentFTP.FtpVerify](#T-FluentFTP-FtpVerify 'FluentFTP.FtpVerify') | Sets if checksum verification is required for a successful upload and what to do if it fails verification (See Remarks) |
| token | [System.IProgress{FluentFTP.FtpProgress}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IProgress 'System.IProgress{FluentFTP.FtpProgress}') | The token that can be used to cancel the entire process. |
| progress | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Provide an implementation of IProgress to track upload progress. |

##### Remarks

If verification is enabled (All options other than [None](#F-FluentFTP-FtpVerify-None 'FluentFTP.FtpVerify.None')) the hash will be checked against the server.  If the server does not support
any hash algorithm, then verification is ignored.  If only [OnlyChecksum](#F-FluentFTP-FtpVerify-OnlyChecksum 'FluentFTP.FtpVerify.OnlyChecksum') is set then the return of this method depends on both a successful 
upload & verification.  Additionally, if any verify option is set and a retry is attempted the existsMode will automatically be set to [Overwrite](#F-FluentFTP-FtpRemoteExists-Overwrite 'FluentFTP.FtpRemoteExists.Overwrite').

<a name='M-FluentFTP-FtpClient-UploadFileInternal-System-IO-Stream,System-String,System-Boolean,FluentFTP-FtpRemoteExists,System-Boolean,System-Boolean,System-Action{FluentFTP-FtpProgress}-'></a>
### UploadFileInternal()

Upload the given stream to the server as a new file. Overwrites the file if it exists.
Writes data in chunks. Retries if server disconnects midway.

<a name='M-FluentFTP-FtpClient-UploadFileInternalAsync-System-IO-Stream,System-String,System-Boolean,FluentFTP-FtpRemoteExists,System-Boolean,System-Boolean,System-IProgress{FluentFTP-FtpProgress},System-Threading-CancellationToken-'></a>
### UploadFileInternalAsync()

Upload the given stream to the server as a new file asynchronously. Overwrites the file if it exists.
Writes data in chunks. Retries if server disconnects midway.

<a name='M-FluentFTP-FtpClient-UploadFiles-System-Collections-Generic-IEnumerable{System-String},System-String,FluentFTP-FtpRemoteExists,System-Boolean,FluentFTP-FtpVerify,FluentFTP-FtpError-'></a>
### UploadFiles(localPaths,remoteDir,existsMode,createRemoteDir,verifyOptions,errorHandling)

Uploads the given file paths to a single folder on the server.
All files are placed directly into the given folder regardless of their path on the local filesystem.
High-level API that takes care of various edge cases internally.
Supports very large files since it uploads data in chunks.
Faster than uploading single files with [](#o-UploadFile 'UploadFile') since it performs a single "file exists" check rather than one check per file.

##### Returns

The count of how many files were uploaded successfully. Affected when files are skipped when they already exist.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| localPaths | [System.Collections.Generic.IEnumerable{System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{System.String}') | The full or relative paths to the files on the local file system. Files can be from multiple folders. |
| remoteDir | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the directory that files will be uploaded on the server |
| existsMode | [FluentFTP.FtpRemoteExists](#T-FluentFTP-FtpRemoteExists 'FluentFTP.FtpRemoteExists') | What to do if the file already exists? Skip, overwrite or append? Set this to [NoCheck](#F-FluentFTP-FtpRemoteExists-NoCheck 'FluentFTP.FtpRemoteExists.NoCheck') for fastest performance,
 but only if you are SURE that the files do not exist on the server. |
| createRemoteDir | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Create the remote directory if it does not exist. |
| verifyOptions | [FluentFTP.FtpVerify](#T-FluentFTP-FtpVerify 'FluentFTP.FtpVerify') | Sets if checksum verification is required for a successful upload and what to do if it fails verification (See Remarks) |
| errorHandling | [FluentFTP.FtpError](#T-FluentFTP-FtpError 'FluentFTP.FtpError') | Used to determine how errors are handled |

##### Remarks

If verification is enabled (All options other than [None](#F-FluentFTP-FtpVerify-None 'FluentFTP.FtpVerify.None')) the hash will be checked against the server.  If the server does not support
any hash algorithm, then verification is ignored.  If only [OnlyChecksum](#F-FluentFTP-FtpVerify-OnlyChecksum 'FluentFTP.FtpVerify.OnlyChecksum') is set then the return of this method depends on both a successful 
upload & verification.  Additionally, if any verify option is set and a retry is attempted the existsMode will automatically be set to [Overwrite](#F-FluentFTP-FtpRemoteExists-Overwrite 'FluentFTP.FtpRemoteExists.Overwrite').
If [Throw](#F-FluentFTP-FtpVerify-Throw 'FluentFTP.FtpVerify.Throw') is set and [Throw](#F-FluentFTP-FtpError-Throw 'FluentFTP.FtpError.Throw') is , then individual verification errors will not cause an exception
to propagate from this method.

<a name='M-FluentFTP-FtpClient-UploadFiles-System-Collections-Generic-IEnumerable{System-IO-FileInfo},System-String,FluentFTP-FtpRemoteExists,System-Boolean,FluentFTP-FtpVerify,FluentFTP-FtpError-'></a>
### UploadFiles(localFiles,remoteDir,existsMode,createRemoteDir,verifyOptions,errorHandling)

Uploads the given file paths to a single folder on the server.
All files are placed directly into the given folder regardless of their path on the local filesystem.
High-level API that takes care of various edge cases internally.
Supports very large files since it uploads data in chunks.
Faster than uploading single files with [](#o-UploadFile 'UploadFile') since it performs a single "file exists" check rather than one check per file.

##### Returns

The count of how many files were downloaded successfully. When existing files are skipped, they are not counted.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| localFiles | [System.Collections.Generic.IEnumerable{System.IO.FileInfo}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{System.IO.FileInfo}') | Files to be uploaded |
| remoteDir | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the directory that files will be uploaded on the server |
| existsMode | [FluentFTP.FtpRemoteExists](#T-FluentFTP-FtpRemoteExists 'FluentFTP.FtpRemoteExists') | What to do if the file already exists? Skip, overwrite or append? Set this to FtpExists.None for fastest performance but only if you are SURE that the files do not exist on the server. |
| createRemoteDir | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Create the remote directory if it does not exist. |
| verifyOptions | [FluentFTP.FtpVerify](#T-FluentFTP-FtpVerify 'FluentFTP.FtpVerify') | Sets if checksum verification is required for a successful upload and what to do if it fails verification (See Remarks) |
| errorHandling | [FluentFTP.FtpError](#T-FluentFTP-FtpError 'FluentFTP.FtpError') | Used to determine how errors are handled |

##### Remarks

If verification is enabled (All options other than [None](#F-FluentFTP-FtpVerify-None 'FluentFTP.FtpVerify.None')) the hash will be checked against the server.  If the server does not support
any hash algorithm, then verification is ignored.  If only [OnlyChecksum](#F-FluentFTP-FtpVerify-OnlyChecksum 'FluentFTP.FtpVerify.OnlyChecksum') is set then the return of this method depends on both a successful 
upload & verification.  Additionally, if any verify option is set and a retry is attempted the existsMode will automatically be set to [Overwrite](#F-FluentFTP-FtpRemoteExists-Overwrite 'FluentFTP.FtpRemoteExists.Overwrite').
If [Throw](#F-FluentFTP-FtpVerify-Throw 'FluentFTP.FtpVerify.Throw') is set and [Throw](#F-FluentFTP-FtpError-Throw 'FluentFTP.FtpError.Throw') is , then individual verification errors will not cause an exception
to propagate from this method.

<a name='M-FluentFTP-FtpClient-UploadFilesAsync-System-Collections-Generic-IEnumerable{System-String},System-String,FluentFTP-FtpRemoteExists,System-Boolean,FluentFTP-FtpVerify,FluentFTP-FtpError,System-Threading-CancellationToken-'></a>
### UploadFilesAsync(localPaths,remoteDir,existsMode,createRemoteDir,verifyOptions,errorHandling,token)

Uploads the given file paths to a single folder on the server asynchronously.
All files are placed directly into the given folder regardless of their path on the local filesystem.
High-level API that takes care of various edge cases internally.
Supports very large files since it uploads data in chunks.
Faster than uploading single files with [](#o-UploadFile 'UploadFile') since it performs a single "file exists" check rather than one check per file.

##### Returns

The count of how many files were uploaded successfully. Affected when files are skipped when they already exist.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| localPaths | [System.Collections.Generic.IEnumerable{System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{System.String}') | The full or relative paths to the files on the local file system. Files can be from multiple folders. |
| remoteDir | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full or relative path to the directory that files will be uploaded on the server |
| existsMode | [FluentFTP.FtpRemoteExists](#T-FluentFTP-FtpRemoteExists 'FluentFTP.FtpRemoteExists') | What to do if the file already exists? Skip, overwrite or append? Set this to FtpExists.None for fastest performance but only if you are SURE that the files do not exist on the server. |
| createRemoteDir | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Create the remote directory if it does not exist. |
| verifyOptions | [FluentFTP.FtpVerify](#T-FluentFTP-FtpVerify 'FluentFTP.FtpVerify') | Sets if checksum verification is required for a successful upload and what to do if it fails verification (See Remarks) |
| errorHandling | [FluentFTP.FtpError](#T-FluentFTP-FtpError 'FluentFTP.FtpError') | Used to determine how errors are handled |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | The token that can be used to cancel the entire process |

##### Remarks

If verification is enabled (All options other than [None](#F-FluentFTP-FtpVerify-None 'FluentFTP.FtpVerify.None')) the hash will be checked against the server.  If the server does not support
any hash algorithm, then verification is ignored.  If only [OnlyChecksum](#F-FluentFTP-FtpVerify-OnlyChecksum 'FluentFTP.FtpVerify.OnlyChecksum') is set then the return of this method depends on both a successful 
upload & verification.  Additionally, if any verify option is set and a retry is attempted the existsMode will automatically be set to [Overwrite](#F-FluentFTP-FtpRemoteExists-Overwrite 'FluentFTP.FtpRemoteExists.Overwrite').
If [Throw](#F-FluentFTP-FtpVerify-Throw 'FluentFTP.FtpVerify.Throw') is set and [Throw](#F-FluentFTP-FtpError-Throw 'FluentFTP.FtpError.Throw') is , then individual verification errors will not cause an exception
to propagate from this method.

<a name='M-FluentFTP-FtpClient-UploadSubDirectories-System-Collections-Generic-List{FluentFTP-FtpResult}-'></a>
### UploadSubDirectories()

Create all the sub directories within the main directory

<a name='M-FluentFTP-FtpClient-UploadSubDirectoriesAsync-System-Collections-Generic-List{FluentFTP-FtpResult},System-Threading-CancellationToken-'></a>
### UploadSubDirectoriesAsync()

Create all the sub directories within the main directory

<a name='M-FluentFTP-FtpClient-ValidateHost-System-Uri-'></a>
### ValidateHost(host)

Check if the host parameter is valid

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| host | [System.Uri](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Uri 'System.Uri') |  |

<a name='M-FluentFTP-FtpClient-WasGetListingRecursive-FluentFTP-FtpListOption-'></a>
### WasGetListingRecursive(options)

Checks whether [](#o-GetListing 'GetListing') will be called recursively or not.

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| options | [FluentFTP.FtpListOption](#T-FluentFTP-FtpListOption 'FluentFTP.FtpListOption') |  |

<a name='T-FluentFTP-Proxy-FtpClientBlueCoatProxy'></a>
## FtpClientBlueCoatProxy

A FTP client with a user@host proxy identification, that works with Blue Coat FTP Service servers.

The 'blue coat variant' forces the client to wait for a 220 FTP response code in 
the handshake phase.

<a name='M-FluentFTP-Proxy-FtpClientBlueCoatProxy-#ctor-FluentFTP-Proxy-ProxyInfo-'></a>
### #ctor(proxy)

A FTP client with a user@host proxy identification.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| proxy | [FluentFTP.Proxy.ProxyInfo](#T-FluentFTP-Proxy-ProxyInfo 'FluentFTP.Proxy.ProxyInfo') | Proxy information |

<a name='M-FluentFTP-Proxy-FtpClientBlueCoatProxy-Create'></a>
### Create()

Creates a new instance of this class. Useful in FTP proxy classes.

<a name='M-FluentFTP-Proxy-FtpClientBlueCoatProxy-Handshake'></a>
### Handshake()

Redefine the first dialog: auth with proxy information

<a name='T-FluentFTP-Proxy-FtpClientHttp11Proxy'></a>
## FtpClientHttp11Proxy

A FTP client with a HTTP 1.1 proxy implementation.

<a name='M-FluentFTP-Proxy-FtpClientHttp11Proxy-#ctor-FluentFTP-Proxy-ProxyInfo-'></a>
### #ctor(proxy)

A FTP client with a HTTP 1.1 proxy implementation

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| proxy | [FluentFTP.Proxy.ProxyInfo](#T-FluentFTP-Proxy-ProxyInfo 'FluentFTP.Proxy.ProxyInfo') | Proxy information |

<a name='M-FluentFTP-Proxy-FtpClientHttp11Proxy-Connect-FluentFTP-FtpSocketStream-'></a>
### Connect(stream)

Connects to the server using an existing [FtpSocketStream](#T-FluentFTP-FtpSocketStream 'FluentFTP.FtpSocketStream')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| stream | [FluentFTP.FtpSocketStream](#T-FluentFTP-FtpSocketStream 'FluentFTP.FtpSocketStream') | The existing socket stream |

<a name='M-FluentFTP-Proxy-FtpClientHttp11Proxy-Connect-FluentFTP-FtpSocketStream,System-String,System-Int32,FluentFTP-FtpIpVersion-'></a>
### Connect(stream,host,port,ipVersions)

Connects to the server using an existing [FtpSocketStream](#T-FluentFTP-FtpSocketStream 'FluentFTP.FtpSocketStream')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| stream | [FluentFTP.FtpSocketStream](#T-FluentFTP-FtpSocketStream 'FluentFTP.FtpSocketStream') | The existing socket stream |
| host | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Host name |
| port | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Port number |
| ipVersions | [FluentFTP.FtpIpVersion](#T-FluentFTP-FtpIpVersion 'FluentFTP.FtpIpVersion') | IP version to use |

<a name='M-FluentFTP-Proxy-FtpClientHttp11Proxy-ConnectAsync-FluentFTP-FtpSocketStream,System-Threading-CancellationToken-'></a>
### ConnectAsync(stream)

Connects to the server using an existing [FtpSocketStream](#T-FluentFTP-FtpSocketStream 'FluentFTP.FtpSocketStream')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| stream | [FluentFTP.FtpSocketStream](#T-FluentFTP-FtpSocketStream 'FluentFTP.FtpSocketStream') | The existing socket stream |

<a name='M-FluentFTP-Proxy-FtpClientHttp11Proxy-ConnectAsync-FluentFTP-FtpSocketStream,System-String,System-Int32,FluentFTP-FtpIpVersion,System-Threading-CancellationToken-'></a>
### ConnectAsync(stream,host,port,ipVersions,token)

Connects to the server using an existing [FtpSocketStream](#T-FluentFTP-FtpSocketStream 'FluentFTP.FtpSocketStream')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| stream | [FluentFTP.FtpSocketStream](#T-FluentFTP-FtpSocketStream 'FluentFTP.FtpSocketStream') | The existing socket stream |
| host | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Host name |
| port | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Port number |
| ipVersions | [FluentFTP.FtpIpVersion](#T-FluentFTP-FtpIpVersion 'FluentFTP.FtpIpVersion') | IP version to use |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | IP version to use |

<a name='M-FluentFTP-Proxy-FtpClientHttp11Proxy-Create'></a>
### Create()

Creates a new instance of this class. Useful in FTP proxy classes.

<a name='M-FluentFTP-Proxy-FtpClientHttp11Proxy-Handshake'></a>
### Handshake()

Redefine the first dialog: HTTP Frame for the HTTP 1.1 Proxy

<a name='T-FluentFTP-Proxy-FtpClientProxy'></a>
## FtpClientProxy

Abstraction of an FtpClient with a proxy

<a name='M-FluentFTP-Proxy-FtpClientProxy-#ctor-FluentFTP-Proxy-ProxyInfo-'></a>
### #ctor(proxy)

A FTP client with a HTTP 1.1 proxy implementation

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| proxy | [FluentFTP.Proxy.ProxyInfo](#T-FluentFTP-Proxy-ProxyInfo 'FluentFTP.Proxy.ProxyInfo') | Proxy information |

<a name='P-FluentFTP-Proxy-FtpClientProxy-Proxy'></a>
### Proxy

The proxy connection info.

<a name='M-FluentFTP-Proxy-FtpClientProxy-Connect-FluentFTP-FtpSocketStream-'></a>
### Connect(stream)

Redefine connect for FtpClient : authentication on the Proxy

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| stream | [FluentFTP.FtpSocketStream](#T-FluentFTP-FtpSocketStream 'FluentFTP.FtpSocketStream') | The socket stream. |

<a name='M-FluentFTP-Proxy-FtpClientProxy-ConnectAsync-FluentFTP-FtpSocketStream,System-Threading-CancellationToken-'></a>
### ConnectAsync(stream,token)

Redefine connect for FtpClient : authentication on the Proxy

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| stream | [FluentFTP.FtpSocketStream](#T-FluentFTP-FtpSocketStream 'FluentFTP.FtpSocketStream') | The socket stream. |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation token. |

<a name='T-FluentFTP-Proxy-FtpClientUserAtHostProxy'></a>
## FtpClientUserAtHostProxy

A FTP client with a user@host proxy identification.

<a name='M-FluentFTP-Proxy-FtpClientUserAtHostProxy-#ctor-FluentFTP-Proxy-ProxyInfo-'></a>
### #ctor(proxy)

A FTP client with a user@host proxy identification.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| proxy | [FluentFTP.Proxy.ProxyInfo](#T-FluentFTP-Proxy-ProxyInfo 'FluentFTP.Proxy.ProxyInfo') | Proxy information |

<a name='M-FluentFTP-Proxy-FtpClientUserAtHostProxy-Create'></a>
### Create()

Creates a new instance of this class. Useful in FTP proxy classes.

<a name='M-FluentFTP-Proxy-FtpClientUserAtHostProxy-Handshake'></a>
### Handshake()

Redefine the first dialog: auth with proxy information

<a name='T-FluentFTP-FtpCommandException'></a>
## FtpCommandException

Exception triggered on command failures

<a name='M-FluentFTP-FtpCommandException-#ctor-System-String,System-String-'></a>
### #ctor(code,message)

Initializes a new instance of a FtpResponseException

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| code | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Status code |
| message | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Associated message |

<a name='M-FluentFTP-FtpCommandException-#ctor-FluentFTP-FtpReply-'></a>
### #ctor(reply)

Initializes a new instance of a FtpResponseException

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| reply | [FluentFTP.FtpReply](#T-FluentFTP-FtpReply 'FluentFTP.FtpReply') | The FtpReply to build the exception from |

<a name='M-FluentFTP-FtpCommandException-#ctor-System-Runtime-Serialization-SerializationInfo,System-Runtime-Serialization-StreamingContext-'></a>
### #ctor()

Must be implemented so every Serializer can Deserialize the Exception

<a name='P-FluentFTP-FtpCommandException-CompletionCode'></a>
### CompletionCode

Gets the completion code associated with the response

<a name='P-FluentFTP-FtpCommandException-ResponseType'></a>
### ResponseType

The type of response received from the last command executed

<a name='T-FluentFTP-FtpDataConnectionType'></a>
## FtpDataConnectionType

Data connection type

<a name='F-FluentFTP-FtpDataConnectionType-AutoActive'></a>
### AutoActive

This type of data connection attempts to use the EPRT command
and if the server does not support EPRT it falls back to the
PORT command before giving up unless you are connected via IPv6
in which case the PORT command is not supported.

<a name='F-FluentFTP-FtpDataConnectionType-AutoPassive'></a>
### AutoPassive

This type of data connection attempts to use the EPSV command
and if the server does not support EPSV it falls back to the
PASV command before giving up unless you are connected via IPv6
in which case the PASV command is not supported.

<a name='F-FluentFTP-FtpDataConnectionType-EPRT'></a>
### EPRT

Extended active data connection, not recommended
unless you have a specific reason for using this
type. Creates a listening socket on the client
which requires firewall exceptions on the client
as well as client network when connecting to a 
server outside of the client's network. The server
connects to the IP address it sees the client coming
from. This type of data connection supports IPv4 and IPv6.

<a name='F-FluentFTP-FtpDataConnectionType-EPSV'></a>
### EPSV

Extended passive data connection, recommended. Works
the same as a PASV connection except the server
does not dictate an IP address to connect to, instead
the passive connection goes to the same address used
in the control connection. This type of data connection
supports IPv4 and IPv6.

<a name='F-FluentFTP-FtpDataConnectionType-PASV'></a>
### PASV

Passive data connection. EPSV is a better
option if it's supported. Passive connections
connect to the IP address dictated by the server
which may or may not be accessible by the client
for example a server behind a NAT device may
give an IP address on its local network that
is inaccessible to the client. Please note that IPv6
does not support this type data connection. If you
ask for PASV and are connected via IPv6 EPSV will
automatically be used in its place.

<a name='F-FluentFTP-FtpDataConnectionType-PASVEX'></a>
### PASVEX

Same as PASV except the host supplied by the server is ignored
and the data connection is made to the same address that the control
connection is connected to. This is useful in scenarios where the
server supplies a private/non-routable network address in the
PASV response. It's functionally identical to EPSV except some
servers may not implement the EPSV command. Please note that IPv6
does not support this type data connection. If you
ask for PASV and are connected via IPv6 EPSV will
automatically be used in its place.

<a name='F-FluentFTP-FtpDataConnectionType-PORT'></a>
### PORT

Active data connection, not recommended unless
you have a specific reason for using this type.
Creates a listening socket on the client which
requires firewall exceptions on the client system
as well as client network when connecting to a
server outside of the client's network. In addition
the IP address of the interface used to connect to the
server is the address the server is told to connect to
which, if behind a NAT device, may be inaccessible to
the server. This type of data connection is not supported
by IPv6. If you specify PORT and are connected via IPv6
EPRT will automatically be used instead.

<a name='T-FluentFTP-FtpDataStream'></a>
## FtpDataStream

Base class for data stream connections

<a name='M-FluentFTP-FtpDataStream-#ctor-FluentFTP-FtpClient-'></a>
### #ctor(conn)

Creates a new data stream object

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| conn | [FluentFTP.FtpClient](#T-FluentFTP-FtpClient 'FluentFTP.FtpClient') | The control connection to be used for carrying out this operation |

<a name='P-FluentFTP-FtpDataStream-CommandStatus'></a>
### CommandStatus

Gets the status of the command that was used to open
this data channel

<a name='P-FluentFTP-FtpDataStream-ControlConnection'></a>
### ControlConnection

Gets or sets the control connection for this data stream. Setting
the control connection causes the object to be cloned and a new
connection is made to the server to carry out the task. This ensures
that multiple streams can be opened simultaneously.

<a name='P-FluentFTP-FtpDataStream-Length'></a>
### Length

Gets or sets the length of the stream. Only valid for file transfers
and only valid on servers that support the Size command.

<a name='P-FluentFTP-FtpDataStream-Position'></a>
### Position

Gets or sets the position of the stream

<a name='M-FluentFTP-FtpDataStream-Close'></a>
### Close()

Closes the connection and reads the server's reply

<a name='M-FluentFTP-FtpDataStream-Finalize'></a>
### Finalize()

Finalizer

<a name='M-FluentFTP-FtpDataStream-Read-System-Byte[],System-Int32,System-Int32-'></a>
### Read(buffer,offset,count)

Reads data off the stream

##### Returns

The number of bytes read

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| buffer | [System.Byte[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte[] 'System.Byte[]') | The buffer to read into |
| offset | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Where to start in the buffer |
| count | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Number of bytes to read |

<a name='M-FluentFTP-FtpDataStream-ReadAsync-System-Byte[],System-Int32,System-Int32,System-Threading-CancellationToken-'></a>
### ReadAsync(buffer,offset,count,token)

Reads data off the stream asynchronously

##### Returns

The number of bytes read

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| buffer | [System.Byte[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte[] 'System.Byte[]') | The buffer to read into |
| offset | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Where to start in the buffer |
| count | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Number of bytes to read |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | The cancellation token for this task |

<a name='M-FluentFTP-FtpDataStream-SetLength-System-Int64-'></a>
### SetLength(value)

Sets the length of this stream

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [System.Int64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int64 'System.Int64') | Value to apply to the Length property |

<a name='M-FluentFTP-FtpDataStream-SetPosition-System-Int64-'></a>
### SetPosition(pos)

Sets the position of the stream. Intended to be used
internally by FtpControlConnection.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| pos | [System.Int64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int64 'System.Int64') | The position |

<a name='M-FluentFTP-FtpDataStream-Write-System-Byte[],System-Int32,System-Int32-'></a>
### Write(buffer,offset,count)

Writes data to the stream

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| buffer | [System.Byte[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte[] 'System.Byte[]') | The buffer to write to the stream |
| offset | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Where to start in the buffer |
| count | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The number of bytes to write to the buffer |

<a name='M-FluentFTP-FtpDataStream-WriteAsync-System-Byte[],System-Int32,System-Int32,System-Threading-CancellationToken-'></a>
### WriteAsync(buffer,offset,count,token)

Writes data to the stream asynchronously

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| buffer | [System.Byte[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte[] 'System.Byte[]') | The buffer to write to the stream |
| offset | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Where to start in the buffer |
| count | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The number of bytes to write to the buffer |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | The [CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') for this task |

<a name='T-FluentFTP-FtpDataType'></a>
## FtpDataType

Type of data transfer to do

<a name='F-FluentFTP-FtpDataType-ASCII'></a>
### ASCII

ASCII transfer

<a name='F-FluentFTP-FtpDataType-Binary'></a>
### Binary

Binary transfer

<a name='T-FluentFTP-FtpDate'></a>
## FtpDate

Defines if additional verification and actions upon failure that 
should be performed when uploading/downloading files using the high-level APIs.  Ignored if the 
FTP server does not support any hashing algorithms.

<a name='F-FluentFTP-FtpDate-Local'></a>
### Local

The date is converted to the local timezone, based on the TimeOffset property in FtpClient.

<a name='F-FluentFTP-FtpDate-Original'></a>
### Original

The date is whatever the server returns, with no conversion performed.

<a name='F-FluentFTP-FtpDate-UTC'></a>
### UTC

The date is converted to UTC, based on the TimeOffset property in FtpClient.

<a name='T-FluentFTP-FtpEncryptionMode'></a>
## FtpEncryptionMode

Defines the type of encryption to use

<a name='F-FluentFTP-FtpEncryptionMode-Explicit'></a>
### Explicit

Connection starts in plain text and FTPS encryption is enabled
with the AUTH command immediately after the server greeting.

<a name='F-FluentFTP-FtpEncryptionMode-Implicit'></a>
### Implicit

FTPS encryption is used from the start of the connection, port 990.

<a name='F-FluentFTP-FtpEncryptionMode-None'></a>
### None

Plain text.

<a name='T-FluentFTP-FtpError'></a>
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

<a name='T-FluentFTP-FtpException'></a>
## FtpException

FTP related error

<a name='M-FluentFTP-FtpException-#ctor-System-String-'></a>
### #ctor(message)

Initializes a new instance of the [FtpException](#T-FluentFTP-FtpException 'FluentFTP.FtpException') class.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| message | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The error message |

<a name='M-FluentFTP-FtpException-#ctor-System-String,System-Exception-'></a>
### #ctor(message,innerException)

Initializes a new instance of the [FtpException](#T-FluentFTP-FtpException 'FluentFTP.FtpException') class with an inner exception.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| message | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The error message that explains the reason for the exception. |
| innerException | [System.Exception](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Exception 'System.Exception') | The exception that is the cause of the current exception, or a null reference (Nothing in Visual Basic) if no inner exception is specified. |

<a name='M-FluentFTP-FtpException-#ctor-System-Runtime-Serialization-SerializationInfo,System-Runtime-Serialization-StreamingContext-'></a>
### #ctor()

Must be implemented so every Serializer can Deserialize the Exception

<a name='T-FluentFTP-FtpExists'></a>
## FtpExists

This enum is obsolete. Please use FtpRemoteExists instead.

<a name='T-FluentFTP-FtpExtensions'></a>
## FtpExtensions

Extension methods related to FTP tasks

<a name='M-FluentFTP-FtpExtensions-AddOnce``1-System-Collections-Generic-List{``0},``0-'></a>
### AddOnce\`\`1()

Ensures the given item is only added once. If it was not present true is returned, else false is returned.

<a name='M-FluentFTP-FtpExtensions-AddPrefix-System-String[],System-String,System-Boolean-'></a>
### AddPrefix()

Adds a prefix to the given strings, returns a new array.

<a name='M-FluentFTP-FtpExtensions-AddPrefix-System-Collections-Generic-List{System-String},System-String,System-Boolean-'></a>
### AddPrefix()

Adds a prefix to the given strings, returns a new array.

<a name='M-FluentFTP-FtpExtensions-CalcChmod-FluentFTP-FtpPermission,FluentFTP-FtpPermission,FluentFTP-FtpPermission-'></a>
### CalcChmod()

Calculate the CHMOD integer value given a set of permissions.

<a name='M-FluentFTP-FtpExtensions-CalculateChmod-FluentFTP-FtpListItem-'></a>
### CalculateChmod()

Calculates the CHMOD value from the permissions flags

<a name='M-FluentFTP-FtpExtensions-CalculateFullFtpPath-FluentFTP-FtpListItem,FluentFTP-FtpClient,System-String,System-Boolean-'></a>
### CalculateFullFtpPath()

Get the full path of a given FTP Listing entry

<a name='M-FluentFTP-FtpExtensions-CalculateUnixPermissions-FluentFTP-FtpListItem,System-String-'></a>
### CalculateUnixPermissions()

Calculates the permissions flags from the CHMOD value

<a name='M-FluentFTP-FtpExtensions-ContainsAny-System-String,System-String[],System-Int32-'></a>
### ContainsAny()

Checks if the string contains any of the given values

<a name='M-FluentFTP-FtpExtensions-EnsureDirectory-System-String-'></a>
### EnsureDirectory()

Ensures the given directory exists.

<a name='M-FluentFTP-FtpExtensions-EnsurePostfix-System-String,System-String-'></a>
### EnsurePostfix()

Ensure a string has the given postfix

<a name='M-FluentFTP-FtpExtensions-EnsurePrefix-System-String,System-String-'></a>
### EnsurePrefix()

Ensure a string has the given prefix

<a name='M-FluentFTP-FtpExtensions-EscapeStringLiteral-System-String-'></a>
### EscapeStringLiteral()

Escape a string into a valid C# string literal.
Implementation from StackOverflow - https://stackoverflow.com/a/14087738

<a name='M-FluentFTP-FtpExtensions-FileExistsInListing-FluentFTP-FtpListItem[],System-String-'></a>
### FileExistsInListing(fileList,path)

Checks if the given file exists in the given file listing.

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| fileList | [FluentFTP.FtpListItem[]](#T-FluentFTP-FtpListItem[] 'FluentFTP.FtpListItem[]') | The listing returned by GetListing |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full file path you want to check |

<a name='M-FluentFTP-FtpExtensions-FileExistsInNameListing-System-String[],System-String-'></a>
### FileExistsInNameListing(fileList,path)

Checks if the given file exists in the given file listing.
Supports servers that return:  1) full paths,  2) only filenames,  3) full paths without slash prefixed

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| fileList | [System.String[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String[] 'System.String[]') | The listing returned by GetNameListing |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full file path you want to check |

<a name='M-FluentFTP-FtpExtensions-FileSizeToString-System-Int32-'></a>
### FileSizeToString()

Converts a file size in bytes to a string representation (eg. 12345 becomes 12.3 KB)

<a name='M-FluentFTP-FtpExtensions-FileSizeToString-System-UInt32-'></a>
### FileSizeToString()

Converts a file size in bytes to a string representation (eg. 12345 becomes 12.3 KB)

<a name='M-FluentFTP-FtpExtensions-FileSizeToString-System-UInt64-'></a>
### FileSizeToString()

Converts a file size in bytes to a string representation (eg. 12345 becomes 12.3 KB)

<a name='M-FluentFTP-FtpExtensions-FileSizeToString-System-Int64-'></a>
### FileSizeToString()

Converts a file size in bytes to a string representation (eg. 12345 becomes 12.3 KB)

<a name='M-FluentFTP-FtpExtensions-FromAsync``5-System-Threading-Tasks-TaskFactory,System-Func{``0,``1,``2,``3,System-AsyncCallback,System-Object,System-IAsyncResult},System-Func{System-IAsyncResult,``4},``0,``1,``2,``3,System-Object-'></a>
### FromAsync\`\`5(factory,beginMethod,endMethod,arg1,arg2,arg3,arg4,state)

This creates a [Task\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.Tasks.Task`1 'System.Threading.Tasks.Task`1') that represents a pair of begin and end methods
that conform to the Asynchronous Programming Model pattern.  This extends the maximum amount of arguments from
 [](#o-System-Threading-TaskFactory-FromAsync 'System.Threading.TaskFactory.FromAsync') to 4 from a 3.

##### Returns

The created [Task\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.Tasks.Task`1 'System.Threading.Tasks.Task`1') that represents the asynchronous operation

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| factory | [System.Threading.Tasks.TaskFactory](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.Tasks.TaskFactory 'System.Threading.Tasks.TaskFactory') | The [TaskFactory](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.Tasks.TaskFactory 'System.Threading.Tasks.TaskFactory') used |
| beginMethod | [System.Func{\`\`0,\`\`1,\`\`2,\`\`3,System.AsyncCallback,System.Object,System.IAsyncResult}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Func 'System.Func{``0,``1,``2,``3,System.AsyncCallback,System.Object,System.IAsyncResult}') | The delegate that begins the asynchronous operation |
| endMethod | [System.Func{System.IAsyncResult,\`\`4}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Func 'System.Func{System.IAsyncResult,``4}') | The delegate that ends the asynchronous operation |
| arg1 | [\`\`0](#T-``0 '``0') | The first argument passed to the `beginMethod` delegate |
| arg2 | [\`\`1](#T-``1 '``1') | The second argument passed to the `beginMethod` delegate |
| arg3 | [\`\`2](#T-``2 '``2') | The third argument passed to the `beginMethod` delegate |
| arg4 | [\`\`3](#T-``3 '``3') | The forth argument passed to the `beginMethod` delegate |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | An object containing data to be used by the `beginMethod` delegate |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| TArg1 | The type of the first argument passed to the `beginMethod` delegate |
| TArg2 | The type of the second argument passed to the `beginMethod` delegate |
| TArg3 | The type of the third argument passed to the `beginMethod` delegate |
| TArg4 | The type of the forth argument passed to the `beginMethod` delegate |
| TResult | The type of the result. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | beginMethod is null
or
endMethod is null |

<a name='M-FluentFTP-FtpExtensions-GetFtpDate-System-String,System-Globalization-DateTimeStyles-'></a>
### GetFtpDate(date,style)

Tries to convert the string FTP date representation into a [DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') object

##### Returns

A [DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') object representing the date, or [MinValue](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime.MinValue 'System.DateTime.MinValue') if there was a problem

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| date | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The date |
| style | [System.Globalization.DateTimeStyles](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Globalization.DateTimeStyles 'System.Globalization.DateTimeStyles') | UTC/Local Time |

<a name='M-FluentFTP-FtpExtensions-GetFtpDirectoryName-System-String-'></a>
### GetFtpDirectoryName(path)

Gets the parent directory path (formatted for a FTP server)

##### Returns

The parent directory path

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The path |

<a name='M-FluentFTP-FtpExtensions-GetFtpFileName-System-String-'></a>
### GetFtpFileName(path)

Gets the file name and extension from the path

##### Returns

The file name

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The full path to the file |

<a name='M-FluentFTP-FtpExtensions-GetFtpPath-System-String-'></a>
### GetFtpPath(path)

Converts the specified path into a valid FTP file system path

##### Returns

A path formatted for FTP

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The file system path |

<a name='M-FluentFTP-FtpExtensions-GetFtpPath-System-String,System-String[]-'></a>
### GetFtpPath(path,segments)

Creates a valid FTP path by appending the specified segments to this string

##### Returns

A valid FTP path

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | This string |
| segments | [System.String[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String[] 'System.String[]') | The path segments to append |

<a name='M-FluentFTP-FtpExtensions-HasPermission-FluentFTP-FtpPermission,FluentFTP-FtpPermission-'></a>
### HasPermission()

Checks if the permission value has the given flag

<a name='M-FluentFTP-FtpExtensions-IsAbsolutePath-System-String-'></a>
### IsAbsolutePath()

Checks if this FTP path is a top level path

<a name='M-FluentFTP-FtpExtensions-IsBlank-System-String-'></a>
### IsBlank()

Checks if the string is null or 0 length.

<a name='M-FluentFTP-FtpExtensions-IsBlank-System-Collections-IList-'></a>
### IsBlank()

Checks if the array is null or 0 length.

<a name='M-FluentFTP-FtpExtensions-IsBlank-System-Collections-IEnumerable-'></a>
### IsBlank()

Checks if the array is null or 0 length.

<a name='M-FluentFTP-FtpExtensions-IsFtpRootDirectory-System-String-'></a>
### IsFtpRootDirectory(ftppath)

Checks if the given path is a root directory or working directory path

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ftppath | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') |  |

<a name='M-FluentFTP-FtpExtensions-IsKnownError-System-String,System-String[]-'></a>
### IsKnownError()

Checks if the reply contains any of the known error strings

<a name='M-FluentFTP-FtpExtensions-IsNullOrWhiteSpace-System-String-'></a>
### IsNullOrWhiteSpace()

Checks if every character in the string is whitespace, or the string is null.

<a name='M-FluentFTP-FtpExtensions-IsNumeric-System-String-'></a>
### IsNumeric()

Checks if all the characters in this string are digits or dots

<a name='M-FluentFTP-FtpExtensions-IsValidCombination-FluentFTP-FtpError-'></a>
### IsValidCombination(options)

Validates that the FtpError flags set are not in an invalid combination.

##### Returns

True if a valid combination, otherwise false

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| options | [FluentFTP.FtpError](#T-FluentFTP-FtpError 'FluentFTP.FtpError') | The error handling options set |

<a name='M-FluentFTP-FtpExtensions-ItemsToString-System-Object[]-'></a>
### ItemsToString()

Adds a prefix to the given strings, returns a new array.

<a name='M-FluentFTP-FtpExtensions-Join-System-String[],System-String-'></a>
### Join()

Join the given strings by a delimiter.

<a name='M-FluentFTP-FtpExtensions-Join-System-Collections-Generic-List{System-String},System-String-'></a>
### Join()

Join the given strings by a delimiter.

<a name='M-FluentFTP-FtpExtensions-SplitString-System-String-'></a>
### SplitString()

Split into fields by splitting on tokens

<a name='M-FluentFTP-FtpExtensions-ValidateFtpServer-System-Uri-'></a>
### ValidateFtpServer(uri)

Ensures that the URI points to a server, and not a directory or invalid path.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| uri | [System.Uri](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Uri 'System.Uri') |  |

<a name='T-FluentFTP-Rules-FtpFileExtensionRule'></a>
## FtpFileExtensionRule

Only accept files that have the given extension, or exclude files of a given extension.

<a name='M-FluentFTP-Rules-FtpFileExtensionRule-#ctor-System-Boolean,System-Collections-Generic-IList{System-String}-'></a>
### #ctor(whitelist,exts)

Only accept files that have the given extension, or exclude files of a given extension.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| whitelist | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | If true, only files of the given extension are downloaded. If false, files of the given extension are excluded. |
| exts | [System.Collections.Generic.IList{System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IList 'System.Collections.Generic.IList{System.String}') | The extensions to match |

<a name='F-FluentFTP-Rules-FtpFileExtensionRule-Exts'></a>
### Exts

The extensions to match

<a name='F-FluentFTP-Rules-FtpFileExtensionRule-Whitelist'></a>
### Whitelist

If true, only files of the given extension are downloaded. If false, files of the given extension are excluded.

<a name='M-FluentFTP-Rules-FtpFileExtensionRule-IsAllowed-FluentFTP-FtpListItem-'></a>
### IsAllowed()

Checks if the files has the given extension, or exclude files of the given extension.

<a name='T-FluentFTP-Rules-FtpFileNameRule'></a>
## FtpFileNameRule

Only accept files that have the given name, or exclude files of a given name.

<a name='M-FluentFTP-Rules-FtpFileNameRule-#ctor-System-Boolean,System-Collections-Generic-IList{System-String}-'></a>
### #ctor(whitelist,names)

Only accept files that have the given name, or exclude files of a given name.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| whitelist | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | If true, only files of the given name are downloaded. If false, files of the given name are excluded. |
| names | [System.Collections.Generic.IList{System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IList 'System.Collections.Generic.IList{System.String}') | The files names to match |

<a name='F-FluentFTP-Rules-FtpFileNameRule-Names'></a>
### Names

The files names to match

<a name='F-FluentFTP-Rules-FtpFileNameRule-Whitelist'></a>
### Whitelist

If true, only files of the given name are downloaded. If false, files of the given name are excluded.

<a name='M-FluentFTP-Rules-FtpFileNameRule-IsAllowed-FluentFTP-FtpListItem-'></a>
### IsAllowed()

Checks if the files has the given name, or exclude files of the given name.

<a name='T-FluentFTP-FtpFileSystemObjectSubType'></a>
## FtpFileSystemObjectSubType

Type of file system of object

<a name='F-FluentFTP-FtpFileSystemObjectSubType-ParentDirectory'></a>
### ParentDirectory

The parent directory.
(Only set when machine listing is available and type is 'pdir')

<a name='F-FluentFTP-FtpFileSystemObjectSubType-SelfDirectory'></a>
### SelfDirectory

The self directory.
(Only set when machine listing is available and type is 'cdir')

<a name='F-FluentFTP-FtpFileSystemObjectSubType-SubDirectory'></a>
### SubDirectory

A sub directory within the listed directory.
(Only set when machine listing is available and type is 'dir')

<a name='F-FluentFTP-FtpFileSystemObjectSubType-Unknown'></a>
### Unknown

The default subtype.

<a name='T-FluentFTP-FtpFileSystemObjectType'></a>
## FtpFileSystemObjectType

Type of file system of object

<a name='F-FluentFTP-FtpFileSystemObjectType-Directory'></a>
### Directory

A directory

<a name='F-FluentFTP-FtpFileSystemObjectType-File'></a>
### File

A file

<a name='F-FluentFTP-FtpFileSystemObjectType-Link'></a>
### Link

A symbolic link

<a name='T-FluentFTP-Rules-FtpFolderNameRule'></a>
## FtpFolderNameRule

Only accept folders that have the given name, or exclude folders of a given name.

<a name='M-FluentFTP-Rules-FtpFolderNameRule-#ctor-System-Boolean,System-Collections-Generic-IList{System-String}-'></a>
### #ctor(whitelist,names)

Only accept folders that have the given name, or exclude folders of a given name.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| whitelist | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | If true, only folders of the given name are downloaded. If false, folders of the given name are excluded. |
| names | [System.Collections.Generic.IList{System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IList 'System.Collections.Generic.IList{System.String}') | The folder names to match |

<a name='F-FluentFTP-Rules-FtpFolderNameRule-Names'></a>
### Names

The folder names to match

<a name='F-FluentFTP-Rules-FtpFolderNameRule-Whitelist'></a>
### Whitelist

If true, only folders of the given name are downloaded. If false, folders of the given name are excluded.

<a name='M-FluentFTP-Rules-FtpFolderNameRule-IsAllowed-FluentFTP-FtpListItem-'></a>
### IsAllowed()

Checks if the folders has the given name, or exclude folders of the given name.

<a name='T-FluentFTP-FtpFolderSyncMode'></a>
## FtpFolderSyncMode

Determines how we handle downloading and uploading folders

<a name='F-FluentFTP-FtpFolderSyncMode-Mirror'></a>
### Mirror

Dangerous but useful method!
Uploads/downloads all the missing files to update the server/local filesystem.
Deletes the extra files to ensure that the target is an exact mirror of the source.

<a name='F-FluentFTP-FtpFolderSyncMode-Update'></a>
### Update

Safe method!
Uploads/downloads all the missing files to update the server/local filesystem.

<a name='T-FluentFTP-FtpHash'></a>
## FtpHash

Represents a computed hash of an object
on the FTP server. See the following link
for more information:
http://tools.ietf.org/html/draft-bryan-ftpext-hash-02

<a name='M-FluentFTP-FtpHash-#ctor'></a>
### #ctor()

Creates an empty instance.

<a name='P-FluentFTP-FtpHash-Algorithm'></a>
### Algorithm

Gets the algorithm that was used to compute the hash

<a name='P-FluentFTP-FtpHash-IsValid'></a>
### IsValid

Gets a value indicating if this object represents a
valid hash response from the server.

<a name='P-FluentFTP-FtpHash-Value'></a>
### Value

Gets the computed hash returned by the server

<a name='M-FluentFTP-FtpHash-Verify-System-String-'></a>
### Verify(file)

Computes the hash for the specified file and compares
it to the value in this object. CRC hashes are not supported 
because there is no built-in support in the .net framework and
a CRC implementation exceeds the scope of this project. If you
attempt to call this on a CRC hash a [NotImplementedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.NotImplementedException 'System.NotImplementedException') will
be thrown.

##### Returns

True if the computed hash matches what's stored in this object.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| file | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The file to compute the hash for |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.NotImplementedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.NotImplementedException 'System.NotImplementedException') | Thrown if called on a CRC Hash |

<a name='M-FluentFTP-FtpHash-Verify-System-IO-Stream-'></a>
### Verify(istream)

Computes the hash for the specified stream and compares
it to the value in this object. CRC hashes are not supported 
because there is no built-in support in the .net framework and
a CRC implementation exceeds the scope of this project. If you
attempt to call this on a CRC hash a [NotImplementedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.NotImplementedException 'System.NotImplementedException') will
be thrown.

##### Returns

True if the computed hash matches what's stored in this object.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| istream | [System.IO.Stream](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.Stream 'System.IO.Stream') | The stream to compute the hash for |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.NotImplementedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.NotImplementedException 'System.NotImplementedException') | Thrown if called on a CRC Hash |

<a name='T-FluentFTP-FtpHashAlgorithm'></a>
## FtpHashAlgorithm

Different types of hashing algorithms for computing checksums.

<a name='F-FluentFTP-FtpHashAlgorithm-CRC'></a>
### CRC

CRC

<a name='F-FluentFTP-FtpHashAlgorithm-MD5'></a>
### MD5

MD5

<a name='F-FluentFTP-FtpHashAlgorithm-NONE'></a>
### NONE

HASH command is not supported

<a name='F-FluentFTP-FtpHashAlgorithm-SHA1'></a>
### SHA1

SHA-1

<a name='F-FluentFTP-FtpHashAlgorithm-SHA256'></a>
### SHA256

SHA-256

<a name='F-FluentFTP-FtpHashAlgorithm-SHA512'></a>
### SHA512

SHA-512

<a name='T-FluentFTP-Helpers-FtpHashAlgorithms'></a>
## FtpHashAlgorithms

Helper class to convert FtpHashAlgorithm

<a name='M-FluentFTP-Helpers-FtpHashAlgorithms-FromString-System-String-'></a>
### FromString(ftpHashAlgorithm)

Get FtpHashAlgorithm from it's string representation

##### Returns

The FtpHashAlgorithm

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ftpHashAlgorithm | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Name of the hash algorithm |

<a name='M-FluentFTP-Helpers-FtpHashAlgorithms-ToString-FluentFTP-FtpHashAlgorithm-'></a>
### ToString(ftpHashAlgorithm)

Get string representation of FtpHashAlgorithm

##### Returns

Name of the hash algorithm

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ftpHashAlgorithm | [FluentFTP.FtpHashAlgorithm](#T-FluentFTP-FtpHashAlgorithm 'FluentFTP.FtpHashAlgorithm') | FtpHashAlgorithm to be converted into string |

<a name='T-FluentFTP-Helpers-Parsers-FtpIBMParser'></a>
## FtpIBMParser

<a name='M-FluentFTP-Helpers-Parsers-FtpIBMParser-IsValid-FluentFTP-FtpClient,System-String[]-'></a>
### IsValid()

Checks if the given listing is a valid IBM OS/400 file listing

<a name='M-FluentFTP-Helpers-Parsers-FtpIBMParser-Parse-FluentFTP-FtpClient,System-String-'></a>
### Parse(client,record)

Parses IBM OS/400 format listings

##### Returns

FtpListItem if the item is able to be parsed

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| client | [FluentFTP.FtpClient](#T-FluentFTP-FtpClient 'FluentFTP.FtpClient') | The FTP client |
| record | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | A line from the listing |

<a name='M-FluentFTP-Helpers-Parsers-FtpIBMParser-ParseDateTime-FluentFTP-FtpClient,System-String-'></a>
### ParseDateTime()

Parses the last modified date from IBM OS/400 format listings

<a name='T-FluentFTP-FtpIpVersion'></a>
## FtpIpVersion

IP Versions to allow when connecting
to a server.

<a name='F-FluentFTP-FtpIpVersion-ANY'></a>
### ANY

Allow any supported version

<a name='F-FluentFTP-FtpIpVersion-IPv4'></a>
### IPv4

Internet Protocol Version 4

<a name='F-FluentFTP-FtpIpVersion-IPv6'></a>
### IPv6

Internet Protocol Version 6

<a name='T-FluentFTP-FtpListItem'></a>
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

<a name='T-FluentFTP-FtpListOption'></a>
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

<a name='T-FluentFTP-Exceptions-FtpListParseException'></a>
## FtpListParseException

This exception is thrown by FtpListParser.

<a name='M-FluentFTP-Exceptions-FtpListParseException-#ctor'></a>
### #ctor()

Creates a new FtpListParseException.

<a name='T-FluentFTP-FtpListParser'></a>
## FtpListParser

Parses a line from a file listing using the first successful parser, or the specified parser.
Returns an FtpListItem object representing the parsed line, or null if the line was unable to be parsed.

<a name='M-FluentFTP-FtpListParser-#ctor-FluentFTP-FtpClient-'></a>
### #ctor(client)

Initializes a new instance of the [FtpListParser](#T-FluentFTP-FtpListParser 'FluentFTP.FtpListParser') class.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| client | [FluentFTP.FtpClient](#T-FluentFTP-FtpClient 'FluentFTP.FtpClient') | An existing [FtpClient](#T-FluentFTP-FtpClient 'FluentFTP.FtpClient') object |

<a name='F-FluentFTP-FtpListParser-CurrentParser'></a>
### CurrentParser

current parser, or parser set by user

<a name='F-FluentFTP-FtpListParser-DetectedParser'></a>
### DetectedParser

parser calculated based on system type (SYST command)

<a name='F-FluentFTP-FtpListParser-HasTimeOffset'></a>
### HasTimeOffset

any time offset between server/client?

<a name='F-FluentFTP-FtpListParser-ParserConfirmed'></a>
### ParserConfirmed

if we have detected that the current parser is valid

<a name='F-FluentFTP-FtpListParser-TimeOffset'></a>
### TimeOffset

what is the time offset between server/client?

<a name='F-FluentFTP-FtpListParser-VMSNameHasVersion'></a>
### VMSNameHasVersion

Is the version number returned as part of the filename?

Some VMS FTP servers do not permit a file to be deleted unless
the filename includes the version number. Note that directories are
never returned with the version number.

<a name='F-FluentFTP-FtpListParser-client'></a>
### client

the FTP connection that owns this parser

<a name='F-FluentFTP-FtpListParser-m_parserLock'></a>
### m_parserLock

Used for synchronizing access to the Parsers collection

<a name='P-FluentFTP-FtpListParser-Parsers'></a>
### Parsers

Collection of parsers. Each parser object contains
a regex string that uses named groups, i.e., (?<group_name>foobar).
The support group names are modify for last write time, size for the
size and name for the name of the file system object. Each group name is
optional, if they are present then those values are retrieved from a 
successful match. In addition, each parser contains a Type property
which gets set in the FtpListItem object to distinguish between different
types of objects.

<a name='M-FluentFTP-FtpListParser-AddParser-FluentFTP-FtpListParser-Parser-'></a>
### AddParser(parser)

Adds a custom parser

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| parser | [FluentFTP.FtpListParser.Parser](#T-FluentFTP-FtpListParser-Parser 'FluentFTP.FtpListParser.Parser') | The parser delegate to add |

<a name='M-FluentFTP-FtpListParser-ClearParsers'></a>
### ClearParsers()

Removes all parser delegates

<a name='M-FluentFTP-FtpListParser-Init-FluentFTP-FtpOperatingSystem,FluentFTP-FtpParser-'></a>
### Init()

Try to auto-detect which parser is suitable given a system string.

<a name='M-FluentFTP-FtpListParser-InitParsers'></a>
### InitParsers()

Initializes the default list of parsers

<a name='M-FluentFTP-FtpListParser-IsParserValid-FluentFTP-FtpParser,System-String[]-'></a>
### IsParserValid()

Validate if the current parser is correct

<a name='M-FluentFTP-FtpListParser-ParseLegacy-System-String,System-String,System-Collections-Generic-List{FluentFTP-FtpCapability},FluentFTP-FtpClient-'></a>
### ParseLegacy(path,buf,capabilities)

Parses a line from a file listing using the first successful match in the Parsers collection.

##### Returns

A FtpListItem object representing the parsed line, null if the line was
unable to be parsed. If you have encountered an unsupported list type add a parser
to the public static Parsers collection of FtpListItem.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The source path of the file listing |
| buf | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | A line from the file listing |
| capabilities | [System.Collections.Generic.List{FluentFTP.FtpCapability}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.List 'System.Collections.Generic.List{FluentFTP.FtpCapability}') | Server capabilities |

<a name='M-FluentFTP-FtpListParser-ParseSingleLine-System-String,System-String,System-Collections-Generic-List{FluentFTP-FtpCapability},System-Boolean-'></a>
### ParseSingleLine()

Parse raw file from server into a file object, using the currently active parser.

<a name='M-FluentFTP-FtpListParser-RemoveParser-FluentFTP-FtpListParser-Parser-'></a>
### RemoveParser(parser)

Removes the specified parser

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| parser | [FluentFTP.FtpListParser.Parser](#T-FluentFTP-FtpListParser-Parser 'FluentFTP.FtpListParser.Parser') | The parser delegate to remove |

<a name='M-FluentFTP-FtpListParser-ValidateParser-System-String[]-'></a>
### ValidateParser()

Validate if the current parser is correct, or if another parser seems more appropriate.

<a name='T-FluentFTP-FtpLocalExists'></a>
## FtpLocalExists

Determines how we handle partially downloaded files

<a name='F-FluentFTP-FtpLocalExists-Append'></a>
### Append

Resume the download of a file if it is partially downloaded.
Appends to the file if it exists, by checking the length and adding the missing data.
If the file doesn't exist on disk, a new file is created.

<a name='F-FluentFTP-FtpLocalExists-Overwrite'></a>
### Overwrite

Restart the download of a file if it is partially downloaded.
Overwrites the file if it exists on disk.

<a name='F-FluentFTP-FtpLocalExists-Skip'></a>
### Skip

Blindly skip downloading the file if it exists on disk, without any more checks.
This is only included to be compatible with legacy behaviour.

<a name='T-FluentFTP-Helpers-Parsers-FtpMachineListParser'></a>
## FtpMachineListParser

<a name='M-FluentFTP-Helpers-Parsers-FtpMachineListParser-Parse-System-String,System-Collections-Generic-List{FluentFTP-FtpCapability},FluentFTP-FtpClient-'></a>
### Parse(record,capabilities,client)

Parses MLSD/MLST format listings

##### Returns

FtpListItem if the item is able to be parsed

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| record | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | A line from the listing |
| capabilities | [System.Collections.Generic.List{FluentFTP.FtpCapability}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.List 'System.Collections.Generic.List{FluentFTP.FtpCapability}') | Server capabilities |
| client | [FluentFTP.FtpClient](#T-FluentFTP-FtpClient 'FluentFTP.FtpClient') | The FTP client |

<a name='M-FluentFTP-Helpers-Parsers-FtpMachineListParser-ParseDateTime-System-String,FluentFTP-FtpListItem,FluentFTP-FtpClient-'></a>
### ParseDateTime()

Parses the date modified field from MLSD/MLST format listings

<a name='M-FluentFTP-Helpers-Parsers-FtpMachineListParser-ParseFileSize-System-String,FluentFTP-FtpListItem-'></a>
### ParseFileSize()

Parses the file size field from MLSD/MLST format listings

<a name='M-FluentFTP-Helpers-Parsers-FtpMachineListParser-ParsePermissions-System-String,FluentFTP-FtpListItem-'></a>
### ParsePermissions()

Parses the permissions from MLSD/MLST format listings

<a name='T-FluentFTP-Exceptions-FtpMissingSocketException'></a>
## FtpMissingSocketException

This exception is thrown by FtpSocketStream.

<a name='M-FluentFTP-Exceptions-FtpMissingSocketException-#ctor-System-Exception-'></a>
### #ctor(innerException)

Creates a new FtpMissingSocketException.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| innerException | [System.Exception](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Exception 'System.Exception') | The original exception. |

<a name='T-FluentFTP-Helpers-Parsers-FtpNonStopParser'></a>
## FtpNonStopParser

<a name='M-FluentFTP-Helpers-Parsers-FtpNonStopParser-IsValid-FluentFTP-FtpClient,System-String[]-'></a>
### IsValid()

Checks if the given listing is a valid NonStop file listing

<a name='M-FluentFTP-Helpers-Parsers-FtpNonStopParser-Parse-FluentFTP-FtpClient,System-String-'></a>
### Parse(client,record)

Parses NonStop format listings

##### Returns

FtpListItem if the item is able to be parsed

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| client | [FluentFTP.FtpClient](#T-FluentFTP-FtpClient 'FluentFTP.FtpClient') | The FTP client |
| record | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | A line from the listing |

<a name='M-FluentFTP-Helpers-Parsers-FtpNonStopParser-ParseDateTime-FluentFTP-FtpClient,System-String-'></a>
### ParseDateTime()

Parses the last modified date from NonStop format listings

<a name='M-FluentFTP-Helpers-Parsers-FtpNonStopParser-ParseDirAndFileSize-FluentFTP-FtpClient,System-String[],System-Boolean@,System-Int64@-'></a>
### ParseDirAndFileSize()

Parses the directory type and file size from NonStop format listings

<a name='T-FluentFTP-FtpOperatingSystem'></a>
## FtpOperatingSystem

Defines the operating system of the FTP server.

<a name='F-FluentFTP-FtpOperatingSystem-IBMOS400'></a>
### IBMOS400

Definitely IBM OS/400 server

<a name='F-FluentFTP-FtpOperatingSystem-IBMzOS'></a>
### IBMzOS

Definitely IBM z/OS server

<a name='F-FluentFTP-FtpOperatingSystem-SunOS'></a>
### SunOS

Definitely SUN OS/Solaris server

<a name='F-FluentFTP-FtpOperatingSystem-Unix'></a>
### Unix

Definitely Unix or AIX-based server

<a name='F-FluentFTP-FtpOperatingSystem-Unknown'></a>
### Unknown

Unknown operating system

<a name='F-FluentFTP-FtpOperatingSystem-VMS'></a>
### VMS

Definitely VMS or OpenVMS server

<a name='F-FluentFTP-FtpOperatingSystem-Windows'></a>
### Windows

Definitely Windows or Windows Server

<a name='T-FluentFTP-FtpOperator'></a>
## FtpOperator

<a name='F-FluentFTP-FtpOperator-BetweenRange'></a>
### BetweenRange

If the value is between the range of X and Y

<a name='F-FluentFTP-FtpOperator-Equals'></a>
### Equals

If the value is exactly equal to X

<a name='F-FluentFTP-FtpOperator-LessThan'></a>
### LessThan

If the value is less than X

<a name='F-FluentFTP-FtpOperator-LessThanOrEquals'></a>
### LessThanOrEquals

If the value is less than or equal to X

<a name='F-FluentFTP-FtpOperator-MoreThan'></a>
### MoreThan

If the value is more than X

<a name='F-FluentFTP-FtpOperator-MoreThanOrEquals'></a>
### MoreThanOrEquals

If the value is more than or equal to X

<a name='F-FluentFTP-FtpOperator-NotEquals'></a>
### NotEquals

If the value is anything except for X

<a name='F-FluentFTP-FtpOperator-OutsideRange'></a>
### OutsideRange

If the value is outside the range of X and Y

<a name='T-FluentFTP-FtpParser'></a>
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

<a name='T-FluentFTP-FtpPermission'></a>
## FtpPermission

Types of file permissions

<a name='F-FluentFTP-FtpPermission-Execute'></a>
### Execute

Executable

<a name='F-FluentFTP-FtpPermission-None'></a>
### None

No access

<a name='F-FluentFTP-FtpPermission-Read'></a>
### Read

Readable

<a name='F-FluentFTP-FtpPermission-Write'></a>
### Write

Writable

<a name='T-FluentFTP-FtpProfile'></a>
## FtpProfile

<a name='F-FluentFTP-FtpProfile-Credentials'></a>
### Credentials

The FTP username and password used to login

<a name='F-FluentFTP-FtpProfile-DataConnection'></a>
### DataConnection

A working Data Connection Type found for this profile

<a name='F-FluentFTP-FtpProfile-Encoding'></a>
### Encoding

A working Encoding setting found for this profile

<a name='F-FluentFTP-FtpProfile-Encryption'></a>
### Encryption

A working Encryption Mode found for this profile

<a name='F-FluentFTP-FtpProfile-Host'></a>
### Host

The host IP address or URL of the FTP server

<a name='F-FluentFTP-FtpProfile-Protocols'></a>
### Protocols

A working Ssl Protocol setting found for this profile

<a name='M-FluentFTP-FtpProfile-ToCode'></a>
### ToCode()

Generates valid C# code for this connection profile.

##### Returns



<a name='T-FluentFTP-FtpProgress'></a>
## FtpProgress

Class to report FTP file transfer progress during upload or download of files

<a name='M-FluentFTP-FtpProgress-#ctor-System-Double,System-Double,System-TimeSpan-'></a>
### #ctor()

Contructor for the class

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

Stores the index of the the file in the listing.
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

<a name='T-FluentFTP-FtpRemoteExists'></a>
## FtpRemoteExists

Defines the behavior for uploading/downloading files that already exist

<a name='F-FluentFTP-FtpRemoteExists-Append'></a>
### Append

Append to the file if it exists, by checking the length and adding the missing data.

<a name='F-FluentFTP-FtpRemoteExists-AppendNoCheck'></a>
### AppendNoCheck

Append to the file, but don't check if it exists and add missing data.
This might be required if you don't have permissions on the server to list files in the folder.
Only use this if you are SURE that the file does not exist on the server otherwise it can cause the UploadFile method to hang due to filesize mismatch.

<a name='F-FluentFTP-FtpRemoteExists-NoCheck'></a>
### NoCheck

Do not check if the file exists. A bit faster than the other options.
Only use this if you are SURE that the file does not exist on the server.
Otherwise it can cause the UploadFile method to hang due to filesize mismatch.

<a name='F-FluentFTP-FtpRemoteExists-Overwrite'></a>
### Overwrite

Overwrite the file if it exists.

<a name='F-FluentFTP-FtpRemoteExists-Skip'></a>
### Skip

Skip the file if it exists, without any more checks.

<a name='T-FluentFTP-FtpReply'></a>
## FtpReply

Represents a reply to an event on the server

<a name='P-FluentFTP-FtpReply-Code'></a>
### Code

The status code of the response

<a name='P-FluentFTP-FtpReply-ErrorMessage'></a>
### ErrorMessage

Gets the error message including any informational output
that was sent by the server. Sometimes the final response
line doesn't contain anything informative as to what was going
on with the server. Instead it may send information messages so
in an effort to give as meaningful as a response as possible
the informational messages will be included in the error.

<a name='P-FluentFTP-FtpReply-InfoMessages'></a>
### InfoMessages

Informational messages sent from the server

<a name='P-FluentFTP-FtpReply-Message'></a>
### Message

The message, if any, that the server sent with the response

<a name='P-FluentFTP-FtpReply-Success'></a>
### Success

General success or failure of the last command executed

<a name='P-FluentFTP-FtpReply-Type'></a>
### Type

The type of response received from the last command executed

<a name='T-FluentFTP-FtpResponseType'></a>
## FtpResponseType

The type of response the server responded with

<a name='F-FluentFTP-FtpResponseType-None'></a>
### None

No response

<a name='F-FluentFTP-FtpResponseType-PermanentNegativeCompletion'></a>
### PermanentNegativeCompletion

Permanent failure

<a name='F-FluentFTP-FtpResponseType-PositiveCompletion'></a>
### PositiveCompletion

Success

<a name='F-FluentFTP-FtpResponseType-PositiveIntermediate'></a>
### PositiveIntermediate

Success

<a name='F-FluentFTP-FtpResponseType-PositivePreliminary'></a>
### PositivePreliminary

Success

<a name='F-FluentFTP-FtpResponseType-TransientNegativeCompletion'></a>
### TransientNegativeCompletion

Temporary failure

<a name='T-FluentFTP-FtpResult'></a>
## FtpResult

Stores the result of a file transfer when UploadDirectory or DownloadDirectory is used.

<a name='F-FluentFTP-FtpResult-Exception'></a>
### Exception

Gets the error that occuring during transfering this file, if any.

<a name='F-FluentFTP-FtpResult-IsDownload'></a>
### IsDownload

Returns true if the file was downloaded, false if it was uploaded.

<a name='F-FluentFTP-FtpResult-IsFailed'></a>
### IsFailed

Was there an error during transfer? You can read the Exception property for more details.

<a name='F-FluentFTP-FtpResult-IsSkipped'></a>
### IsSkipped

Was the file skipped?

<a name='F-FluentFTP-FtpResult-IsSkippedByRule'></a>
### IsSkippedByRule

Was the file skipped due to failing the rule condition?

<a name='F-FluentFTP-FtpResult-IsSuccess'></a>
### IsSuccess

Returns true if the file was downloaded/uploaded, or the file was already existing with the same file size.

<a name='F-FluentFTP-FtpResult-Name'></a>
### Name

Gets the name and extension of the file.

<a name='F-FluentFTP-FtpResult-Size'></a>
### Size

Gets the size of the file.

<a name='F-FluentFTP-FtpResult-Type'></a>
### Type

Gets the type of file system object.

<a name='P-FluentFTP-FtpResult-LocalPath'></a>
### LocalPath

Stores the absolute local path of the the current file being transfered.

<a name='P-FluentFTP-FtpResult-RemotePath'></a>
### RemotePath

Stores the absolute remote path of the the current file being transfered.

<a name='M-FluentFTP-FtpResult-ToListItem-System-Boolean-'></a>
### ToListItem()

Convert this result to a FTP list item.

<a name='T-FluentFTP-Rules-FtpRule'></a>
## FtpRule

Base class used for all FTP Rules. Extend this class to create custom rules.
You only need to provide an implementation for IsAllowed, and add any custom arguments that you require.

<a name='M-FluentFTP-Rules-FtpRule-IsAllAllowed-System-Collections-Generic-List{FluentFTP-Rules-FtpRule},FluentFTP-FtpListItem-'></a>
### IsAllAllowed()

Returns true if the object has passed all the rules.

<a name='M-FluentFTP-Rules-FtpRule-IsAllowed-FluentFTP-FtpListItem-'></a>
### IsAllowed()

Returns true if the object has passed this rules.

<a name='T-FluentFTP-FtpSecurityNotAvailableException'></a>
## FtpSecurityNotAvailableException

Exception is thrown when encryption could not be negotiated by the server

<a name='M-FluentFTP-FtpSecurityNotAvailableException-#ctor'></a>
### #ctor()

Default constructor

<a name='M-FluentFTP-FtpSecurityNotAvailableException-#ctor-System-String-'></a>
### #ctor(message)

Custom error message

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| message | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Error message |

<a name='M-FluentFTP-FtpSecurityNotAvailableException-#ctor-System-Runtime-Serialization-SerializationInfo,System-Runtime-Serialization-StreamingContext-'></a>
### #ctor()

Must be implemented so every Serializer can Deserialize the Exception

<a name='T-FluentFTP-FtpServer'></a>
## FtpServer

Defines the type of the FTP server software.
Add constants here as you add detection scripts for individual server types.

<a name='F-FluentFTP-FtpServer-BFTPd'></a>
### BFTPd

Definitely BFTPd server

<a name='F-FluentFTP-FtpServer-Cerberus'></a>
### Cerberus

Definitely Cerberus FTP server

<a name='F-FluentFTP-FtpServer-CrushFTP'></a>
### CrushFTP

Definitely CrushFTP server

<a name='F-FluentFTP-FtpServer-FTP2S3Gateway'></a>
### FTP2S3Gateway

Definitely FTP2S3 gateway server

<a name='F-FluentFTP-FtpServer-FileZilla'></a>
### FileZilla

Definitely FileZilla server

<a name='F-FluentFTP-FtpServer-GlobalScapeEFT'></a>
### GlobalScapeEFT

Definitely GlobalScape EFT server

<a name='F-FluentFTP-FtpServer-HomegateFTP'></a>
### HomegateFTP

Definitely Homegate FTP server

<a name='F-FluentFTP-FtpServer-IBMzOSFTP'></a>
### IBMzOSFTP

Definitely IBM z/OS FTP server

<a name='F-FluentFTP-FtpServer-NonStopTandem'></a>
### NonStopTandem

Definitely HP NonStop/Tandem server

<a name='F-FluentFTP-FtpServer-OpenVMS'></a>
### OpenVMS

Definitely OpenVMS server

<a name='F-FluentFTP-FtpServer-ProFTPD'></a>
### ProFTPD

Definitely ProFTPD server

<a name='F-FluentFTP-FtpServer-PureFTPd'></a>
### PureFTPd

Definitely PureFTPd server

<a name='F-FluentFTP-FtpServer-ServU'></a>
### ServU

Definitely Serv-U server

<a name='F-FluentFTP-FtpServer-SolarisFTP'></a>
### SolarisFTP

Definitely Sun OS Solaris FTP server

<a name='F-FluentFTP-FtpServer-Unknown'></a>
### Unknown

Unknown FTP server software

<a name='F-FluentFTP-FtpServer-VsFTPd'></a>
### VsFTPd

Definitely VsFTPd server

<a name='F-FluentFTP-FtpServer-WindowsCE'></a>
### WindowsCE

Definitely Windows CE FTP server

<a name='F-FluentFTP-FtpServer-WindowsServerIIS'></a>
### WindowsServerIIS

Definitely Windows Server/IIS FTP server

<a name='F-FluentFTP-FtpServer-WuFTPd'></a>
### WuFTPd

Definitely WuFTPd server

<a name='F-FluentFTP-FtpServer-XLight'></a>
### XLight

Definitely XLight FTP server

<a name='F-FluentFTP-FtpServer-glFTPd'></a>
### glFTPd

Definitely glFTPd server

<a name='T-FluentFTP-Servers-FtpServerSpecificHandler'></a>
## FtpServerSpecificHandler

<a name='M-FluentFTP-Servers-FtpServerSpecificHandler-AssumeCapabilities-FluentFTP-FtpClient,System-Collections-Generic-List{FluentFTP-FtpCapability},FluentFTP-FtpHashAlgorithm@-'></a>
### AssumeCapabilities()

Assume the FTP Server's capabilities if it does not support the FEAT command.

<a name='M-FluentFTP-Servers-FtpServerSpecificHandler-DetectFtpOSBySyst-FluentFTP-FtpClient-'></a>
### DetectFtpOSBySyst()

Detect the FTP Server based on the response to the SYST connection command.
Its a fallback method if the server did not send an identifying welcome message.

<a name='M-FluentFTP-Servers-FtpServerSpecificHandler-DetectFtpServer-FluentFTP-FtpClient,FluentFTP-FtpReply-'></a>
### DetectFtpServer()

Detect the FTP Server based on the welcome message sent by the server after getting the 220 connection command.
Its the primary method.

<a name='M-FluentFTP-Servers-FtpServerSpecificHandler-DetectFtpServerBySyst-FluentFTP-FtpClient-'></a>
### DetectFtpServerBySyst()

Detect the FTP Server based on the response to the SYST connection command.
Its a fallback method if the server did not send an identifying welcome message.

<a name='M-FluentFTP-Servers-FtpServerSpecificHandler-GetFeatures-FluentFTP-FtpClient,System-Collections-Generic-List{FluentFTP-FtpCapability},FluentFTP-FtpHashAlgorithm@,System-String[]-'></a>
### GetFeatures()

Populates the capabilities flags based on capabilities given in the list of strings.

<a name='M-FluentFTP-Servers-FtpServerSpecificHandler-IsAbsolutePath-FluentFTP-FtpClient,System-String-'></a>
### IsAbsolutePath()

Checks for server-specific absolute paths

<a name='M-FluentFTP-Servers-FtpServerSpecificHandler-SupportsRecursiveList-FluentFTP-FtpClient-'></a>
### SupportsRecursiveList()

Detect if your FTP server supports the recursive LIST command (LIST -R).
If you know for sure that this is supported, return true here.

<a name='T-FluentFTP-Servers-FtpServerStrings'></a>
## FtpServerStrings

<a name='F-FluentFTP-Servers-FtpServerStrings-fileNotFound'></a>
### fileNotFound

Error messages returned by various servers when a file does not exist.
Instead of throwing an error, we use these to detect and handle the file detection properly.
MUST BE LOWER CASE!

<a name='F-FluentFTP-Servers-FtpServerStrings-fileSizeNotInASCII'></a>
### fileSizeNotInASCII

Error messages returned by various servers when a file size is not supported in ASCII mode.
MUST BE LOWER CASE!

<a name='F-FluentFTP-Servers-FtpServerStrings-folderExists'></a>
### folderExists

Error messages returned by various servers when a folder already exists.
Instead of throwing an error, we use these to detect and handle the folder creation properly.
MUST BE LOWER CASE!

<a name='F-FluentFTP-Servers-FtpServerStrings-unexpectedEOF'></a>
### unexpectedEOF

Error messages returned by various servers when a file transfer temporarily failed.
MUST BE LOWER CASE!

<a name='T-FluentFTP-Rules-FtpSizeRule'></a>
## FtpSizeRule

Only accept files that are of the given size, or within the given range of sizes.

<a name='M-FluentFTP-Rules-FtpSizeRule-#ctor-FluentFTP-FtpOperator,System-Int64,System-Int64-'></a>
### #ctor(ruleOperator,x,y)

Only accept files that are of the given size, or within the given range of sizes.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ruleOperator | [FluentFTP.FtpOperator](#T-FluentFTP-FtpOperator 'FluentFTP.FtpOperator') | Which operator to use |
| x | [System.Int64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int64 'System.Int64') | The first value, required for all operators |
| y | [System.Int64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int64 'System.Int64') | The second value, only required for BetweenRange and OutsideRange operators. |

<a name='F-FluentFTP-Rules-FtpSizeRule-Operator'></a>
### Operator

Which operator to use

<a name='F-FluentFTP-Rules-FtpSizeRule-X'></a>
### X

The first value, required for all operators

<a name='F-FluentFTP-Rules-FtpSizeRule-Y'></a>
### Y

The second value, only required for BetweenRange and OutsideRange operators

<a name='M-FluentFTP-Rules-FtpSizeRule-IsAllowed-FluentFTP-FtpListItem-'></a>
### IsAllowed()

Checks if the file is of the given size, or within the given range of sizes.

<a name='T-FluentFTP-FtpSocketStream'></a>
## FtpSocketStream

Stream class used for talking. Used by FtpClient, extended by FtpDataStream

<a name='F-FluentFTP-FtpSocketStream-m_lastActivity'></a>
### m_lastActivity

Used for tacking read/write activity on the socket
to determine if Poll() should be used to test for
socket connectivity. The socket in this class will
not know it has been disconnected if the remote host
closes the connection first. Using Poll() avoids 
the exception that would be thrown when trying to
read or write to the disconnected socket.

<a name='P-FluentFTP-FtpSocketStream-BaseStream'></a>
### BaseStream

Gets the underlying stream, could be a NetworkStream or SslStream

<a name='P-FluentFTP-FtpSocketStream-CanRead'></a>
### CanRead

Gets a value indicating if this stream can be read

<a name='P-FluentFTP-FtpSocketStream-CanSeek'></a>
### CanSeek

Gets a value indicating if this stream if seekable

<a name='P-FluentFTP-FtpSocketStream-CanWrite'></a>
### CanWrite

Gets a value indicating if this stream can be written to

<a name='P-FluentFTP-FtpSocketStream-ConnectTimeout'></a>
### ConnectTimeout

Gets or sets the length of time milliseconds to wait
for a connection succeed before giving up. The default
is 30000 (30 seconds).

<a name='P-FluentFTP-FtpSocketStream-IsConnected'></a>
### IsConnected

Gets a value indicating if this socket stream is connected

<a name='P-FluentFTP-FtpSocketStream-IsEncrypted'></a>
### IsEncrypted

Gets a value indicating if encryption is being used

<a name='P-FluentFTP-FtpSocketStream-Length'></a>
### Length

Gets the length of the stream

<a name='P-FluentFTP-FtpSocketStream-LocalEndPoint'></a>
### LocalEndPoint

Gets the local end point of the socket

<a name='P-FluentFTP-FtpSocketStream-NetworkStream'></a>
### NetworkStream

The non-encrypted stream

<a name='P-FluentFTP-FtpSocketStream-Position'></a>
### Position

Gets the current position of the stream. Trying to
set this property throws an InvalidOperationException()

<a name='P-FluentFTP-FtpSocketStream-ReadTimeout'></a>
### ReadTimeout

Gets or sets the amount of time to wait for a read operation to complete. Default
value is Timeout.Infinite.

<a name='P-FluentFTP-FtpSocketStream-RemoteEndPoint'></a>
### RemoteEndPoint

Gets the remote end point of the socket

<a name='P-FluentFTP-FtpSocketStream-Socket'></a>
### Socket

The socket used for talking

<a name='P-FluentFTP-FtpSocketStream-SocketDataAvailable'></a>
### SocketDataAvailable

Gets the number of available bytes on the socket, 0 if the
socket has not been initialized. This property is used internally
by FtpClient in an effort to detect disconnections and gracefully
reconnect the control connection.

<a name='P-FluentFTP-FtpSocketStream-SocketPollInterval'></a>
### SocketPollInterval

Gets or sets the length of time in milliseconds
that must pass since the last socket activity
before calling Poll() on the socket to test for
connectivity. Setting this interval too low will
have a negative impact on performance. Setting this
interval to 0 disables Poll()'ing all together.
The default value is 15 seconds.

<a name='P-FluentFTP-FtpSocketStream-SslStream'></a>
### SslStream

The encrypted stream

<a name='M-FluentFTP-FtpSocketStream-Accept'></a>
### Accept()

Accepts a connection from a listening socket

<a name='M-FluentFTP-FtpSocketStream-AcceptAsync'></a>
### AcceptAsync()

Accepts a connection from a listening socket

<a name='M-FluentFTP-FtpSocketStream-ActivateEncryption-System-String-'></a>
### ActivateEncryption(targethost)

Activates SSL on this stream using default protocols. Fires the ValidateCertificate event. 
If this event is not handled and there are SslPolicyErrors present, the certificate will 
not be accepted.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| targethost | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The host to authenticate the certificate against |

<a name='M-FluentFTP-FtpSocketStream-ActivateEncryption-System-String,System-Security-Cryptography-X509Certificates-X509CertificateCollection-'></a>
### ActivateEncryption(targethost,clientCerts)

Activates SSL on this stream using default protocols. Fires the ValidateCertificate event.
If this event is not handled and there are SslPolicyErrors present, the certificate will 
not be accepted.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| targethost | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The host to authenticate the certificate against |
| clientCerts | [System.Security.Cryptography.X509Certificates.X509CertificateCollection](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Security.Cryptography.X509Certificates.X509CertificateCollection 'System.Security.Cryptography.X509Certificates.X509CertificateCollection') | A collection of client certificates to use when authenticating the SSL stream |

<a name='M-FluentFTP-FtpSocketStream-ActivateEncryption-System-String,System-Security-Cryptography-X509Certificates-X509CertificateCollection,System-Security-Authentication-SslProtocols-'></a>
### ActivateEncryption(targethost,clientCerts,sslProtocols)

Activates SSL on this stream using the specified protocols. Fires the ValidateCertificate event.
If this event is not handled and there are SslPolicyErrors present, the certificate will 
not be accepted.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| targethost | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The host to authenticate the certificate against |
| clientCerts | [System.Security.Cryptography.X509Certificates.X509CertificateCollection](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Security.Cryptography.X509Certificates.X509CertificateCollection 'System.Security.Cryptography.X509Certificates.X509CertificateCollection') | A collection of client certificates to use when authenticating the SSL stream |
| sslProtocols | [System.Security.Authentication.SslProtocols](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Security.Authentication.SslProtocols 'System.Security.Authentication.SslProtocols') | A bitwise parameter for supported encryption protocols. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.Security.Authentication.AuthenticationException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Security.Authentication.AuthenticationException 'System.Security.Authentication.AuthenticationException') | Thrown when authentication fails |

<a name='M-FluentFTP-FtpSocketStream-ActivateEncryptionAsync-System-String-'></a>
### ActivateEncryptionAsync(targethost)

Activates SSL on this stream using default protocols. Fires the ValidateCertificate event. 
If this event is not handled and there are SslPolicyErrors present, the certificate will 
not be accepted.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| targethost | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The host to authenticate the certificate against |

<a name='M-FluentFTP-FtpSocketStream-ActivateEncryptionAsync-System-String,System-Security-Cryptography-X509Certificates-X509CertificateCollection-'></a>
### ActivateEncryptionAsync(targethost,clientCerts)

Activates SSL on this stream using default protocols. Fires the ValidateCertificate event.
If this event is not handled and there are SslPolicyErrors present, the certificate will 
not be accepted.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| targethost | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The host to authenticate the certificate against |
| clientCerts | [System.Security.Cryptography.X509Certificates.X509CertificateCollection](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Security.Cryptography.X509Certificates.X509CertificateCollection 'System.Security.Cryptography.X509Certificates.X509CertificateCollection') | A collection of client certificates to use when authenticating the SSL stream |

<a name='M-FluentFTP-FtpSocketStream-ActivateEncryptionAsync-System-String,System-Security-Cryptography-X509Certificates-X509CertificateCollection,System-Security-Authentication-SslProtocols-'></a>
### ActivateEncryptionAsync(targethost,clientCerts,sslProtocols)

Activates SSL on this stream using the specified protocols. Fires the ValidateCertificate event.
If this event is not handled and there are SslPolicyErrors present, the certificate will 
not be accepted.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| targethost | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The host to authenticate the certificate against |
| clientCerts | [System.Security.Cryptography.X509Certificates.X509CertificateCollection](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Security.Cryptography.X509Certificates.X509CertificateCollection 'System.Security.Cryptography.X509Certificates.X509CertificateCollection') | A collection of client certificates to use when authenticating the SSL stream |
| sslProtocols | [System.Security.Authentication.SslProtocols](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Security.Authentication.SslProtocols 'System.Security.Authentication.SslProtocols') | A bitwise parameter for supported encryption protocols. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.Security.Authentication.AuthenticationException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Security.Authentication.AuthenticationException 'System.Security.Authentication.AuthenticationException') | Thrown when authentication fails |

<a name='M-FluentFTP-FtpSocketStream-BeginAccept-System-AsyncCallback,System-Object-'></a>
### BeginAccept(callback,state)

Asynchronously accepts a connection from a listening socket

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| callback | [System.AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') |  |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') |  |

<a name='M-FluentFTP-FtpSocketStream-Connect-System-String,System-Int32,FluentFTP-FtpIpVersion-'></a>
### Connect(host,port,ipVersions)

Connect to the specified host

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| host | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The host to connect to |
| port | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The port to connect to |
| ipVersions | [FluentFTP.FtpIpVersion](#T-FluentFTP-FtpIpVersion 'FluentFTP.FtpIpVersion') | Internet Protocol versions to support during the connection phase |

<a name='M-FluentFTP-FtpSocketStream-ConnectAsync-System-String,System-Int32,FluentFTP-FtpIpVersion,System-Threading-CancellationToken-'></a>
### ConnectAsync(host,port,ipVersions,token)

Connect to the specified host

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| host | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The host to connect to |
| port | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The port to connect to |
| ipVersions | [FluentFTP.FtpIpVersion](#T-FluentFTP-FtpIpVersion 'FluentFTP.FtpIpVersion') | Internet Protocol versions to support during the connection phase |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

<a name='M-FluentFTP-FtpSocketStream-CreateBufferStream'></a>
### CreateBufferStream()

Conditionally create a SSL BufferStream based on the configuration in FtpClient.SslBuffering.

<a name='M-FluentFTP-FtpSocketStream-DeactivateEncryption'></a>
### DeactivateEncryption()

Deactivates SSL on this stream using the specified protocols and reverts back to plain-text FTP.

<a name='M-FluentFTP-FtpSocketStream-Dispose-System-Boolean-'></a>
### Dispose()

Disconnects from server

<a name='M-FluentFTP-FtpSocketStream-EndAccept-System-IAsyncResult-'></a>
### EndAccept(ar)

Completes a BeginAccept() operation

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ar | [System.IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') | IAsyncResult returned from BeginAccept |

<a name='M-FluentFTP-FtpSocketStream-Flush'></a>
### Flush()

Flushes the stream

<a name='M-FluentFTP-FtpSocketStream-FlushAsync-System-Threading-CancellationToken-'></a>
### FlushAsync(token)

Flushes the stream asynchronously

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | The [CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') for this task |

<a name='M-FluentFTP-FtpSocketStream-GetBufferStream'></a>
### GetBufferStream()

If SSL Buffering is enabled it returns the BufferStream, else returns the internal NetworkStream.

##### Returns



<a name='M-FluentFTP-FtpSocketStream-Listen-System-Net-IPAddress,System-Int32-'></a>
### Listen(address,port)

Instructs this stream to listen for connections on the specified address and port

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| address | [System.Net.IPAddress](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Net.IPAddress 'System.Net.IPAddress') | The address to listen on |
| port | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The port to listen on |

<a name='M-FluentFTP-FtpSocketStream-OnValidateCertificate-System-Security-Cryptography-X509Certificates-X509Certificate,System-Security-Cryptography-X509Certificates-X509Chain,System-Net-Security-SslPolicyErrors-'></a>
### OnValidateCertificate(certificate,chain,errors)

Fires the SSL certificate validation event

##### Returns

True if it was accepted, false otherwise

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| certificate | [System.Security.Cryptography.X509Certificates.X509Certificate](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Security.Cryptography.X509Certificates.X509Certificate 'System.Security.Cryptography.X509Certificates.X509Certificate') | Certificate being validated |
| chain | [System.Security.Cryptography.X509Certificates.X509Chain](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Security.Cryptography.X509Certificates.X509Chain 'System.Security.Cryptography.X509Certificates.X509Chain') | Certificate chain |
| errors | [System.Net.Security.SslPolicyErrors](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Net.Security.SslPolicyErrors 'System.Net.Security.SslPolicyErrors') | Policy errors if any |

<a name='M-FluentFTP-FtpSocketStream-RawSocketRead-System-Byte[]-'></a>
### RawSocketRead(buffer)

Bypass the stream and read directly off the socket.

##### Returns

The number of bytes read

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| buffer | [System.Byte[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte[] 'System.Byte[]') | The buffer to read into |

<a name='M-FluentFTP-FtpSocketStream-RawSocketReadAsync-System-Byte[],System-Threading-CancellationToken-'></a>
### RawSocketReadAsync(buffer,token)

Bypass the stream and read directly off the socket.

##### Returns

The number of bytes read

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| buffer | [System.Byte[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte[] 'System.Byte[]') | The buffer to read into |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | Cancellation Token |

<a name='M-FluentFTP-FtpSocketStream-Read-System-Byte[],System-Int32,System-Int32-'></a>
### Read(buffer,offset,count)

Reads data from the stream

##### Returns

The amount of bytes read from the stream

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| buffer | [System.Byte[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte[] 'System.Byte[]') | Buffer to read into |
| offset | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Where in the buffer to start |
| count | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Number of bytes to be read |

<a name='M-FluentFTP-FtpSocketStream-ReadAllLines-System-Text-Encoding,System-Int32-'></a>
### ReadAllLines(encoding,bufferSize)

Reads all line from the socket

##### Returns

A list of lines from the stream

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| encoding | [System.Text.Encoding](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Text.Encoding 'System.Text.Encoding') | The type of encoding used to convert from byte[] to string |
| bufferSize | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The size of the buffer |

<a name='M-FluentFTP-FtpSocketStream-ReadAllLinesAsync-System-Text-Encoding,System-Int32,System-Threading-CancellationToken-'></a>
### ReadAllLinesAsync(encoding,bufferSize)

Reads all line from the socket

##### Returns

A list of lines from the stream

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| encoding | [System.Text.Encoding](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Text.Encoding 'System.Text.Encoding') | The type of encoding used to convert from byte[] to string |
| bufferSize | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The size of the buffer |

<a name='M-FluentFTP-FtpSocketStream-ReadAsync-System-Byte[],System-Int32,System-Int32,System-Threading-CancellationToken-'></a>
### ReadAsync(buffer,offset,count,token)

Reads data from the stream

##### Returns

The amount of bytes read from the stream

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| buffer | [System.Byte[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte[] 'System.Byte[]') | Buffer to read into |
| offset | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Where in the buffer to start |
| count | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Number of bytes to be read |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | The [CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') for this task |

<a name='M-FluentFTP-FtpSocketStream-ReadLine-System-Text-Encoding-'></a>
### ReadLine(encoding)

Reads a line from the socket

##### Returns

A line from the stream, null if there is nothing to read

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| encoding | [System.Text.Encoding](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Text.Encoding 'System.Text.Encoding') | The type of encoding used to convert from byte[] to string |

<a name='M-FluentFTP-FtpSocketStream-ReadLineAsync-System-Text-Encoding,System-Threading-CancellationToken-'></a>
### ReadLineAsync(encoding,token)

Reads a line from the socket asynchronously

##### Returns

A line from the stream, null if there is nothing to read

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| encoding | [System.Text.Encoding](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Text.Encoding 'System.Text.Encoding') | The type of encoding used to convert from byte[] to string |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | The [CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') for this task |

<a name='M-FluentFTP-FtpSocketStream-Seek-System-Int64,System-IO-SeekOrigin-'></a>
### Seek(offset,origin)

Throws an InvalidOperationException

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| offset | [System.Int64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int64 'System.Int64') | Ignored |
| origin | [System.IO.SeekOrigin](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.SeekOrigin 'System.IO.SeekOrigin') | Ignored |

<a name='M-FluentFTP-FtpSocketStream-SetLength-System-Int64-'></a>
### SetLength(value)

Throws an InvalidOperationException

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [System.Int64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int64 'System.Int64') | Ignored |

<a name='M-FluentFTP-FtpSocketStream-SetSocketOption-System-Net-Sockets-SocketOptionLevel,System-Net-Sockets-SocketOptionName,System-Boolean-'></a>
### SetSocketOption(level,name,value)

Sets socket options on the underlying socket

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| level | [System.Net.Sockets.SocketOptionLevel](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Net.Sockets.SocketOptionLevel 'System.Net.Sockets.SocketOptionLevel') | SocketOptionLevel |
| name | [System.Net.Sockets.SocketOptionName](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Net.Sockets.SocketOptionName 'System.Net.Sockets.SocketOptionName') | SocketOptionName |
| value | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | SocketOptionValue |

<a name='M-FluentFTP-FtpSocketStream-Write-System-Byte[],System-Int32,System-Int32-'></a>
### Write(buffer,offset,count)

Writes data to the stream

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| buffer | [System.Byte[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte[] 'System.Byte[]') | Buffer to write to stream |
| offset | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Where in the buffer to start |
| count | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Number of bytes to be read |

<a name='M-FluentFTP-FtpSocketStream-WriteAsync-System-Byte[],System-Int32,System-Int32,System-Threading-CancellationToken-'></a>
### WriteAsync(buffer,offset,count,token)

Writes data to the stream asynchronously

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| buffer | [System.Byte[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Byte[] 'System.Byte[]') | Buffer to write to stream |
| offset | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Where in the buffer to start |
| count | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Number of bytes to be read |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | The [CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') for this task |

<a name='M-FluentFTP-FtpSocketStream-WriteLine-System-Text-Encoding,System-String-'></a>
### WriteLine(encoding,buf)

Writes a line to the stream using the specified encoding

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| encoding | [System.Text.Encoding](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Text.Encoding 'System.Text.Encoding') | Encoding used for writing the line |
| buf | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The data to write |

<a name='M-FluentFTP-FtpSocketStream-WriteLineAsync-System-Text-Encoding,System-String,System-Threading-CancellationToken-'></a>
### WriteLineAsync(encoding,buf,token)

Writes a line to the stream using the specified encoding asynchronously

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| encoding | [System.Text.Encoding](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Text.Encoding 'System.Text.Encoding') | Encoding used for writing the line |
| buf | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The data to write |
| token | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | The [CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') for this task |

<a name='T-FluentFTP-FtpSocketStreamSslValidation'></a>
## FtpSocketStreamSslValidation

Event fired if a bad SSL certificate is encountered. This even is used internally; if you
don't have a specific reason for using it you are probably looking for FtpSslValidation.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| stream | [T:FluentFTP.FtpSocketStreamSslValidation](#T-T-FluentFTP-FtpSocketStreamSslValidation 'T:FluentFTP.FtpSocketStreamSslValidation') |  |

<a name='T-FluentFTP-FtpSpecialPermissions'></a>
## FtpSpecialPermissions

Types of special UNIX permissions

<a name='F-FluentFTP-FtpSpecialPermissions-None'></a>
### None

No special permissions are set

<a name='F-FluentFTP-FtpSpecialPermissions-SetGroupID'></a>
### SetGroupID

SGID bit is set

<a name='F-FluentFTP-FtpSpecialPermissions-SetUserID'></a>
### SetUserID

SUID bit is set

<a name='F-FluentFTP-FtpSpecialPermissions-Sticky'></a>
### Sticky

Sticky bit is set

<a name='T-FluentFTP-FtpSslStream'></a>
## FtpSslStream

.NET SslStream doesn't close TLS connection properly.
It does not send the close_notify alert before closing the connection.
FtpSslStream uses unsafe code to do that.
This is required when we want to downgrade the connection to plaintext using CCC command.
Thanks to Neco @ https://stackoverflow.com/questions/237807/net-sslstream-doesnt-close-tls-connection-properly/22626756#22626756

<a name='T-FluentFTP-FtpSslValidation'></a>
## FtpSslValidation

Event is fired when a SSL certificate needs to be validated

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| control | [T:FluentFTP.FtpSslValidation](#T-T-FluentFTP-FtpSslValidation 'T:FluentFTP.FtpSslValidation') | The control connection that triggered the event |

<a name='T-FluentFTP-FtpSslValidationEventArgs'></a>
## FtpSslValidationEventArgs

Event args for the FtpSslValidationError delegate

<a name='P-FluentFTP-FtpSslValidationEventArgs-Accept'></a>
### Accept

Gets or sets a value indicating if this certificate should be accepted. The default
value is false. If the certificate is not accepted, an AuthenticationException will
be thrown.

<a name='P-FluentFTP-FtpSslValidationEventArgs-Certificate'></a>
### Certificate

The certificate to be validated

<a name='P-FluentFTP-FtpSslValidationEventArgs-Chain'></a>
### Chain

The certificate chain

<a name='P-FluentFTP-FtpSslValidationEventArgs-PolicyErrors'></a>
### PolicyErrors

Validation errors, if any.

<a name='T-FluentFTP-FtpTrace'></a>
## FtpTrace

Used for transaction logging and debug information.

<a name='P-FluentFTP-FtpTrace-EnableTracing'></a>
### EnableTracing

Should we trace at all?

<a name='P-FluentFTP-FtpTrace-FlushOnWrite'></a>
### FlushOnWrite

Should the trace listeners be flushed immediately after writing to them?

<a name='P-FluentFTP-FtpTrace-LogFunctions'></a>
### LogFunctions

Should the function calls be logged in Verbose mode?

<a name='P-FluentFTP-FtpTrace-LogIP'></a>
### LogIP

Should the FTP server IP addresses be included in the logs?

<a name='P-FluentFTP-FtpTrace-LogPassword'></a>
### LogPassword

Should the FTP passwords be included in the logs?

<a name='P-FluentFTP-FtpTrace-LogPrefix'></a>
### LogPrefix

Should the log entries be written with a prefix of "FluentFTP"?
Useful if you have a single TraceListener shared across multiple libraries.

<a name='P-FluentFTP-FtpTrace-LogUserName'></a>
### LogUserName

Should the FTP usernames be included in the logs?

<a name='M-FluentFTP-FtpTrace-AddListener-System-Diagnostics-TraceListener-'></a>
### AddListener(listener)

Add a TraceListner to the collection. You can use one of the predefined
TraceListeners in the System.Diagnostics namespace, such as ConsoleTraceListener
for logging to the console, or you can write your own deriving from 
System.Diagnostics.TraceListener.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| listener | [System.Diagnostics.TraceListener](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Diagnostics.TraceListener 'System.Diagnostics.TraceListener') | The TraceListener to add to the collection |

<a name='M-FluentFTP-FtpTrace-RemoveListener-System-Diagnostics-TraceListener-'></a>
### RemoveListener(listener)

Remove the specified TraceListener from the collection

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| listener | [System.Diagnostics.TraceListener](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Diagnostics.TraceListener 'System.Diagnostics.TraceListener') | The TraceListener to remove from the collection. |

<a name='M-FluentFTP-FtpTrace-Write-System-String-'></a>
### Write(message)

Write to the TraceListeners

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| message | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The message to write |

<a name='M-FluentFTP-FtpTrace-Write-FluentFTP-FtpTraceLevel,System-String-'></a>
### Write(eventType,message)

Write to the TraceListeners

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| eventType | [FluentFTP.FtpTraceLevel](#T-FluentFTP-FtpTraceLevel 'FluentFTP.FtpTraceLevel') | The type of tracing event |
| message | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | A formattable string to write |

<a name='M-FluentFTP-FtpTrace-WriteFunc-System-String,System-Object[]-'></a>
### WriteFunc(function,args)

Write to the TraceListeners, for the purpose of logging a API function call

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| function | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The name of the API function |
| args | [System.Object[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object[] 'System.Object[]') | The args passed to the function |

<a name='M-FluentFTP-FtpTrace-WriteLine-System-Object-'></a>
### WriteLine(message)

Write to the TraceListeners

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| message | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | The message to write |

<a name='M-FluentFTP-FtpTrace-WriteLine-FluentFTP-FtpTraceLevel,System-Object-'></a>
### WriteLine(eventType,message)

Write to the TraceListeners

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| eventType | [FluentFTP.FtpTraceLevel](#T-FluentFTP-FtpTraceLevel 'FluentFTP.FtpTraceLevel') | The type of tracing event |
| message | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | The message to write |

<a name='T-FluentFTP-FtpTraceLevel'></a>
## FtpTraceLevel

Defines the level of the tracing message.  Depending on the framework version this is translated
to an equivalent logging level in System.Diagnostices (if available)

<a name='F-FluentFTP-FtpTraceLevel-Error'></a>
### Error

Used for logging Error messages that may need investigation

<a name='F-FluentFTP-FtpTraceLevel-Info'></a>
### Info

Used for logging Informational messages

<a name='F-FluentFTP-FtpTraceLevel-Verbose'></a>
### Verbose

Used for logging Debug or Verbose level messages

<a name='F-FluentFTP-FtpTraceLevel-Warn'></a>
### Warn

Used for logging non-fatal or ignorable error messages

<a name='T-FluentFTP-Helpers-Parsers-FtpUnixParser'></a>
## FtpUnixParser

<a name='M-FluentFTP-Helpers-Parsers-FtpUnixParser-IsValid-FluentFTP-FtpClient,System-String[]-'></a>
### IsValid()

Checks if the given listing is a valid Unix file listing

<a name='M-FluentFTP-Helpers-Parsers-FtpUnixParser-Parse-FluentFTP-FtpClient,System-String-'></a>
### Parse(client,record)

Parses Unix format listings

##### Returns

FtpListItem if the item is able to be parsed

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| client | [FluentFTP.FtpClient](#T-FluentFTP-FtpClient 'FluentFTP.FtpClient') | The FTP client |
| record | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | A line from the listing |

<a name='M-FluentFTP-Helpers-Parsers-FtpUnixParser-ParseDateTime-FluentFTP-FtpClient,System-String[],System-Int32@,System-Int32,System-DateTime@-'></a>
### ParseDateTime()

Parses the last modified date from Unix format listings

<a name='M-FluentFTP-Helpers-Parsers-FtpUnixParser-ParseDateTime-FluentFTP-FtpClient,System-Text-StringBuilder,System-String[]-'></a>
### ParseDateTime()

Parses the last modified date from Unix format listings

<a name='M-FluentFTP-Helpers-Parsers-FtpUnixParser-ParseDayOfMonth-System-String[],System-Int32@-'></a>
### ParseDayOfMonth()

Parses day-of-month from Unix format listings

<a name='M-FluentFTP-Helpers-Parsers-FtpUnixParser-ParseFileSize-FluentFTP-FtpClient,System-String[],System-Int32@-'></a>
### ParseFileSize()

Parses the file size from Unix format listings

<a name='M-FluentFTP-Helpers-Parsers-FtpUnixParser-ParseLegacy-System-String,System-Collections-Generic-List{FluentFTP-FtpCapability},FluentFTP-FtpClient-'></a>
### ParseLegacy(record,capabilities,client)

Parses LIST format listings

##### Returns

FtpListItem if the item is able to be parsed

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| record | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | A line from the listing |
| capabilities | [System.Collections.Generic.List{FluentFTP.FtpCapability}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.List 'System.Collections.Generic.List{FluentFTP.FtpCapability}') | Server capabilities |
| client | [FluentFTP.FtpClient](#T-FluentFTP-FtpClient 'FluentFTP.FtpClient') | The FTP client |

<a name='M-FluentFTP-Helpers-Parsers-FtpUnixParser-ParseLinkCount-FluentFTP-FtpClient,System-String[],System-Int32@-'></a>
### ParseLinkCount()

Parses the link count from Unix format listings

<a name='M-FluentFTP-Helpers-Parsers-FtpUnixParser-ParseName-FluentFTP-FtpClient,System-String,System-String[],System-Boolean,System-Int32,System-Int32,System-String@,System-String@-'></a>
### ParseName()

Parses the file or folder name from Unix format listings

<a name='M-FluentFTP-Helpers-Parsers-FtpUnixParser-ParseOwnerGroup-System-String[],System-Int32@,System-String@,System-String@-'></a>
### ParseOwnerGroup()

Parses the owner and group permissions from Unix format listings

<a name='M-FluentFTP-Helpers-Parsers-FtpUnixParser-ParsePermissions-System-String[],System-Int32@,System-String@,System-Boolean@,System-Boolean@-'></a>
### ParsePermissions()

Parses the permissions from Unix format listings

<a name='M-FluentFTP-Helpers-Parsers-FtpUnixParser-ParseUnixAlt-FluentFTP-FtpClient,System-String-'></a>
### ParseUnixAlt(client,record)

Parses Unix format listings with alternate parser

##### Returns

FtpListItem if the item is able to be parsed

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| client | [FluentFTP.FtpClient](#T-FluentFTP-FtpClient 'FluentFTP.FtpClient') | The FTP client |
| record | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | A line from the listing |

<a name='M-FluentFTP-Helpers-Parsers-FtpUnixParser-ParseYear-FluentFTP-FtpClient,System-Text-StringBuilder,System-String[]-'></a>
### ParseYear()

Parses the last modified year from Unix format listings

<a name='T-FluentFTP-Helpers-Parsers-FtpVMSParser'></a>
## FtpVMSParser

<a name='M-FluentFTP-Helpers-Parsers-FtpVMSParser-IsValid-FluentFTP-FtpClient,System-String[]-'></a>
### IsValid()

Checks if the given listing is a valid VMS file listing

<a name='M-FluentFTP-Helpers-Parsers-FtpVMSParser-Parse-FluentFTP-FtpClient,System-String-'></a>
### Parse(client,record)

Parses Vax/VMS format listings

##### Returns

FtpListItem if the item is able to be parsed

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| client | [FluentFTP.FtpClient](#T-FluentFTP-FtpClient 'FluentFTP.FtpClient') | The FTP client |
| record | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | A line from the listing |

<a name='M-FluentFTP-Helpers-Parsers-FtpVMSParser-ParseDateTime-FluentFTP-FtpClient,System-String,System-String-'></a>
### ParseDateTime()

Parses the last modified date from Vax/VMS format listings

<a name='M-FluentFTP-Helpers-Parsers-FtpVMSParser-ParseFileSize-System-String-'></a>
### ParseFileSize()

Parses the file size from Vax/VMS format listings

<a name='M-FluentFTP-Helpers-Parsers-FtpVMSParser-ParseGroupOwner-System-String[],System-String@,System-String@-'></a>
### ParseGroupOwner()

Parses the owner and group permissions from Vax/VMS format listings

<a name='M-FluentFTP-Helpers-Parsers-FtpVMSParser-ParseLegacy-System-String,System-Collections-Generic-List{FluentFTP-FtpCapability},FluentFTP-FtpClient-'></a>
### ParseLegacy()

Parses Vax/VMS format listings

<a name='M-FluentFTP-Helpers-Parsers-FtpVMSParser-ParsePermissions-System-String[]-'></a>
### ParsePermissions()

Parses the permissions from Vax/VMS format listings

<a name='T-FluentFTP-FtpVerify'></a>
## FtpVerify

Defines if additional verification and actions upon failure that 
should be performed when uploading/downloading files using the high-level APIs.  Ignored if the 
FTP server does not support any hashing algorithms.

<a name='F-FluentFTP-FtpVerify-Delete'></a>
### Delete

The checksum of the file is verified, if supported by the server.
If the checksum comparison fails then the failed file will be deleted.
If combined with [Retry](#F-FluentFTP-FtpVerify-Retry 'FluentFTP.FtpVerify.Retry'), then
the deletion will occur if it fails upon the final retry.

<a name='F-FluentFTP-FtpVerify-None'></a>
### None

No verification of the file is performed

<a name='F-FluentFTP-FtpVerify-OnlyChecksum'></a>
### OnlyChecksum

The checksum of the file is verified, if supported by the server.
If the checksum comparison fails then the method returns false and no other action is taken.

<a name='F-FluentFTP-FtpVerify-Retry'></a>
### Retry

The checksum of the file is verified, if supported by the server.
If the checksum comparison fails then we retry the download/upload
a specified amount of times before giving up. (See [RetryAttempts](#P-FluentFTP-FtpClient-RetryAttempts 'FluentFTP.FtpClient.RetryAttempts'))

<a name='F-FluentFTP-FtpVerify-Throw'></a>
### Throw

The checksum of the file is verified, if supported by the server.
If the checksum comparison fails then an exception will be thrown.
If combined with [Retry](#F-FluentFTP-FtpVerify-Retry 'FluentFTP.FtpVerify.Retry'), then the throw will
occur upon the failure of the final retry, and/or if combined with [Delete](#F-FluentFTP-FtpVerify-Delete 'FluentFTP.FtpVerify.Delete')
the method will throw after the deletion is processed.

<a name='T-FluentFTP-Helpers-Parsers-FtpWindowsParser'></a>
## FtpWindowsParser

<a name='M-FluentFTP-Helpers-Parsers-FtpWindowsParser-IsValid-FluentFTP-FtpClient,System-String[]-'></a>
### IsValid()

Checks if the given listing is a valid IIS/DOS file listing

<a name='M-FluentFTP-Helpers-Parsers-FtpWindowsParser-Parse-FluentFTP-FtpClient,System-String-'></a>
### Parse(client,record)

Parses IIS/DOS format listings

##### Returns

FtpListItem if the item is able to be parsed

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| client | [FluentFTP.FtpClient](#T-FluentFTP-FtpClient 'FluentFTP.FtpClient') | The FTP client |
| record | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | A line from the listing |

<a name='M-FluentFTP-Helpers-Parsers-FtpWindowsParser-ParseDateTime-FluentFTP-FtpClient,System-String-'></a>
### ParseDateTime()

Parses the last modified date from IIS/DOS format listings

<a name='M-FluentFTP-Helpers-Parsers-FtpWindowsParser-ParseLegacy-System-String,System-Collections-Generic-List{FluentFTP-FtpCapability},FluentFTP-FtpClient-'></a>
### ParseLegacy(record,capabilities,client)

Parses IIS/DOS format listings

##### Returns

FtpListItem if the item is able to be parsed

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| record | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | A line from the listing |
| capabilities | [System.Collections.Generic.List{FluentFTP.FtpCapability}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.List 'System.Collections.Generic.List{FluentFTP.FtpCapability}') | Server capabilities |
| client | [FluentFTP.FtpClient](#T-FluentFTP-FtpClient 'FluentFTP.FtpClient') | The FTP client |

<a name='M-FluentFTP-Helpers-Parsers-FtpWindowsParser-ParseName-FluentFTP-FtpClient,System-String,System-String[]-'></a>
### ParseName()

Parses the file or folder name from IIS/DOS format listings

<a name='M-FluentFTP-Helpers-Parsers-FtpWindowsParser-ParseTypeAndFileSize-FluentFTP-FtpClient,System-String,System-Boolean@,System-Int64@-'></a>
### ParseTypeAndFileSize()

Parses the file size and checks if the item is a directory from IIS/DOS format listings

<a name='T-FluentFTP-FtpsBuffering'></a>
## FtpsBuffering

Determines how SSL Buffering is handled

<a name='F-FluentFTP-FtpsBuffering-Auto'></a>
### Auto

Enables buffering in all cases except when using FTP proxies.

<a name='F-FluentFTP-FtpsBuffering-Off'></a>
### Off

Always disables SSL Buffering to reduce FTPS connectivity issues.

<a name='F-FluentFTP-FtpsBuffering-On'></a>
### On

Always enables SSL Buffering to massively speed up FTPS operations.

<a name='T-FluentFTP-IFtpClient'></a>
## IFtpClient

Interface for the FtpClient class. For detailed documentation of the methods, please see the FtpClient class.

<a name='T-FluentFTP-FtpListParser-Parser'></a>
## Parser

Ftp listing line parser

##### Returns

FtpListItem if the line can be parsed, null otherwise

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| line | [T:FluentFTP.FtpListParser.Parser](#T-T-FluentFTP-FtpListParser-Parser 'T:FluentFTP.FtpListParser.Parser') | The line from the listing |

<a name='T-FluentFTP-Proxy-ProxyInfo'></a>
## ProxyInfo

POCO holding proxy information

<a name='P-FluentFTP-Proxy-ProxyInfo-Credentials'></a>
### Credentials

Proxy login credentials

<a name='P-FluentFTP-Proxy-ProxyInfo-Host'></a>
### Host

Proxy host name

<a name='P-FluentFTP-Proxy-ProxyInfo-Port'></a>
### Port

Proxy port

<a name='T-FluentFTP-SslDirectCall'></a>
## SslDirectCall

<a name='M-FluentFTP-SslDirectCall-CloseNotify-System-Net-Security-SslStream-'></a>
### CloseNotify(sslStream)

Send an SSL close_notify alert.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| sslStream | [System.Net.Security.SslStream](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Net.Security.SslStream 'System.Net.Security.SslStream') |  |
