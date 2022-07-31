## Test Suite

- `FluentFTP.Tests` - Test suite that tests FluentFTP components (unit testing) as well as all major FTP functionality against test FTP servers (integration testing).

- `FluentFTPServer` - Virtual FTP server management used by the test suite.

- `FluentFTPServer.Docker` - Docker source files used to build the docker images for the FTP servers we can test against.

## Supported Servers

We have an extensive automated test suite that tests FluentFTP against these servers. We use docker to locally manage virtual FTP servers that are used for testing.

The supported servers are listed below, feel free to add more if you can develop or find docker images for more FTP servers!

| Server      		| Original Project	| 
|---------------	|-----------		|
| **VsFTPd**      	| https://github.com/panubo/docker-vsftpd     		| 
| **CrushFTP**      | https://github.com/MarkusMcNugen/docker-CrushFTP     		| 
| **FileZilla**     | https://github.com/jlesage/docker-filezilla     		| 
| **glFTPd**      	| https://github.com/jonathanbower/docker-glftpd		| 
| **ProFTPD**      	| https://github.com/kibatic/docker-proftpd     		| 
| **PureFTPd**      | https://github.com/stilliard/docker-pure-ftpd	| 

