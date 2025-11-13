# Watcher Configuration

The `Watcher`'s behavior is highly configurable via Java System Properties. These should be set at application startup (
e.g., using the `-D` flag).
Alternatively, you can use global (statick) attributes in the `WatcherConfig` and `SystemConfig`
classes to configure the `Watcher` programmatically as soon as your application starts.

## `WatcherConfig` Properties

The `WatcherConfig` class is a static singleton with attributes that control the `WatcherSingleton` and logger naming and timer.
These attributes are set via Java System Properties and may be overridden programmatically.

| Property                           | Default Value     | Description                                                                                 |
|:-----------------------------------|:------------------|:--------------------------------------------------------------------------------------------|
| `slf4jtoys.watcher.name`           | `watcher`         | The base logger name for the default watcher used by `WatcherSingleton`                     |
| `slf4jtoys.watcher.delay`          | `60000` (1 min)   | Initial delay before the `WatcherSingleton` first run. Supports units: `ms`, `s`, `m`, `h`. |
| `slf4jtoys.watcher.period`         | `600000` (10 min) | Interval between `WatcherSingleton` subsequent runs. Supports units.                        |
| `slf4jtoys.watcher.data.enabled`   | `false`           | Set to `true` to enable the `TRACE` level data logs with machine-parseable data.            |
| `slf4jtoys.watcher.message.prefix` | `""` (empty)      | A prefix added to the logger name for `INFO` messages human-readable summary.               |
| `slf4jtoys.watcher.message.suffix` | `""` (empty)      | A suffix added to the logger name for `INFO` messages human-readable summary.               
| `slf4jtoys.watcher.data.prefix`    | `""` (empty)      | A prefix added to the logger name for `TRACE` messages with machine-parseable data.         |
| `slf4jtoys.watcher.data.suffix`    | `""` (empty)      | A suffix added to the logger name for `TRACE` messages with machine-parseable data.         |

You may set message or data prefix and suffix to apply specific logger configution to the human-readable
summary and machine-parseable data logs, handling the case where you want to send them to different loggers.

## `SystemConfig` Properties

The `SystemConfig` class is a static singleton with boolean attributes that control which metrics are collected from the JVM's `MXBean`s.
They are `false` by default to minimize overhead. Set them to `true` to enable collection. Not all metrics are available on all platforms.
These attributes are set via Java System Properties and may be overridden programmatically.

| Property                                    | Default | Description                                                         |
|:--------------------------------------------|:--------|:--------------------------------------------------------------------|
| `slf4jtoys.usePlatformManagedBean`          | `false` | Enables collection of system CPU load from `OperatingSystemMXBean`. |
| `slf4jtoys.useMemoryManagedBean`            | `false` | Enables detailed Heap/Non-Heap memory metrics from `MemoryMXBean`.  |
| `slf4jtoys.useClassLoadingManagedBean`      | `false` | Enables class loading metrics from `ClassLoadingMXBean`.            |
| `slf4jtoys.useCompilationManagedBean`       | `false` | Enables JIT compilation time metrics from `CompilationMXBean`.      |
| `slf4jtoys.useGarbageCollectionManagedBean` | `false` | Enables garbage collection metrics from `GarbageCollectorMXBean`.   |

## Example Configuration

To run the default watcher every 5 minutes, collecting CPU and detailed memory metrics, and sending machine-parseable
data logs to a
separate logger, you would start your application with these flags:

```bash
java -Dslf4jtoys.watcher.period=5m \
     -Dslf4jtoys.watcher.data.enabled=true \
     -Dslf4jtoys.watcher.data.prefix=data. \
     -Dslf4jtoys.usePlatformManagedBean=true \
     -Dslf4jtoys.useMemoryManagedBean=true \
     -jar my-application.jar
```

This configuration would result in:

* **INFO logs** going to `watcher`.
* **TRACE logs** going to `data.watcher` (to be handled by a dedicated logback appender writing to a specific file).
