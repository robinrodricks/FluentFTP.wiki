## FtpClient.Execute()

<a name='M-FluentFTP-FtpClient-BeginExecute-System-String,System-AsyncCallback,System-Object-'></a>
### BeginExecute(command,callback,state)

Performs execution of the specified command asynchronously

##### Returns

IAsyncResult

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| command | [String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The command to execute |
| callback | [AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') | The [AsyncCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AsyncCallback 'System.AsyncCallback') method |
| state | [Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | State object |



<a name='M-FluentFTP-FtpClient-EndExecute-System-IAsyncResult-'></a>
### EndExecute(ar)

Ends an asynchronous command

##### Returns

FtpReply object (never null).

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ar | [IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') | IAsyncResult returned from BeginExecute |





<a name='M-FluentFTP-FtpClient-Execute-System-String-'></a>
### Execute(command)

Executes a command

##### Returns

The servers reply to the command

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| command | [String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The command to execute |




<a name='M-FluentFTP-FtpClient-ExecuteAsync-System-String,System-Threading-CancellationToken-'></a>
### ExecuteAsync(command,token)

Performs an asynchronous execution of the specified command

##### Returns

The servers reply to the command

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| command | [String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The command to execute |
| token | [CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:CancellationToken 'CancellationToken') | Cancellation Token |
