# Core Concepts of slf4j-toys

This document outlines the core concepts, goals, and design principles of the `slf4j-toys` project.
It is intended to guide the development of specific documentation in the wiki and Javadocs.

## Goals

*   Inform about the state and lifecycle of application operations.
*   Inform about the state of the Java runtime.
*   Inform about characteristics of the Java runtime and underlying infrastructure.
*   Allow logging through standard print streams.

## Technical Requirements

*   Easy configuration via system properties or static attributes.
*   Use SLF4J for broad compatibility with logging frameworks.
*   Compatible with major Java ecosystems (JavaSE, JakartaEE, Spring, etc.).
*   Small footprint with no external dependencies (besides SLF4J).
*   No external configuration files.
*   Strongly inclined towards Logback as the reference logging framework.

## Core Components

### Meter

Provides information about the lifecycle of operations.

*   A clear distinction of the outcome:
    *   Successful (and which **flow** if several successful outcomes are possible).
    *   Unsuccessful due to expected reasons.
    *   Technical failure.
*   **Count**: How many times an operation has been executed.
*   **Execution Time**: Reports the duration of an operation.
*   **Threshold**: Optionally, reports if execution time was within a given threshold.
*   **Progress**: Optionally, reports iterations and progress of an operation.
*   **Runtime Status**: Reports the Java runtime status as configured for `Watcher`.

### Watcher

Provides information about the state of the Java runtime.

*   **Count**: How many times the runtime status has been reported.
*   **Memory**: Reports memory usage (min, current, max heap).
*   **CPU**: Reports CPU usage.
*   **Classloading**: Reports classloader statistics.
*   **Garbage Collection**: Reports garbage collector statistics.

### Reporter

Provides a simple interface for reporting characteristics of the Java runtime and underlying
infrastructure.

## Design Principles

*   **Delegate, Don't Reinvent**: Leverages the underlying logging framework for event handling
    (storing, filtering, reporting). The library's responsibility is to *generate* events, not manage them.
*   **Human-Readable**: Favors simple, clear log messages for human consumption.
*   **Machine-Parsable**: Provides simple, structured log messages for machine consumption.
*   Utilizes JSON 5 for structured data, as it offers a simple, machine-parsable, and compact
    representation.

### Common Design Principles

*   **Runtime UUID**: Each `slf4j-toys` instance generates a unique identifier (UUID) for itself,
    enabling correlation of logs from the same JVM instance.

### Meter Design Principles

*   Operations are uniquely identified by a category and an operation name.
*   Neters shall be organized as a hierarchy of categories.
*   Each operation belongs to a category, and is identified by its name.
*   Events are also tagged with the runtime UUID.
*   The lifecycle of an event has states: `START`, `SUCCESS`, `REJECT`, `FAILURE`, or `PROGRESS`.
*   If the state is `REJECT` or `SUCCESS`, the execution time is reported.
*   An execution time threshold may be configured. If the execution time exceeds the threshold,
    an additional state `SLOW` is set.
*   A number of iterations may be configured. If events are reported during the operation's
    execution, the event may report progress and speed (iterations/second).
*   The operation may be tagged with a description.
*   The operation may have key-value pairs associated with it as context. These pairs may be added
    to the operation's context before starting execution or during execution, but not after
    finishing execution.
*   Each operation is related to a single logger.
*   The logger name is derived from the operation name.

### Watcher Design Principles

*   Each `Watcher` is related to a single logger.
*   Events are identified by the watcher name and execution count.
*   Events are also tagged with the runtime UUID.
*   The logger name is derived from the `Watcher`'s name.

### Logging Principles

Each event from `Meter` or `Watcher` is represented by a pair of log messages:

*   A **human-readable summary** at `INFO` level, accompanied by a `MSG_*` SLF4J marker.
*   A **machine-parseable data** string (JSON5) at `TRACE` level, accompanied by a `DATA_*` SLF4J marker.
*   The derived logger name of an operation or watcher may be prefixed or suffixed with a string
    specified in the configuration. This can help configure the logging framework to handle the
    messages appropriately.