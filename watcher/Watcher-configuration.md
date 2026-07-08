# Watcher Configuration

The `Watcher`'s behavior is highly configurable via Java System Properties. These should be set at application startup (e.g., using the `-D` flag). Alternatively, you can configure the `Watcher` programmatically by setting attributes in the `WatcherConfig` and `SystemConfig` classes when your application starts.

## `WatcherConfig` Properties

These properties control the default behavior of the `Watcher`, including the schedule and logger naming used by
`WatcherExecutorController`, `WatcherTimerController`, `WatcherServlet` and `WatcherJavaxServlet` when created via
their default `create()` overload, or without an explicit `slf4jtoys.watcher.name` servlet init-param. They are
configured through Java System Properties but can be overridden programmatically.

| Property                           | Default Value     | Description                                                                                             |
|:-----------------------------------|:------------------|:----------------------------------------------------------------------------------------------------------|
| `slf4jtoys.watcher.name`           | `watcher`         | The default watcher logger name, used unless a controller or servlet is given an explicit name.         |
| `slf4jtoys.watcher.delay`          | `60000` (1 min)   | The default initial delay before a controller's first run. Supports units: `ms`, `s`, `m`, `h`.          |
| `slf4jtoys.watcher.period`         | `600000` (10 min) | The default interval between subsequent runs of a controller. Supports units.                            |
| `slf4jtoys.watcher.message.prefix` | `""` (empty)      | A prefix added to the logger name for human-readable `INFO` messages.                                   |
| `slf4jtoys.watcher.message.suffix` | `""` (empty)      | A suffix added to the logger name for human-readable `INFO` messages.                                   |
| `slf4jtoys.watcher.data.prefix`    | `""` (empty)      | A prefix added to the logger name for machine-parseable `TRACE` messages.                               |
| `slf4jtoys.watcher.data.suffix`    | `""` (empty)      | A suffix added to the logger name for machine-parseable `TRACE` messages.                               |

Machine-parseable data logs are emitted at `TRACE` level. They are enabled by configuring the underlying logging framework (e.g., Logback) to allow `TRACE` on the data logger; there is no separate `dataEnabled` flag.

You can use prefixes and suffixes to route human-readable summaries and machine-parseable data to different loggers, allowing separate handling in your logging configuration.

## `SystemConfig` Properties

These properties control which metrics are collected from the JVM's `MXBean`s. They are `false` by default to minimize overhead. To enable a metric, set the corresponding property to `true`. Note that not all metrics are available on all platforms. They are configured through Java System Properties but can be overridden programmatically.

| Property                                    | Default Value | Description                                                         |
|:--------------------------------------------|:------------|:--------------------------------------------------------------------|
| `slf4jtoys.usePlatformManagedBean`          | `false`     | Enables collection of system CPU load from `OperatingSystemMXBean`. |
| `slf4jtoys.useMemoryManagedBean`            | `false`     | Enables detailed Heap/Non-Heap memory metrics from `MemoryMXBean`.  |
| `slf4jtoys.useClassLoadingManagedBean`      | `false`     | Enables class loading metrics from `ClassLoadingMXBean`.            |
| `slf4jtoys.useCompilationManagedBean`       | `false`     | Enables JIT compilation time metrics from `CompilationMXBean`.      |
| `slf4jtoys.useGarbageCollectionManagedBean` | `false`     | Enables garbage collection metrics from `GarbageCollectorMXBean`.   |

## Example Configuration

To run the default watcher every 5 minutes, collect CPU and detailed memory metrics, and send machine-parseable data logs to a separate logger, start your application with these flags and configure the data logger for `TRACE` in your logging framework (e.g., Logback):

```bash
java -Dslf4jtoys.watcher.period=5m \
     -Dslf4jtoys.watcher.data.prefix=data. \
     -Dslf4jtoys.usePlatformManagedBean=true \
     -Dslf4jtoys.useMemoryManagedBean=true \
     -jar my-application.jar
```

This configuration would result in:

* **INFO logs** being sent to the `watcher` logger.
* **TRACE logs** being sent to the `data.watcher` logger, which can be handled by a dedicated appender in your logging framework.
