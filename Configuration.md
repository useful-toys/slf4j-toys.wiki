There are a few static attributes that customize SLF4J-TOYS behavior as explained below.
These attributes may be set via system properties that are read at application startup.
Or you may set these attributes programmatically.

## Logger Message Pattern



## Meter



## Watcher

By default, the watcher logs a message every minute.
The system properties may

### Time to wait before reporting the first watcher status.
 * **System property:** `slf4jtoys.watcher.delay`
 * **Static attribute:** `WatcherConfig.delayMilliseconds`
 * **Default value:** 1 minute.

The number represents a long integer that represents milliseconds. The system property allows the number suffixed with 'ms', 's', 'm' and 'h' to represent milliseconds, seconds, minutes and hours.

### Time period to wait before reporting further watcher status.
 * **System property:** `slf4jtoys.watcher.period`
 * **Static attribute:** `WatcherConfig.periodMilliseconds`
 * **Default value:** 1 minute.

The number represents a long integer that represents milliseconds. The system property allows the number suffixed with 'ms', 's', 'm' and 'h' to represent milliseconds, seconds, minutes and hours.

### Examples ###

**Java code:**
    public static void main(final String argv[]) {
       /* Log messages every 30 seconds. */
       WatcherConfig.delayMilliseconds = 30 * 1000;
       WatcherConfig.periodMilliseconds = 30 * 1000;
       ...
    }

**System properties:**
    slf4jtoys.watcher.delay=30s
    slf4jtoys.watcher.period=30s