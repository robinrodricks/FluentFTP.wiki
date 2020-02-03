## API

  - **new FtpClientHttp11Proxy**() - Creates a new FTP client to connect using an HTTP 1.1 proxy.
  
  - **new FtpClientUserAtHostProxy**() - Creates a new FTP client to connect using a User@Host proxy.
  
  - **new FtpClientBlueCoatProxy**() - Creates a new FTP client to connect using the BlueCoat proxy.
  
## FAQs

  - [How do I login with an FTP proxy?](#faq_loginproxy)



--------------------------------------------------------
<a name="faq_loginproxy"></a>
**How do I login with an FTP proxy?**

Create a new instance of one of the proxy classes and then use any of the [available API](https://github.com/robinrodricks/FluentFTP/wiki) to control the connection.

