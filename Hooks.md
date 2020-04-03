Downloader hooks are used to receive events from downloaders (download started, paused, finished...).

**All hook must be extended from the DownloaderHook abstract class**

Basic hook methods
```Java
import com.dandan2611.downloadup.hook.DownloaderHook;

public class MyBasicHook extends DownloaderHook {

    @Override
    public void onDownloadPrepared(AbstractDownloader downloader) {
        // CODE GOES HERE
    }

    @Override
    public void onDownloadDisposed(AbstractDownloader downloader) {
        // CODE GOES HERE
    }

    @Override
    public void onDownloadStarted(AbstractDownloader downloader) {
        // CODE GOES HERE
    }

    @Override
    public void onDownloadStopped(AbstractDownloader downloader) {
        // CODE GOES HERE
    }

    @Override
    public void onDownloadPaused(AbstractDownloader downloader) {
        // CODE GOES HERE
    }

    @Override
    public void onDownloadResumed(AbstractDownloader downloader) {
        // CODE GOES HERE
    }

    @Override
    public void onDownloadFinished(AbstractDownloader downloader) {
        // CODE GOES HERE
    }
    
}

```

## Adding hooks to downloader
Adding hook class to downloader is very simple, you just have to call the `setHook(...)` method !

## If you have a async downloader
We recommend disposing downloaders after using them, if you are using a async downloader, you can dispose it in the "onDownloadFinished" hook

Example:
```Java
import com.dandan2611.downloadup.hook.DownloaderHook;

public class MyBasicHook extends DownloaderHook {

    @Override
    public void onDownloadFinished(AbstractDownloader downloader) {
        downloader.dispose();
    }
    
}

```
