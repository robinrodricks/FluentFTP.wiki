## FtpClient.HashAlgorithm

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




<a name='M-FluentFTP-FtpClient-EndSetHashAlgorithm-System-IAsyncResult-'></a>
### EndSetHashAlgorithm(ar)

Ends an asynchronous call to [BeginSetHashAlgorithm](#M-FluentFTP-FtpClient-BeginSetHashAlgorithm-FluentFTP-FtpHashAlgorithm,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginSetHashAlgorithm(FluentFTP.FtpHashAlgorithm,System.AsyncCallback,System.Object)')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ar | [System.IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') | IAsyncResult returned from [BeginSetHashAlgorithm](#M-FluentFTP-FtpClient-BeginSetHashAlgorithm-FluentFTP-FtpHashAlgorithm,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginSetHashAlgorithm(FluentFTP.FtpHashAlgorithm,System.AsyncCallback,System.Object)') |




<a name='M-FluentFTP-FtpClient-EndGetHashAlgorithm-System-IAsyncResult-'></a>
### EndGetHashAlgorithm(ar)

Ends a call to [BeginGetHashAlgorithm](#M-FluentFTP-FtpClient-BeginGetHashAlgorithm-System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginGetHashAlgorithm(System.AsyncCallback,System.Object)')

##### Returns

The [FtpHashAlgorithm](#T-FluentFTP-FtpHashAlgorithm 'FluentFTP.FtpHashAlgorithm') flag or [NONE](#F-FluentFTP-FtpHashAlgorithm-NONE 'FluentFTP.FtpHashAlgorithm.NONE') if there was a problem.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ar | [System.IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') | IAsyncResult returned from [BeginGetHashAlgorithm](#M-FluentFTP-FtpClient-BeginGetHashAlgorithm-System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginGetHashAlgorithm(System.AsyncCallback,System.Object)') |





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
