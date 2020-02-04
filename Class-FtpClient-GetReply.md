## FtpClient.GetReply()



<a name='M-FluentFTP-FtpClient-GetReply'></a>
### GetReply()

Retrieves a reply from the server. Do not execute this method
unless you are sure that a reply has been sent, i.e., you
executed a command. Doing so will cause the code to hang
indefinitely waiting for a server reply that is never coming.

##### Returns

FtpReply representing the response from the server



<a name='M-FluentFTP-FtpClient-GetReplyAsync-System-Threading-CancellationToken-'></a>
### GetReplyAsync()

Retrieves a reply from the server. Do not execute this method
unless you are sure that a reply has been sent, i.e., you
executed a command. Doing so will cause the code to hang
indefinitely waiting for a server reply that is never coming.

##### Returns

FtpReply representing the response from the server
