# Use Case: Built-in Controllers for Simple Applications

For simple, standalone applications, `slf4j-toys` provides two instance-based controllers that manage a scheduled `Watcher` with minimal setup:

* **`WatcherExecutorController` (Recommended)**: Uses a `java.util.concurrent.ScheduledExecutorService`. This is the modern and preferred approach due to better error handling and thread management.
* **`WatcherTimerController`**: Uses the legacy `java.util.Timer`.

Both controllers own a dedicated `Watcher` instance, read `WatcherConfig` defaults when created, and use daemon threads so they do not block JVM shutdown.

> **Legacy `WatcherSingleton`**: The static push methods `WatcherSingleton.startDefaultWatcherExecutor()` and `WatcherSingleton.startDefaultWatcherTimer()` were removed. `WatcherSingleton` is now `@Deprecated` and only provides the default `Watcher` instance for the servlet pull path.

## Using the Executor Controller (Recommended)

```java
import org.usefultoys.slf4j.watcher.WatcherExecutorController;

// At application startup
WatcherExecutorController controller = WatcherExecutorController.create();
controller.start();

// At application shutdown
controller.stop();
```

With try-with-resources:

```java
try (WatcherExecutorController controller = WatcherExecutorController.create()) {
    controller.start();
    // runs until the application shuts down or the controller leaves scope
}
```

## Using the Timer Controller

```java
import org.usefultoys.slf4j.watcher.WatcherTimerController;

// At application startup
WatcherTimerController controller = WatcherTimerController.create();
controller.start();

// At application shutdown
controller.stop();
```

## Customization

You can override the watcher name and schedule using the `create()` factory methods:

```java
// Default name and schedule from WatcherConfig
WatcherExecutorController controller = WatcherExecutorController.create();
controller.start();

// Custom name, default schedule
WatcherExecutorController controller2 = WatcherExecutorController.create("ops");
controller2.start();

// Custom name and schedule (delay and period in milliseconds)
WatcherExecutorController controller3 = WatcherExecutorController.create("myapp", 5000, 30000);
controller3.start();
```

> **Note**: The built-in controllers are excellent for simple cases. For container-managed environments like Java EE or Spring, it's better to let the container manage the lifecycle of scheduled tasks.
