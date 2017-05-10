Welcome to the FluentFTP wiki!

The wiki is mostly unused because all of the relevant docs are provided in the Readme.md file.
We only list untested code and other misc stuff here.

### Changelog

#### 17.0.0
- Add new OS-specific directory listing parsers to GetListing() and GetObjectInfo()
- Support GetObjectInfo() even if machine listings are not supported by the server
- Add `existsMode` to UploadFile() and UploadFiles() allowing for skip/overwrite and append
- Remove all usages of string.Format to fix reliability issues caused with UTF filenames
- Fix issue of broken files when uploading/downloading through a FTP proxy
- Improve performance of FileExists() and GetNameListing()

#### 16.5.0
- Add async/await support to all methods for .NET 4.5 and onwards (Thank you [jblacker](https://github.com/jblacker))

### X509 certificates for SFTP

Firstly see this FAQ entry - https://github.com/hgupta9/FluentFTP#client-certificates

You need the certificate added into your local store, and then do something like this:

```
FluentFTP.FtpClient client = new FluentFTP.FtpClient();
client.Host = "WWW.MYSITE.COM";
//client.Port = 6371;
client.Credentials = new NetworkCredential("USER","PASS");

// Select certificate and add to client
X509Store store = new X509Store("MY", StoreLocation.LocalMachine);
store.Open(OpenFlags.ReadOnly | OpenFlags.OpenExistingOnly);
X509Certificate2Collection collection = (X509Certificate2Collection)store.Certificates;
X509Certificate2Collection fcollection = (X509Certificate2Collection)collection.Find(X509FindType.FindByTimeValid, DateTime.Now, false);
X509Certificate2Collection scollection = X509Certificate2UI.SelectFromCollection(fcollection, "Select a certificate", "Select a certificate", X509SelectionFlag.MultiSelection); 

if (scollection.Count != 1)
{
    throw new Exception("Error: You have not chosen exactly one certificate");
 }
foreach (X509Certificate2 x509 in scollection)
{
    client.ClientCertificates.Add(x509);
}
store.Close();

//client.ReadTimeout = 10000;
client.Connect();
```

This is another way. And use X509Certificate2. I've been unable to get X509Certificate to work and from my reading it's because it's an incomplete implementation.

```
public void InitSFTP(){

    FluentFTP.FtpClient client = new FluentFTP.FtpClient();
    X509Certificate2 cert_grt = new X509Certificate2("C:\mycert.xyz"); 
    conn.Host = "WWW.MYSITE.COM";
    //conn.Port = 123;
    conn.Credentials = new NetworkCredential("USER", ""PASS""); 
    conn.EncryptionMode = FtpEncryptionMode.Explicit; 
    conn.DataConnectionType = FtpDataConnectionType.PASV; 
    conn.DataConnectionEncryption = true; 
    conn.EnableThreadSafeDataConnections = false; 
    conn.ClientCertificates.Add(cert_grt); 
    conn.ValidateCertificate += new FtpSslValidation(OnValidateCertificate); 
    conn.Connect();
}       

private void OnValidateCertificate(FtpClient control, FtpSslValidationEventArgs e)
{
    e.Accept = true;
}
```
