## Purpose

The `Meter` and `Watcher` produce short and readable messages and optionally produce detailed TRACE message for 
automatic parsing by another diagnoses or supervision tool.
This page explains how to parse details out from the TRACE message.

Example from `Watcher` TRACE message: *(may vary according to your logger message pattern)*

```
INFO watcher - Memory: 8,1MB 514,9MB 7,6GB
TRACE watcher - W{s=2e4993007395483da599180e92fce457;c=watcher;#=1;t=176502323629390;m=8084584|514850816|7624720384}
INFO watcher - Memory: 8,1MB 514,9MB 7,6GB
TRACE watcher - W{s=2e4993007395483da599180e92fce457;c=watcher;#=2;t=176503337582607;m=8084584|514850816|7624720384}48}
```

Example from `Meter` TRACE message: *(may vary according to your logger message pattern)*
```
DEBUG dao - Started: saveUser; 5,4ms; 5,4MB
TRACE dao - M{s=0384d520796d481db54515ca463375a9;c=dao;n=saveUser;#=1;t0=176148279447222;t1=176148279515994;m=5389720|514850816|7624720384}
INFO dao - OK: saveUser; 1030,9ms; 5,4MB; login=alice; role=admin
TRACE dao - M{s=0384d520796d481db54515ca463375a9;c=dao;n=saveUser;#=1;t0=176148279447222;t1=176148279515994;t2=176149310461406;ctx=[login:alice,role:admin];m=5389720|514850816|7624720384}
```

## Message pattern

A message from Watcher starts with `W{` and ends with `}`.
A message from Meter starts with `M{` and ends with `}`.
For example, you may use a regular expression to find all `W{...}` and `M{...}` structures within your log file.
The java regular expression for this purpose is: `(.)\{([^\}\\]*(?:\\.[^"\\]*)*)\}`

Each message contains a collection of `key=value` attributes, separated with semicolons `;`.
The value may be a string, a number, a tuple of numbers or a map. A map is enclosed within braces `[...}` and contains `key:value` entries separated by comma `,`.

Examples:
 * A string attribute: `W{...;s=e3d707c896404f9ebb89f47d9028f368;...}`
 * A number attribute: `W{...;t=175624948281295;...}` 
 * A tuple of numbers attribute: `W{...;m=13474664|514850816|7624720384;...}`
 * A map attribute: `M{...;ctx=[login:alice,role:admin];...} `

## Parsing how-to

In order to ease your parsing implementation, SLF4J-TOS provides methods that recognize and parse a log `Meter` or `Watcher` line to a value object.

`MeterData` is the value object for TRACE messages produces by `Meter`. 
`WatcherData` is the value object for TRACE messages produces by `Watcher`. 
Both contain a `read(String logMessage)` method that recognizes a log message.
If the logMessage contains a valid `W{...}` or `M{...}` structure, it copies all attributes into the object properties and returns `true`. Otherwise, it keep the object unmodified and returns false.

Following example parses a log file and extracts `Meter` and `Watcher` TRACE messages.

    /* Value objects that temporarily keep parsed attributes. */
    final MeterData meterData = new MeterData();
    final WatcherData watcherData = new WatcherData();
    String line;
    try (BufferedReader reader = new BufferedReader(new FileReader(logFileName))) {
        while ((line = reader.readLine()) != null) {
            if (meterData.read(line)) {
                /* line contains a valid M{...} structure. Values were copied into metarData.
                   Do something with meterData. */
            } else if (meterData.read(line)) {
                /* line contains a valid M{...} structure. Values were copied into metarData.
                   Do something with meterData. */
            }
        }
    } catch (IOException ex) {
        Logger.getLogger(Parser.class.getName()).log(Level.SEVERE, null, ex);
    }

## Message attributes

A `Meter` or `Watcher` TRACE message may contain following attributes. Some attributes are optional and are assigned only if enabled by `SystemConfig` or `Meterconfig` properties.

### Meter exclusive attributes

* `s` - Session ID. *Each JVM instance is assigned a UUID, called session ID. This attribute allows to separate Meter messages produced by different instances or executions of the application.*-
* `c` - Operation classifier. *Groups related operations. It is usually the name of class that contains the operation. This attribute is typically omitted as the logger name is already the class name.*
* `n` - Operation name or identifier. The operation name may be hierarchical when on operation creates sub-operations.
* `#` - Operation counter. *Counts how many times the operation was executed within the SLF4J-TOYS session.*
* `d` - Operation readable description or title. *Informed to Meters `m(...)` methods.*
* `p` - Successful execution path. *Informed to Meters `path(String)` or `ok(String)` method.*
* `r` - Rejection cause. *Informed to Meters `reject(...)` methods.*
* `f` - Failure cause. *Informed to Meters `fail(...)` methods.*
* `t0` - Timestamp when Meter instance was created. *It is the timestamp was scheduled or prepared for execution.*
* `t1` - Timestamp when Meter `start()` method was called. *It is the timestamp when the operation started.*
* `t2` - Timestamp when Meter `ok(...)`, `reject(...)` or `fail(...)` method was called. *It is the timestamp when the operation finished (successfully, by rejection or by failure).*
* `i` - Current iteration count. *Informed to Meters `fail(...)` methods.*
* `ei` - Expected number of iterations. *According to calles of Meters `inc()`, `incBy(long)` and `incTo(long)` methods.*
* `tl` - Acceptable time limit for the operation. *The operation is considered 'slow' if it's execution time is greater than this value.*
* `th` - Thread identification.
* `ctx` - Execution context. *A map of entries with relevant information consumed or produced by the operation. 
Typically, this map contains input parameters and return value, and other relevant intermediary data.*

Attributes `p`, `r` and `f` are mutually exclusive.
Attributes `i` and `ei` are available only on meter instances on operations that count iterations.

### Watcher exclusive attributes

* `s` - Session ID. *Each JVM instance is assigned a UUID, called session ID. This attribute allows to separate Watcher messages produced by different instances or executions of the application.*-
* `#` - Watcher counter. *Counts how many times the watcher reported status.*

### Common system status attributes

* `m` - Memory status. *A tuple of used memory, total memory and runtime memory.*
* `h` - Heap status. *A tuple of used heap, commited heap and maximal heap.*
* `nh` - Non-heap status. *A tuple of used non-heap, commited non-heap and maximal non-heap.*
* `fc` - Pending object finalization count.
* `cl` - Class loader status. *A tuple of total classes, loaded classes and unloaded classes.*
* `ct` - Accumulated compilation time.
* `gc` - Garbage collector status. *A tuple of number of collected objects and total GC execution time.*
* `sl` - System load. *A value from 0.0 (0%) to 1.0 (100%) of total available CPU.* 

These attributes are optional and assigned only if enabled by `SystemConfig` properties.

