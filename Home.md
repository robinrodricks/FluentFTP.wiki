# FluentFTP Documentation

## Documentation

Complete API documentation for the `FtpClient` class, which handles all FTP/FTPS functionality.

**Note:** All methods support synchronous and asynchronous versions. Simply add the "Async" postfix to a method for `async`/`await` syntax in .NET 4.5+, or add the "Begin"/"End" prefix to a method for .NET 4.0 and below.

- [Documentation](/robinrodricks/FluentFTP/wiki)
  - [Automatic Connection](/robinrodricks/FluentFTP/wiki/Automatic-Connection)
  - [FTP Connection](/robinrodricks/FluentFTP/wiki/FTP-Connection)
  - [FTPS Connection](/robinrodricks/FluentFTP/wiki/FTPS-Connection)
  - [Server Information](/robinrodricks/FluentFTP/wiki/Server-Information)
  - [Directory Listing](/robinrodricks/FluentFTP/wiki/Directory-Listing)
  - [Directory Transfer](/robinrodricks/FluentFTP/wiki/Directory-Transfer)
  - [File Transfer](/robinrodricks/FluentFTP/wiki/File-Transfer)
  - [File Management](/robinrodricks/FluentFTP/wiki/File-Management)
  - [File Permissions](/robinrodricks/FluentFTP/wiki/File-Permissions)
  - [File Hashing](/robinrodricks/FluentFTP/wiki/File-Hashing)
  - [Logging](/robinrodricks/FluentFTP/wiki/Logging)
  - [Troubleshooting](/robinrodricks/FluentFTP/wiki/Troubleshooting)
  - [Timeouts and Sockets](/robinrodricks/FluentFTP/wiki/Timeouts-Sockets)
  - [Path Utilities](/robinrodricks/FluentFTP/wiki/Path-Utilities)
- [Powershell Usage](/robinrodricks/FluentFTP/wiki/Powershell)
- [FTP Support Table](/robinrodricks/FluentFTP/wiki/FTP-Support)
- [Classes](/robinrodricks/FluentFTP/wiki/Classes)

## Misc Topics
- [Examples](https://github.com/robinrodricks/FluentFTP/tree/master/FluentFTP.Examples)
- [Release Notes](https://github.com/robinrodricks/FluentFTP/blob/master/RELEASES.md)
- [Notes](https://github.com/robinrodricks/FluentFTP/blob/master/NOTES.md)

## FAQs

**Note:** Check these [FAQs and commonly asked questions](https://github.com/robinrodricks/FluentFTP/issues?q=label%3Afaq+is%3Aclosed) that have already been solved.

### How can I contribute some changes to FluentFTP?

First you must "fork" FluentFTP, then make changes on your local version, then submit a "pull request" to request me to merge your changes. To do this:

1. Click **Fork** on the top right of this page
2. Open your version here : https://github.com/YOUR_GITHUB_USERNAME/FluentFTP
3. Download [Github Desktop](https://desktop.github.com/) and login to your account
4. Click **File > Clone repository...** and select FluentFTP in the list
5. Edit "Local path" with the folder where you want to place the source code and press **Clone**
6. Edit the project using [Visual Studio 2017 Community](https://visualstudio.microsoft.com/downloads/) or better
7. Switch to Github Desktop, which should now show a list of the changed files
9. Type a Commit Summary (bottom left), and click **Commit**
10. Click **Push to origin** (top right)
11. Open the [pull requests](https://github.com/robinrodricks/FluentFTP/pulls) page to create a PR
12. Click **New pull request** (top right)
13. Click **compare across forks** (blue link, top right)
14. On the right "head fork" select the fork with your username
15. Click **Create pull request**
16. Summarize the changes you made in the title
17. Type details about the changes you made in the description
18. Click **Create pull request**
19. Thank you!
