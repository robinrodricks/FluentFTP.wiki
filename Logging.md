## API

### Logging methods

*Modern*

  - client.**Logger** - An industry-standard [`ILogger`](https://docs.microsoft.com/en-us/dotnet/api/microsoft.extensions.logging.ilogger?view=dotnet-plat-ext-6.0) instance that can integrate with [any .NET logging framework](#faq_framework) to log messages.

*Legacy*

  - client.**LegacyLogger** - A property of `FtpClient`. Assign this to a callback that will be fired every time a message is logged.

  - client.**Config.LogToConsole** - Should FTP communication be be logged to the console? **Default:** false.

### Logging settings
  
  - client.**Config.LogHost** - Include server IP addresses in logs? **Default:** false.
  
  - client.**Config.LogUserName** - Include FTP usernames in logs? **Default:** false.
  
  - client.**Config.LogPassword** - Include FTP passwords in logs? **Default:** false.


<a name="faq_framework"></a>
## Which logging frameworks can I use with FluentFTP?

You can use any logging framework that creates a [MELA ILogger](https://docs.microsoft.com/en-us/dotnet/api/microsoft.extensions.logging.ilogger?view=dotnet-plat-ext-6.0) instance, such as:

- [NLog](https://nlog-project.org/) ([GitHub repo](https://github.com/NLog/NLog.Extensions.Logging))
- [Serilog](https://serilog.net/) ([GitHub repo](https://github.com/serilog/serilog-aspnetcore))
- [Log4Net](https://logging.apache.org/log4net/) ([GitHub repo](https://github.com/huorswords/Microsoft.Extensions.Logging.Log4Net.AspNetCore))
- [PLogger](https://www.nuget.org/packages/InvertedSoftware.PLogger.Core/) ([GitHub repo](https://github.com/invertedsoftware/InvertedSoftware.PLogger.Core))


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

### Example with Serilog
*Nuget packages required:*
- [Serilog.Extensions.Logging](https://www.nuget.org/packages/serilog.extensions.logging)

*Usage:*
```cs
var builder = WebApplication.CreateBuilder(args);

client.Logger = new LoggerConfiguration()
    .MinimumLevel.Debug()
    .WriteTo.File("logs/Net6Tester.txt", rollingInterval: RollingInterval.Day)
    .CreateLogger();
```


<a name="faq_hidelog"></a>
## How do I omit sensitive information from the logs?

Use these settings to control what data is included in the logs:

  - client.**Config.LogUserName** - Log FTP user names?
  - client.**Config.LogPassword** - Log FTP passwords?
  - client.**Config.LogHost** - Log FTP server host/IP addresses?
