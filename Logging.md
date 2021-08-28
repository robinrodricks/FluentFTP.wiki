## API

### Logging methods

*Modern*

  - client.**OnLogEvent** - A property of `FtpClient`. Assign this to a callback that will be fired every time a message is logged.

  - FtpTrace.**LogToConsole** - Should FTP communication be be logged to the console? **Default:** false.
  
  - FtpTrace.**LogToFile** - Set this to a file path to append all FTP communication to it. **Default:** false.

*Legacy*

  - FtpTrace.**FlushOnWrite** - Flush trace listeners after writing each command. **Default:** true.
  
  - FtpTrace.**AddListener** - Add a logger to the system. [Learn more](#faq_trace)
  
  - FtpTrace.**RemoveListener** - Remove a logger from the system.

### Logging settings
  
  - FtpTrace.**LogFunctions** - Include high-level function calls in logs? **Default:** true.
  
  - FtpTrace.**LogIP** - Include server IP addresses in logs? **Default:** true.
  
  - FtpTrace.**LogUserName** - Include FTP usernames in logs? **Default:** true.
  
  - FtpTrace.**LogPassword** - Include FTP passwords in logs? **Default:** false.
  
  - FtpTrace.**LogPrefix** - Log all messages prefixed with "FluentFTP". **Default:** false.
  
  - FtpTrace.**WriteLine** - Log a message or error to all registered listeners.



<a name="faq_trace"></a>
## How do I trace FTP commands for debugging?

Do this at program startup (since its static it takes effect for all FtpClient instances.)

*All platforms*
```cs
FtpTrace.LogToConsole = true;

FtpTrace.LogUserName = false; 	// hide FTP user names
FtpTrace.LogPassword = false; 	// hide FTP passwords
FtpTrace.LogIP = false; 	// hide FTP server IP addresses
```

*.NET Framework only*
```cs
FtpTrace.AddListener(new ConsoleTraceListener());

FtpTrace.LogUserName = false; 	// hide FTP user names
FtpTrace.LogPassword = false; 	// hide FTP passwords
FtpTrace.LogIP = false; 	// hide FTP server IP addresses
```
Alternatively you can hook onto `client.OnLogEvent` to get a callback every time a message is logged in the context of an individual `FtpClient` instance.




<a name="faq_logfile"></a>
## How do I log all FTP commands to a file for debugging?

Do this at program startup (since its static it takes effect for all FtpClient instances.)

*All platforms*
```cs
FtpTrace.LogToFile = "log_file.txt";

FtpTrace.LogUserName = false; 	// hide FTP user names
FtpTrace.LogPassword = false; 	// hide FTP passwords
FtpTrace.LogIP = false; 	// hide FTP server IP addresses
```

*.NET Framework only*
```cs
FtpTrace.AddListener(new TextWriterTraceListener("log_file.txt"));

FtpTrace.LogUserName = false; 	// hide FTP user names
FtpTrace.LogPassword = false; 	// hide FTP passwords
FtpTrace.LogIP = false; 	// hide FTP server IP addresses
```



<a name="faq_logfile2"></a>
## How do I log only critical errors to a file?

This is the recommended configuration for a production server. Only supported in .NET Framework version.

Do this at program startup (since its static it takes effect for all FtpClient instances.)
```cs
FtpTrace.LogFunctions = false;
FtpTrace.AddListener(new TextWriterTraceListener("log_file.txt"){
	Filter = new EventTypeFilter(SourceLevels.Error)
});
```



<a name="faq_logfunc"></a>
## How do I disable logging of function calls?

Do this at program startup (since its static it takes effect for all FtpClient instances.)
```cs
FtpTrace.LogFunctions = false;
```



<a name="faq_hidelog"></a>
## How do I omit sensitive information from the logs?

Use these settings to control what data is included in the logs:

  - `FtpTrace.LogUserName` - Log FTP user names?
  - `FtpTrace.LogPassword` - Log FTP passwords?
  - `FtpTrace.LogIP` - Log FTP server IP addresses?




<a name="faq_log"></a>
## How do I use third-party logging frameworks like NLog?

Simply hook a callback method onto the `client.OnLogEvent` property of an FtpClient instance. It will be called every time a new message has been logged.