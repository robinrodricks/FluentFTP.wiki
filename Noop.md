Certain FTP servers require `NOOP` commands to be sent periodically to keep the connection alive. FluentFTP supports sending a `NOOP` command at the specified interval.

Please note that if you turn on the NOOP feature, SSL Buffering on the **control** connection will be forcibly turned **off**. The data connection will still have SSL Buffering without issues.

All credits for the development and testing of our excellent NOOP support go to [Michael Stiemke](https://github.com/FanDjango) and [Carl Krig](https://github.com/aliquid).



## Settings

  - **Config.NoopInterval** - Time to wait (in milliseconds) between sending NOOP commands to keep the control socket alive during long file transfers. Setting this interval too low will have a negative impact on performance. Setting this interval to 0 disables NOOP commands altogether. Increase this setting if you are getting timeouts during file transfers. See FAQ entry below for suggested values. **Default:** 0 (Disabled). Do not set this to be less than 15 seconds.


## What is the current status of NOOP support?

2022/09/29 with FluentFTP release v41:

**proftpd**

| Framework            | NOOP plain text | NOOP encrypted          |
| -------------------- | --------------- | ----------------------- |
| .NET 6.0+            | works           | works                   |
| .NET Framework 4.7+  | works           | works                   |


**vsftpd**

| Framework            | NOOP plain text | NOOP encrypted          |
| -------------------- | --------------- | ----------------------- |
| .NET 6.0+            | works           | works                   |
| .NET Framework 4.7+  | works           | works                   |

**bftpd**

| Framework            | NOOP plain text | NOOP encrypted          |
| -------------------- | --------------- | ----------------------- |
| .NET 6.0+            | works           |                         |
| .NET Framework 4.7+  | works           |                         |

**IBM z/OS CS FTP Server**

| Framework            | NOOP plain text | NOOP encrypted          |
| -------------------- | --------------- | ----------------------- |
| .NET 6.0+            | works           | works                   |
| .NET Framework 4.7+  | works           | works                   |

Other servers: Currently **Unknown**.

See the [full issue](https://github.com/robinrodricks/FluentFTP/issues/823) for more info.

## If NOOP handling fails, what does it result in?

The incorrect handling of `200...` responses to the NOOP command will typically cause the **next** command **after** the file transfer command to fail. The `RETR` or `STOR` command that was using the NOOP commands to keep it alive will typically end successfully.

As a workaround, you can disconnect the session after the file transfer and reconnect to continue.

## Why do we need to send NOOP commands?

NOOP commands are a way to keep-alive the FTP control connection. Failure to send these periodically results in **`Timed out trying to read data from the socket stream!`** errors.

Being able to solve problems where your control connection is being dropped because of a too long idle state really depends on many factors. There are a lot of places in between the client and server where this can happen, it can happen on the server too. 

The servers configuration might discourage keep alives, depending on its configuration.

The way a server reacts to keep alive tests (such as NOOP) will differ not only by its configuration - different servers are programmed differently.

Last but not least, we see different behaviour on the client side, depending on encryption, ssl protocol and the underlying .NET frameworks.

References:
1. [NOOP handling of different servers](https://lists.apache.org/thread/xzpclw1015qncvczt8hg3nom2p5vtcf5)
2. [Keep Alive Techniques in general (proftpd)](http://www.proftpd.org/docs/howto/KeepAlives.html) (here, read the section on FTP Keep Alive in detail).


## How do I set the NoopInterval property?

It seems that the AzureVM router or firewall does not respect TCP Keep-Alive on the control socket (port 21). When large file transfers runs on data socket (port 20 or passive) there is no traffic on the control socket and it breaks for after ~280s (perhaps 240s). Before mentioned workaround setting `EnableThreadSafeDataConnections = true`  simply caused the exception from the broken connection to be discarded, pretending all was fine and opening a new control socket.

The NOOP command responds something like '200 NOOP command successful.' or '200 NOOP: data transfer in progress' and is typically used by a FTP UI client to keep the control socket alive in-between commands, so it is a good candidate for using **during** long-running command executions (i.e. RETR/STOR). However the https://tools.ietf.org/html/rfc959 neither suggests that nor against it.

Indeed, googling shows that it has been proven in battle, with some odd complaints (see link to smartftp.com some comments back) that it could potentially cause file transfers to abort (remains to be proven) or make FTP servers behave strangely like not responding 200 (that is what I can see from IIS) or respond at the end of the file transfer (have no such evidence, but pull request attempted to cope with that in a rudimentary manner).

Suggested usage for `NoopInterval` (in milliseconds) from past experience;
- 0 (default) if you can get away with it do not fiddle with it, keeping in mind that sending commands during command execution might not be by the book for all FTP server implementations out there
- firewall timeout divided by 2, if you can determine the timeout by transferring files 10MB, 50MB, 100MB, 500MB, 1GB, 5GB
- 30000 or 45000 or 90000 (corresponding to 30s, 45s or 90s) would make sense
- not something like 1000 or 5000, that would be nonsensical because any socket must survive 5s silence, problem should be sought elsewhere like in the firewall

References:

1. [Original author comments from the PR that implemented Noop](https://github.com/robinrodricks/FluentFTP/pull/504)

## Why do I see many NOOP commands in sequence?

If you see a log like the following, and you don't want it, you can filter out **Verbose** messages. 

```
Command:  NOOP
Command:  NOOP
Command:  NOOP
Command:  NOOP
Command:  NOOP
Command:  NOOP
Command:  NOOP
Command:  NOOP
Command:  NOOP
Status:   Disposing FtpSocketStream...
Status:   Waiting for a response
Skipped:  200 Noop ok.
Skipped:  200 Noop ok.
Skipped:  200 Noop ok.
Skipped:  200 Noop ok.
Skipped:  200 Noop ok.
Skipped:  200 Noop ok.
Skipped:  200 Noop ok.
Skipped:  200 Noop ok.
Skipped:  200 Noop ok.
Skipped:  200 Noop ok.
Status:   Waiting - 8 seconds left
Status:   Waiting - 7 seconds left
Status:   Waiting - 6 seconds left
Status:   Waiting - 5 seconds left
Status:   Waiting - 4 seconds left
Status:   Waiting - 3 seconds left
Status:   Waiting - 2 seconds left
Status:   Waiting - 1 seconds left
Status:   Waiting - 0 seconds left
Status:   GetReply(...) sequence: 226,200,200,200,200,200,200,200,200,200,200
```

This means a data transfer was running, then finished. While it was running, `NOOP` commands were being issued. At the end of the transfer, we are then `Waiting for a response` and dispose the socket stream.

Because NOOPs had benn issued we then go into the "pick up the pending responses loop". There is a 226 (which need not be the first one in the sequence, mind you), there are any number of responses to the `NOOP`, whose spelling may also be different from server to server. The 10 second wait is from the [apache recommendation in this discussion](https://lists.apache.org/thread/xzpclw1015qncvczt8hg3nom2p5vtcf5) , it only happens if someone used NOOPs.

The whole thing actually only happens if someone caused one or more NOOPs to be issued. If **not** we would be in a blocking wait for the 226 or any fail messages and not in a 10 second loop.

If you request a NOOP every 30 seconds, but the transfer is over after 15 seconds, no NOOP would have been issued, therefore we would be in the non-NOOP **blocking mode**.

If you disable NOOPs entirely, the same is true, non-NOOP **blocking mode**.

If any number of NOOPs had been issued, you would go into the "10 second timer loop mode" (**non-blocking**) which picks up any number of errant 200 NOOP OK messages and also picks up the **one** important success/failure message that tells us about the status of the finished transfer.

The recommendation, mentioned above:

> I think that what we need to do is to collect (#NOOPs + 1) responses at the end with a read timeout 10s, filter out 500 and 200 and the remaining status will be 226 or an
error status.