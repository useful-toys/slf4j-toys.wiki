There are a few static attributes that customize SLF4J-TOYS behavior as explained below.
These attributes may be set via system properties that are read at application startup.
Or you may set these attributes programmatically.


## Meter

### Time to wait before reporting next progress status

Meter allows reporting progress status of incremental operations by calling the `inc`, `incBy` and `incTo` methods on each step. To prevent crowding the log file and to prevent performance degradation, Meter waits a minimal amount of time before printing the next status message.

 * **System property:** `slf4jtoys.watcher.delay`
 * **Static attribute:** `MeterConfig.progressPeriodMilliseconds`
 * **Default value:** 1 minute.

The number represents a long integer that represents milliseconds. The system property allows the number suffixed with 'ms', 's', 'm' and 'h' to represent milliseconds, seconds, minutes and hours.

### If `Meter` prints the category on the 1-line summary message.

The category groups operations that are closely related.
Usually, the category is the same as logger name declared within the class that creates the `Meter`.
The usual logger configuration already includes the logger name.
But if your logger configuration omits the logger name, then you may set this property to true.

 * **System property:** `slf4jtoys.meter.print.category`
 * **Static attribute:** `MeterConfig.printCategory`
 * **Default value:** false.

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

## System status

Following properties control which system status data will be collected. 
Each enviroment may or may not support/allow each of these aproaches.

### If memory usage status is retrieved from MemoryMXBean.

 * **System property:** `slf4jtoys.useMemoryManagedBean`
 * **Static attribute:** `SystemConfig.useMemoryManagedBean`
 * **Default value:** false.

### If class loading status is retrieved from ClassLoadingMXBean.

 * **System property:** `slf4jtoys.useClassLoadingManagedBean`
 * **Static attribute:** `SystemConfig.useClassLoadingManagedBean`
 * **Default value:** false.

### If JIT compiler status is retrieved from CompilationMXBean.

 * **System property:** `slf4jtoys.useCompilationManagedBean`
 * **Static attribute:** `SystemConfig.useCompilationManagedBean`
 * **Default value:** false.

### If garbage collector status is retrieved from GarbageCollectorMXBean.

 * **System property:** `slf4jtoys.useGarbageCollectionManagedBean`
 * **Static attribute:** `SystemConfig.useGarbageCollectionManagedBean`
 * **Default value:** false.

### If operating system status is retrieved from OperatingSystemMXBean.

 * **System property:** `slf4jtoys.usePlatformManagedBean`
 * **Static attribute:** `SystemConfig.usePlatformManagedBean`
 * **Default value:** false.

## Logger Framework Hacks

Some execution environments may result in inconvenient log message patterns depending on the underlying logger framework. For example, instead of logger name, Google App Engine prints class and method name from where the logging message was produced. On such situations, following attributes may help.

### Use JUL instead of SLF4J **

Uses JUL instead of SLF4J for `start`, `progress`, `ok`, `reject` and `fail` messages. 
This hack might be reasonable when the SLF4J integration does not work well over the underlying logger framework.

 * **System property:** `slf4jtoys.hack.jul.enable`
 * **Static attribute:** `LoggerConfig.hackJulEnable`
 * **Default value:** false.

### Replace class and method name with logger name

Replaces source class name and source method name of the JUL LogRecord with logger name. 
This hack might be reasonable when the underlying logger framework does not support logger name or if it forces printing messages with class and method name. (Example: Google App Engine).

 * **System property:** `slf4jtoys.hack.jul.replaceSource`
 * **Static attribute:** `LoggerConfig.hackJulReplaceSource`
 * **Default value:** false.