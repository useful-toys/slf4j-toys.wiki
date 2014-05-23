The **Watcher** periodically writes a log record about the most important system resources consumed by your application. Consider it as _a poor man's_ monitoring tool. Experts could configure Java Management Extensions (JMX) to provide system resource statistics. Or profile the application with JConsole, Yourkit or similar profissional tools. However, the Watcher's simplicity is also its strength.

Advantages are:
* **Simplicity**. Elementary Java knowledge is enough. Spare yourself from learning complex architectural solutions like JMX or getting acquainted to profiling tools like JConsole or Yourkit.
* **Out of the box**. The Watcher just works. The configuration of JMX requires considerable knowledge, effort and time. Profilers demand careful preparation of a debugging environment.* .
* **Works everywhere**. 
* **Minimal impact**. The Watcher merely logs pure . Meanwhile, profilers cause a lot of interference. They slow down the application and they alter the execution environment. 

Not a solution critical enterprise application.

The Watcher was not designed 

## Examples:

##Java SE application:
The ProfilingSession provides methods to an easy default built-in Watcher, which is run by an Executor created by the ProfilingSession itself.

Starting the Watcher:
ProfilingSession.startExecutor();
ProfilingSession.startWatcher();

Stopping the Watcher:
ProfilingSession.stopWatcher();
ProfilingSession.stopExecutor();

Following properties affect the behavior of the default built-in watcher:
* `watcher.name` Logger name where log records are written to. Default: 'watcher'
* `watcher.initialDelay` Number of seconds to wait before first measurements. Default: 15.
* `watcher.period` Number of seconds between two consecutive measurements. Default: 15.
