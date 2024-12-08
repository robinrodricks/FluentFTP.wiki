## Architecture

This diagram shows the classes, properties and Nuget packages required for logging.

![logging diagram](https://github.com/robinrodricks/FluentFTP/raw/master/.github/logging.png)

## API

### Modern Logger

  - client.**Logger** - A custom `IFtpLogger` instance, which can be used with [`FluentFTP.Logging`](https://www.nuget.org/packages/FluentFTP.Logging) to connect to the industry-standard [`ILogger`](https://docs.microsoft.com/en-us/dotnet/api/microsoft.extensions.logging.ilogger?view=dotnet-plat-ext-6.0) instance that can in turn integrate with [any .NET logging framework](#faq_framework). See the diagram below for a visual explanation. See [this issue](https://github.com/robinrodricks/FluentFTP/issues/1106) for the full design discussion.

### Legacy Logger

  - client.**LegacyLogger** - A property of `FtpClient`. Assign this to a callback that will be fired every time a message is logged.

  - client.**Config.LogToConsole** - Should FTP communication be be logged to the console? **Default:** false.

### Logging settings
  
  - client.**Config.LogHost** - Include server IP addresses in logs? **Default:** false.
  
     - Example log message if this is `true`: `Status:   Connecting to 123.123.123.123:21`
     - Example log message if this is `false`: `Status:   Connecting to ***.***.***.***:21`
  
  - client.**Config.LogUserName** - Include FTP usernames in logs? **Default:** false.
  
     - Example log message if this is `true`: `Response: 331 Password required for jason_admin`
     - Example log message if this is `false`: `Response: 331 Password required for ***`

  - client.**Config.LogPassword** - Include FTP passwords in logs? **Default:** false.

     - Example log message if this is `true`: `Command:  PASS supersecretST@nKS`
     - Example log message if this is `false`: `Command:  PASS ***`

  - client.**Config.LogDurations** - Include FTP command roundtrip duration in the logs? **Default:** true.

     - Example log message if this is `true`: `Response: 150 File not found [5 sec]`
     - Example log message if this is `false`: `Response: 150 File not found`
  

<a name="faq_framework"></a>
## Which logging frameworks can I use with FluentFTP?

You can use any logging framework that creates a [MELA ILogger](https://docs.microsoft.com/en-us/dotnet/api/microsoft.extensions.logging.ilogger?view=dotnet-plat-ext-6.0) instance, such as:

- [NLog](https://nlog-project.org/) ([GitHub repo](https://github.com/NLog/NLog.Extensions.Logging))
- [Serilog](https://serilog.net/) ([GitHub repo](https://github.com/serilog/serilog-aspnetcore))
- [Log4Net](https://logging.apache.org/log4net/) ([GitHub repo](https://github.com/huorswords/Microsoft.Extensions.Logging.Log4Net.AspNetCore))
- [PLogger](https://www.nuget.org/packages/InvertedSoftware.PLogger.Core/) ([GitHub repo](https://github.com/invertedsoftware/InvertedSoftware.PLogger.Core))

You can even use other frameworks not listed here, but then you will have to write a small wrapper function yourself.


<a name="faq_trace"></a>
## How do I trace FTP commands for debugging?

Do this after creating your FtpClient:
```cs
client.Config.LogToConsole = true;
```
Alternatively:
- You can hook onto `client.LegacyLogger` to get a callback every time a message is logged in the context of an individual `FtpClient` instance.
- You can set any ILogger compatible logger into `client.Logger`


<a name="faq_logfile"></a>
## How do I log all FTP commands to a file for debugging?

You can use any logging provided to help you log to a file. You then have to set this ILogger instance provided by your logging framework into our FTP Client's `Logger` property.

### Using Serilog
- **Example code:**
  - [Example](https://github.com/robinrodricks/FluentFTP/blob/master/FluentFTP.CSharpExamples/Log_Serilog.cs)
- **Nuget packages required:**
  - [Serilog](https://www.nuget.org/packages/Serilog)
  - [Serilog.Extensions.Logging](https://www.nuget.org/packages/Serilog.Extensions.Logging)
  - [Serilog.Sinks.File](https://www.nuget.org/packages/Serilog.Sinks.File)

### Using NLog
- **Example code:**
  - [Example](https://github.com/robinrodricks/FluentFTP/blob/master/FluentFTP.CSharpExamples/Log_NLog.cs)
- **Nuget packages required:**
  - [NLog](https://www.nuget.org/packages/NLog)
  - [NLog.Extensions.Logging](https://www.nuget.org/packages/NLog.Extensions.Logging)

### Using Log4Net
- **Example code:**
  - [Example](https://github.com/robinrodricks/FluentFTP/blob/master/FluentFTP.CSharpExamples/Log_Log4Net.cs)
- **Nuget packages required:**
  - [Log4Net](https://www.nuget.org/packages/log4net)



<a name="faq_hidelog"></a>
## How do I omit sensitive information from the logs?

Use these settings to control what data is included in the logs:

  - client.**Config.LogUserName** - Log FTP user names?
  - client.**Config.LogPassword** - Log FTP passwords?
  - client.**Config.LogHost** - Log FTP server host/IP addresses?
