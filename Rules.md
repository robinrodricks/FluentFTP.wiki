## API

These methods currently support the rule engine.

  - **[UploadDirectory](https://github.com/robinrodricks/FluentFTP/wiki/Class-FtpClient-UploadDirectory)**()

  - **[DownloadDirectory](https://github.com/robinrodricks/FluentFTP/wiki/Class-FtpClient-DownloadDirectory)**()



## Examples 

### C#

- [DownloadDirectoryWithRules.cs](https://github.com/robinrodricks/FluentFTP/blob/master/FluentFTP.CSharpExamples/DownloadDirectoryWithRules.cs)
- [UploadDirectoryWithRules.cs](https://github.com/robinrodricks/FluentFTP/blob/master/FluentFTP.CSharpExamples/UploadDirectoryWithRules.cs)


### VB.NET

- [DownloadDirectoryWithRules.vb](https://github.com/robinrodricks/FluentFTP/blob/master/FluentFTP.VBExamples/DownloadDirectoryWithRules.vb)
- [UploadDirectoryWithRules.vb](https://github.com/robinrodricks/FluentFTP/blob/master/FluentFTP.VBExamples/UploadDirectoryWithRules.vb)



## What kinds of rules are supported and how do rules work?

Rules allow you to declaratively specify which files and folders should be copied and which should be skipped. There are rules that let you filter on file extension (eg: upload only PDF files) or file size (eg: upload files smaller than 100 MB) and various other parameters.

Only files that pass *all* the rules are copied from the source to the target. If you are using *Mirror* mode then the files that fail the rules will be also deleted from the target.

The rules that are supported are listed here:

| Rule Class			| Parameters				| Description                  	|
|---------------		|-----------				|---------------------------	|
| **[FtpFileExtensionRule](https://github.com/robinrodricks/FluentFTP/wiki/Class-FtpFileExtensionRule)**  	| `extensions`	| Only transfer files of a certain extension, or blacklist files of a certain extension.|
| **[FtpFileNameRule](https://github.com/robinrodricks/FluentFTP/wiki/Class-FtpFileNameRule)**  		| `names`	| Only transfer files of a certain name, or blacklist files of a certain name |
| **[FtpFolderNameRule](https://github.com/robinrodricks/FluentFTP/wiki/Class-FtpFolderNameRule)**  	| `names`	| Only transfer folders of a certain name, or blacklist folders of a certain name |
| **[FtpSizeRule](https://github.com/robinrodricks/FluentFTP/wiki/Class-FtpSizeRule)**  		| `ruleOperator, x, y`	| Only transfer files within a certain size, or blacklist files above/below a certain size |
| **[FtpFileNameRegexRule](https://github.com/robinrodricks/FluentFTP/wiki/Class-FtpFileNameRegexRule)**  		| `regexPatterns`	| Only transfer files whose names match the given regular expression(s), or blacklist files that match |
| **[FtpFolderNameRegexRule](https://github.com/robinrodricks/FluentFTP/wiki/Class-FtpFolderNameRegexRule)**  		| `regexPatterns`	| Only transfer folders whose names match the given regular expression(s), or blacklist folders that match |


## How do I use rules to only download PDF files under 1 GB?

Declare the rules and then call `DownloadDirectory` or `UploadDirectory` with those rules:

```cs
var rules = new List<FtpRule>{
   new FtpFileExtensionRule(true, new List<string>{ "pdf" }),  // only allow PDF files
   new FtpSizeRule(FtpOperator.LessThan, 1000000000)           // only allow files <1 GB
};

client.DownloadDirectory(@"C:\website\attachments\", @"/public_html/attachments",
    FtpFolderSyncMode.Update, FtpLocalExists.Skip, FtpVerify.None, rules);
```

## How do I use rules to skip large and unwanted directories?

Declare the rules and then call `DownloadDirectory` or `UploadDirectory` with those rules:

```cs

// this uses the pre-defined blacklist that skips directories named `.git`, `.svn`, `node_modules` etc
var rules = new List<FtpRule>{
   new FtpFolderNameRule(false, FtpFolderNameRule.CommonBlacklistedFolders),
};

client.DownloadDirectory(@"C:\project\src\", @"/project/src",
    FtpFolderSyncMode.Update, FtpLocalExists.Skip, FtpVerify.None, rules);
```
