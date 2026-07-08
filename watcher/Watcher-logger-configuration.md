# Advanced Logger Configuration

The `Watcher` uses standard SLF4J logging, which gives you strong control over how and where its logs are written. This document provides examples of advanced logging configurations using Logback.

## Differentiating Log Types

The `Watcher` generates two types of log messages, which can be filtered and routed independently:

1.  **Human-Readable Summaries**: Logged at `INFO` level with the `MSG_WATCHER` SLF4J marker.
2.  **Machine-Parseable Data**: Logged at `TRACE` level with the `DATA_WATCHER` SLF4J marker.

This allows you to, for example, send human-readable logs to the console while routing machine-parseable data to a separate file for automated analysis.

## Logger Naming

When you create a `Watcher`, you provide a base name for its logger (e.g., `"app-health"`). `WatcherConfig` defaults this name to `"watcher"`, which can be overridden by the `slf4jtoys.watcher.name` system property — this is what `WatcherExecutorController`/`WatcherTimerController` use by default, and what `WatcherServlet`/`WatcherJavaxServlet` fall back to when no `slf4jtoys.watcher.name` servlet init-param is configured.

You can further customize this by adding prefixes and suffixes to the logger names for `INFO` and `TRACE` messages separately. This is configured via system properties like `slf4jtoys.watcher.message.prefix` and `slf4jtoys.watcher.data.prefix`.

## Advanced Logback Configuration Examples

Here are two methods to separate the machine-parseable data logs (`TRACE` level) into a dedicated file.

### Method 1: Filtering by Marker

This approach uses Logback's `MarkerFilter` to precisely identify data logs, regardless of the logger's name.

First, ensure data logging is enabled via a system property:
`-Dslf4jtoys.watcher.data.enabled=true`

Then, configure your `logback.xml`:

```xml
<configuration>
    <!-- Appender for DATA_WATCHER logs -->
    <appender name="WATCHER_DATA_FILE" class="ch.qos.logback.core.FileAppender">
        <file>watcher-data.log</file>
        <encoder>
            <pattern>%d{HH:mm:ss.SSS} %msg%n</pattern>
        </encoder>
        <!-- Filter to accept only logs with the DATA_WATCHER marker -->
        <filter class="ch.qos.logback.classic.filter.MarkerFilter">
            <marker>DATA_WATCHER</marker>
            <onMatch>ACCEPT</onMatch>
            <onMismatch>DENY</onMismatch>
        </filter>
    </appender>

    <!-- Appender for all other application logs -->
    <appender name="STDOUT" class="ch.qos.logback.core.ConsoleAppender">
        <encoder>
            <pattern>%d %-5level [%thread] %logger{36} - %msg%n</pattern>
        </encoder>
    </appender>

    <root level="TRACE">
        <appender-ref ref="STDOUT"/>
        <appender-ref ref="WATCHER_DATA_FILE"/>
    </root>
</configuration>
```

### Method 2: Filtering by Logger Name Prefix

This approach uses a configuration property to add a specific prefix to the data logger's name. You then configure Logback to capture all logs under that name.

First, configure the prefix and enable data logging via system properties:
`-Dslf4jtoys.watcher.data.enabled=true`
`-Dslf4jtoys.watcher.data.prefix=data.`

This will cause data logs from a watcher named `my-app` to be sent to a logger named `data.my-app`.

Then, configure your `logback.xml` to redirect logs from any logger starting with `data.` to a specific file.

```xml
<configuration>
    <!-- Appender for data logs -->
    <appender name="DATA_FILE" class="ch.qos.logback.core.FileAppender">
        <file>data.log</file>
        <encoder>
            <pattern>%d{HH:mm:ss.SSS} %msg%n</pattern>
        </encoder>
    </appender>

    <!-- Appender for all other application logs -->
    <appender name="STDOUT" class="ch.qos.logback.core.ConsoleAppender">
        <encoder>
            <pattern>%d %-5level [%thread] %logger{36} - %msg%n</pattern>
        </encoder>
    </appender>

    <!--
      Define a logger for the 'data' namespace.
      It will send logs to DATA_FILE and, with additivity=false,
      prevent them from also going to the root logger's appenders.
    -->
    <logger name="data" level="TRACE" additivity="false">
        <appender-ref ref="DATA_FILE"/>
    </logger>

    <root level="INFO">
        <appender-ref ref="STDOUT"/>
    </root>
</configuration>
```

#See also [Logback Extensions to format log messages with colors and semantics](../Logback-extensions.md)