## API

  - **new FtpClientHttp11Proxy**() - Creates and returns a new FTP client to connect using an HTTP 1.1 proxy.
  
  - **new FtpClientUserAtHostProxy**() - Creates and returns a new FTP client to connect using a User@Host proxy.
  
  - **new FtpClientBlueCoatProxy**() - Creates and returns a new FTP client to connect using the BlueCoat proxy.
  
## FAQs

  - [How do I login with an FTP proxy?](#faq_loginproxy)



--------------------------------------------------------
<a name="faq_loginproxy"></a>
**How do I login with an FTP proxy?**

Create a new instance of `FtpClientHttp11Proxy` or `FtpClientUserAtHostProxy` and use FTP properties/methods like normal.

