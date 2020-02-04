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