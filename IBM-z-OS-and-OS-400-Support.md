FluentFTP has extensive support for all variants of IBM z/OS and OS/400 Servers.

## Realms
There are 2 realms that FluentFTP supports, and here is some example code for both realms:

**Native z/OS realm:**
```csharp
string zosPath = "'SYS1'"; // you can also use 'SYS1.', both work

FTP_Sess.Execute("CWD " + zosPath);
FtpListItem[] list = FTP_Sess.GetListing("", FtpListOption.NoPath);
string fullName = zosPath.Trim('\'').Trim('.') + '.' + list[0].FullName.Remove(0, 1);
```

**USS (linux-like) realm:**
```csharp
string zosPath = "/projects";

FtpListItem[] list = FTP_Sess.GetListing(zosPath);
string fullName = list[0].FullName;
```

## Directory Listings

When you call `GetListing`, there are 4 types of listing that are implemented in order to handle variants of the z/OS filesytems:

1. List of USS files, is unix-like and handled by the standard FluentFTP unix parser
2. List of normal z/OS datasets (non VSAM)
3. List of members of partitioned datasets (non load library)
4. List of members of partitioned datasets (load library)

[This IBM document](https://www.ibm.com/docs/en/zos/2.3.0?topic=subcommands-dir-subcommandobtain-list-directory-entries#dir) documents the 4 different output formats of the `LIST` (or `DIR`) command.

### Example code

The following test program demonstrates the differences between the various z/OS filesytems:

```csharp
FtpClient FTP_Sess = new FtpClient();

FTP_Sess.OnLogEvent = FTPLogEvent;
FTP_Sess.Host = "ftps://xxxxxxx.xxxxx.com";
FTP_Sess.Credentials.UserName = "myuser";
FTP_Sess.Credentials.Password = "secret";

FTP_Sess.ValidateAnyCertificate = false;

FTP_Sess.ValidateCertificate += new FtpSslValidation(OnValidateCertificate);

FTP_Sess.AutoConnect();

// Member Listing non loadlib
string zosPath = "'MYUSER.PRODUCT.CLIB'";
FTP_Sess.Execute("CWD " + zosPath);
FtpListItem[] list1 = FTP_Sess.GetListing("", FtpListOption.NoPath);

// Member listing loadlib
zosPath = "'SYS1.V1R3M0.SEAGALT'";
FTP_Sess.Execute("CWD " + zosPath);
FtpListItem[] list2 = FTP_Sess.GetListing("", FtpListOption.NoPath);

// Dataset listing
zosPath = "'MYUSER.'";
FTP_Sess.Execute("CWD " + zosPath);
FtpListItem[] list3 = FTP_Sess.GetListing("", FtpListOption.NoPath);

// USS file listing
zosPath = "/projects";
FtpListItem[] list4 = FTP_Sess.GetListing(zosPath);

FTP_Sess.Disconnect();
```

## History

z/OS, a long time ago called MVS, is only one of IBM's four mainframe operating systems (z/OS, z/VM, zVSE, z/TPF).

In z/OS, using the Communication Server for z/OS, the FTP server can `LIST` the following types of _entries_:

1. Classic z/OS datasets (many still refer to these as MVS datasets).
2. Datasets in other mounted filesystems. These are often referred to as HFS (Hierarchical File System) files, some people refer to these as files in USS (Unix System Services).
3. Members of classic z/OS partitioned non-RECFM=U datasets
4. Members of classic z/OS partitioned RECFM=U datasets (load libraries)



## How do I use GetListing?

**Alternative #1**

You can use `GetListing()` with an empty path and with `FtpListOption.NoPath`, which causes FluentFTP to use the `LIST` command **without** any further parameters - the zOS FTP Server accepts this in the z/OS realm and in the HFS / USS realm.

This in turn means that you must `CWD` to the desired working directory before doing the `GetListing("", FtpListOption.NoPath`.

```
			string zosPath = "'MYUSER.PRODUCT.CLIB'";
			FTP_Sess.Execute("CWD " + zosPath);
			FtpListItem[] list1 = FTP_Sess.GetListing("", FtpListOption.NoPath);
```



This currently means that the `item.FullName` returned by `GetListing(..)` is **not** correct at this time (because of the `FtpListOption.NoPath`). You need to do it yourself: Use zosPATH and depending on the situation of the item (i.e. HFS/USS, Dataset, Member), use slashes, periods, single quotes and parentheses (when the item is a member).

**Alternative #2**

You can use `GetListing()` **with a z/OS realm path** and **without** `FtpListOption.NoPath`. If the dataset exists, you will get a list with **one** entry. Otherwise your list will be empty.

_Append an asterisk to get a full listing_
To list all datasets **below** a partly qualified z/OS realm path, you can append `.*`. To list all members of a partitioned dataset, use `'HLQ......(*)'`.



## How do I navigate directories?

I do stuff like the following snippet:

```
					string pwd = GetPWD(); // Execute a PWD

					if (pwd[0] == '\'')
					{
						if (!InPDS)
							FTP_Hostfile = "'" + pwd.Trim('\'') + entry.Name + "'";
						else
							FTP_Hostfile = "'" + pwd.Trim('\'') + "(" + entry.Name + ")'";
					}
					else
						FTP_Hostfile = pwd + entry.Name;

					// and now do the ftp download...
```


You can of course also `CWD` qualifier by qualifier, like this:

```
			string zosPath = "'MYUSER.'";
			FTP_Sess.Execute("CWD " + zosPath);
			FtpListItem[] list1 = FTP_Sess.GetListing("", FtpListOption.NoPath);

			string zosPath = "PRODUCT";
			FTP_Sess.Execute("CWD " + zosPath);
			FtpListItem[] list2 = FTP_Sess.GetListing("", FtpListOption.NoPath);

			string zosPath = "CLIB";
			FTP_Sess.Execute("CWD " + zosPath);
			FtpListItem[] list3 = FTP_Sess.GetListing("", FtpListOption.NoPath);
```
and you can `CWD ..` , works also, even in the z/OS realm. 



## z/OS: How do I find out which directory I am in?

**GetPWD() for z/OS**

To find out where you are, use this snippet:

```
public string GetPWD()
{
	FtpReply reply = Form_Main.FTP_Sess.Execute("PWD");
	string pwd = reply.Message.Split(new char[] { ' ' })[0].Trim('\"');
	string rpwd;
	if (pwd == "/") rpwd = pwd;
	else if (pwd[0] == '/') rpwd = pwd + '/';
	else rpwd = pwd;
	return rpwd;
}
```
This works for all 4 z/OS realms.



## z/OS: How do I check if I am at the root directory?

To check if you are already "up at the top", use this snippet:

```
public bool AtRoot()
{
	string pwd = GetPWD();
	if (pwd == "/") return true;
	if (pwd[0] == '/') return false;
	if (pwd.Split('.').Length - 1 == 1) return true;
	return false;
}
```


## z/OS: How do I detect which realm my current working directory (CWD) is in?

Get the result of a `PWD` and check the first character. If it is a single quote, it is the classic z/OS dataset realm, otherwise expect unix-like paths and filenames.



## z/OS: How do I get the file size?

Since the z/OS CS FTP server does not support the SIZE command to get the file size, here is a quick way to get it (only works if the host file is known to exist):

```
FTP_Hostfile = "'SYS1.LINKLIB(IEFBR14)'";
...
...
        private static long GetHostFileSize()
        {
            FtpListItem[] list = FTP_Sess.GetListing(FTP_Hostfile);
            if (list.Length == 1)
                return list[0].Size;
            else
                return 0;
        }
```



## z/OS: How is the file size internally calculated?

The code will supply a size for each entry according to the following table:



### **HFS (or USS) realm:** 
Size is correct.

### **z/OS (aka MVS) datasets:**

**PS (i.e. non VSAM, non PDS, just sequential):**
Size is calculated by multiplying the used tracks by 3390-bytes-per-track (56664 bytes).
Depending on the RECFM (consider for example V, VB, VBA), and/or compression, 
this might overestimate the size by a large amount. Best results on RECFM F, FB, FBA.

**PO (i.e. Partitioned Dataset:**
Size is calculated by multiplying the used tracks by 3390-bytes-per-track (56664 bytes).
Depending on the RECFM (consider for example V, VB, VBA), and/or compression, 
this might overestimate the size by a large amount. Best results on RECFM F, FB, FBA.

**Members of a partitioned dataset:**

**_non-RECFM=U_** (for example: RECFM=FB, very common)
Size is returned as "number of records". This needs to be multiplied by LRECL of the partitioned dataset. See below on how to retrieve the LRECL value. You need to do this yourself.
Depending on the RECFM (consider for example V, VB, VBA), and/or compression, 
this might overestimate the size by a large amount. Best results on RECFM F, FB, FBA.

_Note that these file sizes depend on ISPF stats stored in the directory of the PDS for each member. These may be missing if the member was created by a non ISPF program. The size will then be reported as being zero. To create stats for such members, use a host-side program that invokes ISPF lib mngmt. service LMSTATS.

**_RECFM=U_**
Size is returned from the hex length field of the load library listing format and is correct



## z/OS: How do I check if a file exists?

Please refer to PR #765


## How to find out the LRECL using the FTP client?

Not tricky at all: Since the introduction of `MVSPUT` and `MVSGET` FTP subcommands (from z/OS 2.1 onwards), there is a virtually undocumented command `XDSS`, which is needed by the functionality of these new commands.

Here is an example:

```
XDSS 'GEEK.TESTPROG.ASM'
200-LASTREF=2021/10/18 DSEMPTY=FALSE
200 SITE PDSTYPE=PDSE RECFM=FB BLKSIZE=16000 DIRECTORY=1 LRECL=80 PRIMARY=3 SECONDARY=110 TRACKS EATTR=SYSTEM
```

So for PDS members you yourself need to do this: Get the LRECL from `XDSS` of the PDS dataset name and multiply the member's size by that value (but **not** if it is a RECFM=U dataset **!** - those member sizes are already correct).

Note that you will very likely not be able to enter the `XDSS` FTP subcommand at your favorite ftp client. You need to use it from your FluentFTP session programatically, like in this snippet:

```csharp
long LRECL;

if (entry.Type == FtpFileSystemObjectType.Directory)
{
	string pwd = GetPWD();
	if (pwd[0] == '\'')
	{
		LRECL = 0;
		FtpReply response = FTP_Sess.Execute("XDSS '" + pwd.Trim('\'') + entry.Name + "'");
		if (response.Success)
                        {
				// SITE PDSTYPE=PDSE RECFM=FB BLKSIZE=16000 DIRECTORY=1 LRECL=80 PRIMARY=3 SECONDARY=110 TRACKS EATTR=SYSTEM
				string[] words = response.Message.Split(' ');
				string[] val = words[5].Split('=');
				LRECL = Int64.Parse(val[1]);
			}
		InPDS = true;
	}
}
```

