### Purpose

The **Watcher** periodically writes a log record about memory and cpu consumed by your application. Consider it as _a poor man's_ monitoring tool.

It allows you to answer most fundamental questions:
* Is the JVM running?
* Does JVM have enough memory and cpu power?
* When does the application require more memory ou cpu power?
* When did the JVM run out of memory ou cpu power?
Combined with our Meter, it will also answer: What was the application doing when it run out of memory ou cpu power?

Our watcher is very elementary. It was not designed to supervise critical applications.

### Example:

The Watcher will produce short, readable INFO messages with memory and cpu load. And detailed TRACE message for automatic parsing.

```
15/12/26 18:40 INFO watcher - Memory: 3,3MB 62,4MB 908,1MB; System load: 100
15/12/26 18:40 TRACE watcher - W{s=...;c=watcher;#=1;t=32614223085474;m=3251616|62390272|908066816;sl=1.0}
15/12/26 18:40 INFO watcher - Memory: 3,3MB 62,4MB 908,1MB; System load: 56
15/12/26 18:40 TRACE watcher - W{s=...;c=watcher;#=2;t=32615222890857;m=3251616|62390272|908066816;sl=0.5648}
```

### How it is different from ...

* **Java Management Extensions** (JMX) would be the ideal architectural solution for Java application monitoring. A proper setup requires requires considerable effort and knowledge. Our watcher just works out of the box on any JVM.

* **JConsole**, **Yourkit** would be ideal tool when reproducing issues for further investigation. They are not suitable for continuous monitoring. Our watcher just works all time with imperceptible interference, you just need to parse the log file once trouble happens.

### Usage pattern: elementary setup

The default setup uses a single thread ExecutorService to run our watcher periodically on a dedicated thread. It works even on application servers, though may software architects might not consider this ideal.

	// on application start
	Session.startDefaultWatcher();
	...
	// on application end
	Session.stopDefaultWatcher();

Following properties affect the behavior of the default built-in watcher:
* `slf4jtoys.watcher.name` Logger name where log records are written to. Default: 'watcher'
* `slf4jtoys.watcher.delay` Time to wait before first measurement. Value in milliseconds, unless followed by time unit (s for seconds, m for minutes and h for hours). Examples: 500ms, 10s, 2m, 1h. Default: 1m.
* `slf4jtoys.watcher.period` Time between two consecutive measurements. Value in milliseconds, unless followed by time unit. Default: 10m.
* `slf4jtoys.usePlatformManagedBean`. If set to true, try to report cpu load. This might not be available on all JVM. For example, Watcher fails to report CPU load on Google AppEngine.

### Usage pattern: manual time setup

Use your platform native timer service to call `Session.DEFAULT_WATCHER.logCurrentStatus();`.

### Usage pattern: custom setup

Create your own instance of Watcher 