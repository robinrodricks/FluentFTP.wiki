## File Transfer Speed

Currently, the synchronous `FtpClient` is much faster than the async `AsyncFtpClient`.

As a sample we will download a 1.07 GB file inside a 1Gbps local ethernet network:

### FtpClient

- Download speed was **104.1 MB/s**
- Download duration was 2.73 hours
- This speed is close to the theoretical max.

### AsyncFtpClient

- Download speed was **20.5 MB/s**
- Download duration was 13.88 hours