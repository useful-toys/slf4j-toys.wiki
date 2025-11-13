# Use Case: Integration with Java EE / Jakarta EE

In enterprise and microservice environments, task scheduling should be handled by the framework to ensure proper
lifecycle management, thread pooling, and context propagation.

In a Java EE or Jakarta EE environment (like WildFly, Open Liberty, or Payara), the best practice is to use an EJB
Timer. Create a startup singleton bean that injects and runs the `Watcher` on a schedule.

```java
import javax.ejb.Singleton;
import javax.ejb.Startup;
import javax.ejb.Schedule;
import javax.annotation.PostConstruct;

import org.usefultoys.slf4j.watcher.Watcher;

@Singleton
@Startup
public class AppHealthMonitor {

    private Watcher watcher;

    @PostConstruct
    public void init() {
        // Instantiate the watcher, optionally configure it via system properties
        this.watcher = new Watcher("app-health");
    }

    @Schedule(hour = "*", minute = "*/10", second = "0", persistent = false)
    public void runHealthCheck() {
        // Let the container execute the task
        watcher.run();
    }
}
```
