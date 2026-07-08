# Use Case: `WatcherExecutorController` / `WatcherTimerController` for Simple Applications

For simple, standalone applications, `WatcherExecutorController` and `WatcherTimerController` are the most
convenient way to run a `Watcher` periodically. Each controller owns its own `Watcher` instance and manages its
scheduling.

Two implementations are available:

* **`WatcherExecutorController` (Recommended)**: Uses a `java.util.concurrent.ScheduledExecutorService`. This is the
  modern and preferred approach due to better error handling and thread management.
* **`WatcherTimerController` (Legacy)**: Uses the legacy `java.util.Timer`.

Both controllers create their underlying thread as a **daemon**, so they will not block JVM shutdown, and both
implement `AutoCloseable`. `start()`/`stop()` (and `close()`) are idempotent and may be called multiple times.

**Using the Executor (Recommended):**

```java
import org.usefultoys.slf4j.watcher.WatcherExecutorController;

// At application startup — reads name, delay and period from WatcherConfig
WatcherExecutorController controller = WatcherExecutorController.create();
controller.start();

// At application shutdown
controller.stop();
```

**Using the Timer (Legacy):**

```java
import org.usefultoys.slf4j.watcher.WatcherTimerController;

// At application startup — reads name, delay and period from WatcherConfig
WatcherTimerController controller = WatcherTimerController.create();
controller.start();

// At application shutdown
controller.stop();
```

Both `create()` factory methods have overloads to customize the watcher name, and the initial delay/period,
without relying on `WatcherConfig`:

```java
WatcherExecutorController.create("app-health");
WatcherExecutorController.create("app-health", 30_000L, 300_000L); // 30s delay, 5min period
```

Since a controller owns its `Watcher` instance and its scheduling thread, using try-with-resources is also a
convenient way to tie the controller's lifecycle to a scope:

```java
try (WatcherExecutorController controller = WatcherExecutorController.create()) {
    controller.start();
    // ... application runs ...
} // controller.close() stops the scheduler
```

> **Note**: These controllers are excellent for simple cases. For container-managed environments like Java EE or
> Spring, it's better to let the container manage the lifecycle of scheduled tasks — see the Java EE and Spring Boot
> use cases.
>
> **Per-instance position sequence**: each controller owns its own `Watcher` instance and therefore its own internal
> `position`/`count` sequence. Two controllers (or a controller and a servlet) that use the same watcher name will write
> interleaved sequences to the same logger. Use a unique name per instance when consumers need a single ordered sequence.

> **Migrating from `WatcherSingleton`**: `WatcherSingleton.startDefaultWatcherExecutor()` /
> `startDefaultWatcherTimer()` (and their `stop*` counterparts) have been removed. Replace them with
> `WatcherExecutorController.create().start()` / `WatcherTimerController.create().start()` as shown above.
