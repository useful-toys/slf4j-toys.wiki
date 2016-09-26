## Purpose

The **Watcher** periodically writes a log record about memory and cpu consumed by your application. Consider it as _a poor man's_ monitoring tool.

The watcher is very elementary, but answers some fundamental questions:

* Is the JVM running?
* Does JVM have enough memory and cpu power?
* When does the application require more memory ou cpu power?
* When did the JVM run out of memory ou cpu power?

Combined with our Meter, it will also answer: What was the application doing when it run out of memory ou cpu power?

## Example

The Watcher produces short, readable INFO messages with memory and cpu load. Optionally, it produces detailed TRACE message for automatic parsing by another diagnoses or supervision tool.

```
15/12/26 18:40 INFO watcher - Memory: 3,3MB 62,4MB 908,1MB; System load: 100
15/12/26 18:40 TRACE watcher - W{s=...;c=watcher;#=1;t=32614223085474;m=3251616|62390272|908066816;sl=1.0}
15/12/26 18:40 INFO watcher - Memory: 3,3MB 62,4MB 908,1MB; System load: 56
15/12/26 18:40 TRACE watcher - W{s=...;c=watcher;#=2;t=32615222890857;m=3251616|62390272|908066816;sl=0.5648}
```

## How it differs from ...

* **Java Management Extensions** (JMX) would be the ideal architectural solution for Java application monitoring. A proper setup of JMX requires requires considerable effort and knowledge. Our watcher just works out of the box on any JVM.

* **JConsole** or **Yourkit** would be ideal tool when reproducing issues for further investigation. They are not suitable for continuous monitoring. Our watcher just works all time with imperceptible interference. You just need to parse the log file once trouble happens. You may consider Watchers output to guide where to investigate with JConsole or Yourkit.

## Usage pattern: elementary setup

The default setup uses a single ExecutorService to run our watcher periodically on a dedicated thread. It works even on application servers, though not considered ideal.

	// on application start
	WatcherSingleton.startDefaultWatcherExecutor();
	...
	// on application end
	WatcherSingleton.stopDefaultWatcherExecutor();

An alternative setup uses Timer to run our watcher periodically on a dedicated thread. It works even on application servers, though not considered ideal.

	// on application start
	WatcherSingleton.stopDefaultWatcherTimer();
	...
	// on application end
	WatcherSingleton.stopDefaultWatcherTimer();

See [[Configuration]] for further explanation.

## Usage pattern: manual setup

Use your platform native timer service to call `Session.DEFAULT_WATCHER.logCurrentStatus();`.

### Usage pattern: servlet setup

Map `WatcherServlet` to an URL or your convention. Then, have another system call this URL periodically. For example, setup `cron` to call the URL periodically. Take care to map the servlet to a local and internal URL to avoid outsiders from messing with your log.

On clustered servers, you must care to call the URL on each instance.

## Configuration

Relevant attributes that customize Watches behavior:

* `slf4jtoys.watcher.name` Logger name where Watcher log messages are written to.
* `slf4jtoys.watcher.delay` Time to wait before reporting the first watcher status.
* `slf4jtoys.watcher.period` Time period to wait before reporting further watcher status.
* `slf4jtoys.usePlatformManagedBean`. If set to true, try to report cpu load.