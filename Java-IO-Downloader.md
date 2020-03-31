[Java IO official documentation](https://docs.oracle.com/javase/8/docs/api/java/io/package-summary.html)

This downloader uses Java IO to download files from internet. It can be paused or stopped whenever you want and it supports async !

Basic code example

```Java
// Create the downloader (downloads 10mio file)
// JIODownloader(fileUrl, outputFile, async)
final JIODownloader jioDownloader = new JIODownloader("http://ovh.net/files/10Mio.dat", new File("10mio-jio.dat"), false);

// Prepare downloader (buffers and url)
jioDownloader.prepare(); // !!! Throws IOException

// Start downloading
jioDownloader.download(); // !!! Throws IOException

// CODE BLOCKING UNTIL DOWNLOAD FINISH IF NOT ASYNC

// Dispose download after completion (memory cleaning)
jioDownloader.dispose(); // DO NOT USE NOW IF ASYNC (see DownloadHooks)
```