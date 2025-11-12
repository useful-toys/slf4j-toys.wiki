Goals:
 * informing about state of life cycle of operations.
 * informing about state of the java runtime.
 * informing about charactesistics of the java runtime and underlying infrastructure.
 * allow logging through printstreams

Technical requirements:
 * easy overall configuration using system properties.
 * alternative overall configuration using static attributes.
 * use slf4j for wide range of logging frameworks.
 * compatible with relevant frameworks, javase, javaee, spring, etc.
 * small footprint
 * no dependencies (except slf4j itself)
 * no external configuration files
 * strongly inclined to used Logback as a logging framework.

Meter provides State of life cycle of operations with following requirements:
 * Count how many times operations have been executed
 * Report execution time
 * Optionally, report if execution time was within a given threshold
 * Optionally, report iterations and progress of the operation
 * Report status of the java runtime as configured for Watcher

Watcher provides State of the java runtime with following requirements:
 * Count how many times status of the java runtime has been reported
 * Report memory usage (min, current and max heap)
 * Report CPU usage
 * Report classloader statistics
 * Report gargabe collector statistics

Design principles:
 * Do not reinvent the requirements handle, store, filter and report events reported by this library. Leverage this requirements to the Logging framework, which alread has solved this requiments efficiently and reliably.
   * Storing
   * Filtering events by attributes
   * Separating events by attributes
 * Favor simple readable log messages for human consumption.
 * Provide simple parsable log messages for machine consumption.

Meter design principles:
 * Each operation is related to a single logger.
 * The logger name is derived from the operation name.
 
Watcher design principles:
 * Each Watcher is related to a single logger.
 * The logger name is derived from the Watcher name.

Logging principles:
* Each event from Meter or Watcher is represented by a pair of log messages:
  * a **human-readable summary** (`INFO` level and `MSG_WATCHER` slf4j marker)
  * a **machine-parseable data** JSON 5 string (`TRACE` level and `DATA_WATCHER`slf4j marker) .
