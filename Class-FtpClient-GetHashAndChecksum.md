## FtpClient.GetHash() and GetChecksum()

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




<a name='M-FluentFTP-FtpClient-EndGetHash-System-IAsyncResult-'></a>
### EndGetHash(ar)

Ends an asynchronous call to [BeginGetHash](#M-FluentFTP-FtpClient-BeginGetHash-System-String,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginGetHash(System.String,System.AsyncCallback,System.Object)')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ar | [System.IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') | IAsyncResult returned from [BeginGetHash](#M-FluentFTP-FtpClient-BeginGetHash-System-String,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginGetHash(System.String,System.AsyncCallback,System.Object)') |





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





<a name='M-FluentFTP-FtpClient-EndGetMD5-System-IAsyncResult-'></a>
### EndGetMD5(ar)

Ends an asynchronous call to [BeginGetMD5](#M-FluentFTP-FtpClient-BeginGetMD5-System-String,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginGetMD5(System.String,System.AsyncCallback,System.Object)')

##### Returns

The MD5 hash of the specified file.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ar | [System.IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') | IAsyncResult returned from [BeginGetMD5](#M-FluentFTP-FtpClient-BeginGetMD5-System-String,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginGetMD5(System.String,System.AsyncCallback,System.Object)') |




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

