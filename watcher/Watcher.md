# Watcher API Documentation

The `Watcher` is a minimalist, embedded monitoring solution within the *slf4j-toys* library. It is designed for
applications that need simple, effective, and inexpensive application health monitoring without resorting to external
solutions that are often complex, commercial, or expensive. By periodically collecting system metrics and logging them
through SLF4J, the `Watcher` provides an easy way to observe an application's runtime behavior directly from its logs.

The watcher is very elementary, but answers some fundamental questions:

* Is the JVM running?
* Does JVM have enough memory and cpu power?
* When does the application require more memory ou cpu power?
* Aproximately when did the JVM run out of memory ou cpu power?

## Core Concepts

The `Watcher` is a `Runnable` task that, when executed, **collects Metrics** and prints to a configured SLF4J logger:

* a **human-readable summary** (`INFO` level and `MSG_WATCHER` slf4j marker)
* a **machine-parseable data** JSON 5 string (`TRACE` level and `DATA_WATCHER`slf4j marker) .

## Collected Data

By default, the `Watcher` collects basic runtime memory information, which includes used, total, and max memory.
Further, if enabled in configuration, the `Watcher` may collect system load information and statistics for garbage
collection, class loading and
JIT compilation.

**Log Example**:

```
15/12/26 18:40 INFO watcher - Memory: 3,3MB 62,4MB 908,1MB; System load: 100
15/12/26 18:50 INFO watcher - Memory: 3,3MB 62,4MB 908,1MB; System load: 56
```

It is possible to enable a much wider range of metrics, including CPU load, garbage collection, and detailed memory pool
stats. These are disabled by default to minimize overhead but can be activated via `SystemConfig` properties.

For a full list of available metrics and how to enable them, please see the **`SystemConfig` Properties** section under
**Configuration**.

## Correlation and Ordering

In addition to performance metrics, every `Watcher`, if enabled in configuration, log event may contain two important
fields for tracking and
analysis:

* **`sessionUuid`**: A unique identifier generated once per JDK instance. This is essential in distributed
  environments (like microservices or clustered applications) where logs from multiple instances are aggregated. You can
  use this UUID to filter logs and analyze the behavior of a specific JDK instance.

* **`position`**: A simple counter (`long`) that starts at 1 and increments for each `Watcher` event within a given
  session. This allows you to reliably order log messages chronologically, even if log collection systems receive them
  out of order.

These fields are crucial for making sense of logs in a complex, multi-instance environment.

## Usage Patterns

There are several ways to use the `Watcher`, depending on your application's architecture.

1) `WatcherSingleton`: The Quick and Simple Approach
2) 