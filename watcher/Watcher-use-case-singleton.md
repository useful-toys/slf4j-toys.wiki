# Watcher use case 1: `WatcherSingleton`: The Quick and Simple Approach

For simple, standalone applications, the `WatcherSingleton` is the most convenient method. It manages a shared,
scheduled `Watcher` instance with minimal setup.

The singleton provides two mechanisms for scheduling:

* **Executor-based (Recommended)**: Uses a `java.util.concurrent.ScheduledExecutorService`. This is the modern and
  preferred approach due to better error handling and thread management.
* **Timer-based**: Uses the legacy `java.util.Timer`.

**Using the Executor (Recommended):**

```java
import org.usefultoys.slf4j.watcher.WatcherSingleton;

// At application startup
WatcherSingleton.startDefaultWatcherExecutor();

// At application shutdown
WatcherSingleton.

stopDefaultWatcherExecutor();
```

**Using the Timer (Legacy):**

```java
import org.usefultoys.slf4j.watcher.WatcherSingleton;

// At application startup
WatcherSingleton.startDefaultWatcherTimer();

// At application shutdown
WatcherSingleton.

stopDefaultWatcherTimer();
```

> **Note**: While `WatcherSingleton` is excellent for simple cases, it is **not recommended for container-managed
> environments** like Java EE or Spring. In those cases, it's better to let the container manage the lifecycle of
> scheduled tasks.