## FtpClient.FileModifiedTime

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




<a name='M-FluentFTP-FtpClient-EndGetModifiedTime-System-IAsyncResult-'></a>
### EndGetModifiedTime(ar)

Ends a call to [BeginGetModifiedTime](#M-FluentFTP-FtpClient-BeginGetModifiedTime-System-String,FluentFTP-FtpDate,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginGetModifiedTime(System.String,FluentFTP.FtpDate,System.AsyncCallback,System.Object)')

##### Returns

The modified time, or [MinValue](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime.MinValue 'System.DateTime.MinValue') if there was a problem

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ar | [System.IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') | IAsyncResult returned from [BeginGetModifiedTime](#M-FluentFTP-FtpClient-BeginGetModifiedTime-System-String,FluentFTP-FtpDate,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginGetModifiedTime(System.String,FluentFTP.FtpDate,System.AsyncCallback,System.Object)') |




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




<a name='M-FluentFTP-FtpClient-EndSetModifiedTime-System-IAsyncResult-'></a>
### EndSetModifiedTime(ar)

Ends a call to [BeginSetModifiedTime](#M-FluentFTP-FtpClient-BeginSetModifiedTime-System-String,System-DateTime,FluentFTP-FtpDate,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginSetModifiedTime(System.String,System.DateTime,FluentFTP.FtpDate,System.AsyncCallback,System.Object)')

##### Returns

The modified time, or [MinValue](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime.MinValue 'System.DateTime.MinValue') if there was a problem

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ar | [System.IAsyncResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IAsyncResult 'System.IAsyncResult') | IAsyncResult returned from [BeginSetModifiedTime](#M-FluentFTP-FtpClient-BeginSetModifiedTime-System-String,System-DateTime,FluentFTP-FtpDate,System-AsyncCallback,System-Object- 'FluentFTP.FtpClient.BeginSetModifiedTime(System.String,System.DateTime,FluentFTP.FtpDate,System.AsyncCallback,System.Object)') |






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

