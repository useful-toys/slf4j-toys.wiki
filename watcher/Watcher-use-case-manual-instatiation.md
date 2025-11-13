# Watcher use case 2: Manual Instantiation

For full control, you can instantiate and manage the `Watcher` yourself. This is the foundation for framework
integration.

```java
// Create a Watcher that logs to the "myApp.health" logger
Watcher myWatcher = new Watcher("myApp.health");

// Run it once manually
myWatcher.run();
```

