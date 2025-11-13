# Watcher Logging Behavior

The `Watcher` uses slf4j logging standards to provide strong control over how and where its logs are written.
Human-readable (`INFO`) and machine-parseable (`TRACE`) logs are produced by the `Watcher` and sent to a configured
logger. Additionally, human-readable logs are marked with a special `slf4j` marker (`MSG_WATCHER`) and machine-parseable
logs are marked with another special `slf4j` marker (`MSG_WATCHER_DATA`). This allows you to use SLF4J markers
to allow advanced filtering in logging frameworks like Logback.

## Logger Naming

When you create a `Watcher`, you provide a base name for its logger (e.g., `"app-health"`).

* The `WatcherSingleton` uses a default name of `"watcher"`, which can be overridden by the `slf4jtoys.watcher.name`
  system property.

You can further customize this by adding prefixes and suffixes, allowing you to direct human-readable (`INFO`) and
data (`TRACE`) messages to different loggers. This is configured via system properties like
`slf4jtoys.watcher.message.prefix` and `slf4jtoys.watcher.data.prefix`.

## SLF4J Markers for Filtering

Every log message produced by the `Watcher` includes an SLF4J `Marker`. This enables advanced filtering in logging
frameworks like Logback.

* **`MSG_WATCHER`**: This marker is attached to the human-readable `INFO` messages.
* **`DATA_WATCHER`**: This marker is attached to the machine-parseable `TRACE` messages.

## Advanced Logback Configuration Examples

Here are two methods to separate the machine-parseable data logs (`TRACE` level) into a dedicated file, which is useful
for automated processing.

### Method 1: Filtering by Marker

This approach uses Logback's `MarkerFilter` to identify data logs. It works regardless of the logger's name and is very
precise.

First, ensure data logging is enabled via system property:
`-Dslf4jtoys.watcher.data.enabled=true`

Then, configure your `logback.xml`:

```xml

<configuration>
    <!-- Appender for WATCHER_DATA logs -->
    <appender name="WATCHER_DATA_FILE" class="ch.qos.logback.core.FileAppender">
        <file>watcher-data.log</file>
        <encoder>
            <pattern>%d{HH:mm:ss.SSS} %msg%n</pattern>
        </encoder>
        <!-- Filter to accept only logs with the WATCHER_DATA marker -->
        <filter class="ch.qos.logback.classic.filter.MarkerFilter">
            <marker>WATCHER_DATA</marker>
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

This approach uses the `WatcherConfig` properties to add a specific prefix to the data logger's name. You then configure
Logback to capture all logs under that name.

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
