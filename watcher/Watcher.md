# Watcher API Documentation

The `Watcher` is a minimalist, embedded monitoring solution within the *slf4j-toys* library. It is designed for
applications that need simple, effective, and inexpensive application health monitoring without resorting to external
solutions that are often complex, commercial, or expensive. By periodically collecting system metrics and logging them
through SLF4J, the `Watcher` provides an easy way to observe an application's runtime behavior directly from its logs.

The watcher is very elementary, but answers some fundamental questions:

* Is the JVM running?
* Does the JVM have enough memory and CPU power?
* When does the application require more memory and CPU power?
* Approximately when did the JVM run out of memory or CPU power?

## How It Works

The `Watcher` is a `Runnable` task that, when executed, collects metrics about the state of the Java runtime and logs them to a configured SLF4J logger. For each execution, it generates two log entries:

* a **human-readable summary** (at `INFO` level with the `MSG_WATCHER` SLF4J marker)
* a **machine-parseable data** string in JSON5 format (at `TRACE` level with the `DATA_WATCHER` SLF4J marker)

This dual-logging approach caters to both human operators and automated log analysis tools, following the design principles of `slf4j-toys`.

## Collected Data

By default, the `Watcher` collects basic runtime memory information (used, total, and max heap). However, it can be configured to capture a wider range of metrics, including:

*   **Memory**: Reports memory usage (min, current, max heap).
*   **CPU**: Reports CPU usage.
*   **Classloading**: Reports classloader statistics.
*   **Garbage Collection**: Reports garbage collector statistics.
*   **JIT Compilation**: Reports statistics on the Just-In-Time compiler.

**Log Example**:

```
15/12/26 18:40 INFO watcher - Memory: 3,3MB 62,4MB 908,1MB; System load: 100
15/12/26 18:50 INFO watcher - Memory: 3,3MB 62,4MB 908,1MB; System load: 56
```

These additional metrics are disabled by default to minimize overhead but can be activated via configuration. For a full list, please see the **Watcher Configuration** documentation.

## Correlation and Identification

To facilitate log analysis, especially in distributed environments, each `Watcher` event is tagged with two important identifiers:

* **`runtimeUuid`**: A unique identifier (UUID) generated once per JVM instance. This allows you to correlate all logs originating from the same application instance, which is essential when logs from multiple services or cluster nodes are aggregated.

* **`count`**: A counter (`long`) that tracks the number of times the runtime status has been reported by a *single* `Watcher` instance. This allows you to reliably order log messages chronologically **for that instance**. Because each `Watcher` maintains its own counter, two distinct instances with the same name will produce interleaved sequences in the same logger. If your downstream analysis relies on a single ordered sequence per name, ensure only one `Watcher` instance uses that name.

These fields are crucial for making sense of logs in a complex, multi-instance environment.

## Usage

You can use the `Watcher` in several ways, depending on your application's needs.

### Manual Instantiation

For full control, you can instantiate and manage the `Watcher` yourself. This is the foundation for framework integration and custom scheduling.

```java
// Create a Watcher that logs to the "myApp.health" logger
Watcher myWatcher = new Watcher("myApp.health");

// Run it once manually
myWatcher.run();
```

### Automated Scheduling

For most applications, you'll want to run the `Watcher` periodically. `slf4j-toys` provides two built-in controllers for simple applications (`WatcherExecutorController` and `WatcherTimerController`); for enterprise applications, it's best to use your framework's scheduling capabilities.

*   **Built-in controllers**: `WatcherExecutorController` (recommended) or `WatcherTimerController` for standalone apps.
*   **Spring Boot**: Use the `@Scheduled` annotation.
*   **Java EE / Jakarta EE**: Use `@Schedule` with an EJB Timer.

For detailed examples, see the specific use case documentation.

## See Also

*   [Watcher Configuration](Watcher-configuration.md)
*   [Use Case: `WatcherExecutorController` / `WatcherTimerController` for Simple Applications](Watcher-use-case-controllers.md)
*   [Use Case: Integration with Spring Boot](Watcher-use-case-spring-boot.md)
*   [Use Case: Integration with Java EE / Jakarta EE](Watcher-use-case-javaee.md)
*   [Use Case: On-Demand Monitoring with `WatcherServlet` / `WatcherJavaxServlet`](Watcher-use-case-servlet.md)
*   [Advanced Logger Configuration](Watcher-logger-configuration.md)
