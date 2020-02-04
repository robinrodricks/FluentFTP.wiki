## FtpClient.Noop()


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
