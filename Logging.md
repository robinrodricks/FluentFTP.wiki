## API

Please see these [FAQ entries](#faq_trace) for help on logging & debugging.

  - client.**OnLogEvent** - A property of `FtpClient`. Assign this to a callback that will be fired every time a message is logged.
  
  - FtpTrace.**LogFunctions** - Include high-level function calls in logs? **Default:** true.
  
  - FtpTrace.**LogIP** - Include server IP addresses in logs? **Default:** true.
  
  - FtpTrace.**LogUserName** - Include FTP usernames in logs? **Default:** true.
  
  - FtpTrace.**LogPassword** - Include FTP passwords in logs? **Default:** false.
  
  - FtpTrace.**LogPrefix** - Log all messages prefixed with "FluentFTP". **Default:** false.
  
  - FtpTrace.**WriteLine** - Log a message or error to all registered listeners.

*.NET Standard only*

  - FtpTrace.**LogToConsole** - Should FTP communication be be logged to the console? **Default:** false.
  
  - FtpTrace.**LogToFile** - Set this to a file path to append all FTP communication to it. **Default:** false.

*.NET Framework only*

  - FtpTrace.**FlushOnWrite** - Flush trace listeners after writing each command. **Default:** true.
  
  - FtpTrace.**AddListener** - Add a logger to the system. [Learn more](#faq_trace)
  
  - FtpTrace.**RemoveListener** - Remove a logger from the system.



## FAQs
  - [How do I trace FTP commands for debugging?](#faq_trace)
  - [How do I log all FTP commands to a file for debugging?](#faq_logfile)
  - [How do I log only critical errors to a file?](#faq_logfile2)
  - [How do I disable logging of function calls?](#faq_logfunc)
  - [How do I omit sensitive information from the logs?](#faq_hidelog)
  - [How do I use third-party logging frameworks like NLog?](#faq_log)



--------------------------------------------------------
<a name="faq_trace"></a>
**How do I trace FTP commands for debugging?**

Do this at program startup (since its static it takes effect for all FtpClient instances.)

*.NET Framework version*
```cs
FtpTrace.AddListener(new ConsoleTraceListener());

FtpTrace.LogUserName = false; 	// hide FTP user names
FtpTrace.LogPassword = false; 	// hide FTP passwords
FtpTrace.LogIP = false; 	// hide FTP server IP addresses
```

*.NET Standard version*
```cs
FtpTrace.LogToConsole = true;

FtpTrace.LogUserName = false; 	// hide FTP user names
FtpTrace.LogPassword = false; 	// hide FTP passwords
FtpTrace.LogIP = false; 	// hide FTP server IP addresses
```

Alternatively you can hook onto `client.OnLogEvent` to get a callback every time a message is logged in the context of an individual `FtpClient` instance.



--------------------------------------------------------
<a name="faq_logfile"></a>
**How do I log all FTP commands to a file for debugging?**

Do this at program startup (since its static it takes effect for all FtpClient instances.)

*.NET Framework version*
```cs
FtpTrace.AddListener(new TextWriterTraceListener("log_file.txt"));

FtpTrace.LogUserName = false; 	// hide FTP user names
FtpTrace.LogPassword = false; 	// hide FTP passwords
FtpTrace.LogIP = false; 	// hide FTP server IP addresses
```

*.NET Standard version*
```cs
FtpTrace.LogToFile = "log_file.txt";

FtpTrace.LogUserName = false; 	// hide FTP user names
FtpTrace.LogPassword = false; 	// hide FTP passwords
FtpTrace.LogIP = false; 	// hide FTP server IP addresses
```


--------------------------------------------------------
<a name="faq_logfile2"></a>
**How do I log only critical errors to a file?**

This is the recommended configuration for a production server. Only supported in .NET Framework version.

Do this at program startup (since its static it takes effect for all FtpClient instances.)
```cs
FtpTrace.LogFunctions = false;
FtpTrace.AddListener(new TextWriterTraceListener("log_file.txt"){
	Filter = new EventTypeFilter(SourceLevels.Error)
});
```


--------------------------------------------------------
<a name="faq_logfunc"></a>
**How do I disable logging of function calls?**

Do this at program startup (since its static it takes effect for all FtpClient instances.)
```cs
FtpTrace.LogFunctions = false;
```


--------------------------------------------------------
<a name="faq_hidelog"></a>
**How do I omit sensitive information from the logs?**

Use these settings to control what data is included in the logs:

  - `FtpTrace.LogUserName` - Log FTP user names?
  - `FtpTrace.LogPassword` - Log FTP passwords?
  - `FtpTrace.LogIP` - Log FTP server IP addresses?


--------------------------------------------------------
<a name="faq_log"></a>
**How do I use third-party logging frameworks like NLog?**

FluentFTP has a built-in [`TraceSource`](https://msdn.microsoft.com/en-us/library/system.diagnostics.tracesource(v=vs.110).aspx) named "FluentFTP" that can be used for debugging and logging purposes.  This is currently available for all .NET Framework versions except for .NET Standard.  Any implementation of [`TraceListener`](https://msdn.microsoft.com/en-us/library/system.diagnostics.tracelistener(v=vs.110).aspx) can be attached to the library either programmatically or via configuration in your app.config or web.config file.  This will allow for direct logging or forwarding to third-party logging frameworks.

Most tracing messages are of type `Verbose` or `Information` and can typically be ignored unless debugging.  Most ignored exceptions are classified as `Warning`, but methods that return boolean for success/failure will log the failure reasons with the `Error` level.  If you are using .NET Standard and the DEBUG flag is set, then all logging messages will be issued via `Debug.Write(message)`.

Attaching TraceListener in code:

```cs
TraceListener console = ConsoleTraceListener() {
	Filter = new EventTypeFilter(SourceLevels.Verbose | SourceLevels.ActivityTracking)
};

FtpTrace.AddListener(console);
```
Attaching via configuration file:

```xml
<system.diagnostics>
    <trace autoflush="true"></trace>
    <sources>
        <source name="FluentFTP">
	    <listeners>
	        <clear />
	        <!-- Attach a Console Listener -->
		<add name="console />
		<!-- Attach a File Trace Listener -->
		<add name="file" />
		<!-- Attach a Custom Listener -->
		<add name="myLogger" />
		<!--Attach NLog Trace Listener -->
		<add name="nlog" />	
	    </listeners>
	</source>
    </sources>
    <sharedListeners>
        <!--Define Console Listener -->
	<add name="console" type="System.Diagnostics.ConsoleTraceListener" />
	<!--Define File Listener -->
	<add name="file" type="System.Diagnostics.TextWriterTraceListener
	 initializeData="outputFile.log">
	    <!--Only write errors -->
	    <filter type="System.Diagnostics.EventTypeFilter" initializeData="Error" />
	</add>
	<!--Define Custom Listener -->
	<add name="custom" type="MyNamespace.MyCustomTraceListener />
	<!-- Define NLog Logger -->
	<add name="nlog" type="NLog.NLogTraceListener, NLog" />
    </sharedListeners>
</system.diagnostics>
```