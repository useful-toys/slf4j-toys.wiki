# Use Case: Integration with Spring Boot

In a Spring Boot application, the recommended approach is to use the built-in scheduling capabilities. Define a
`@Component` and use the `@Scheduled` annotation on a method that runs the `Watcher`.

First, enable scheduling in your main application class:

```java
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.scheduling.annotation.EnableScheduling;

@SpringBootApplication
@EnableScheduling
public class MyApplication {
    public static void main(String[] args) {
        SpringApplication.run(MyApplication.class, args);
    }
}
```

Then, create the scheduled component:

```java
import org.springframework.stereotype.Component;
import org.springframework.scheduling.annotation.Scheduled;
import org.usefultoys.slf4j.watcher.Watcher;

@Component
public class AppHealthMonitor {

    private final Watcher watcher = new Watcher("app-health");

    @Scheduled(fixedRateString = "${monitoring.health.check.rate:600000}") // 10 minutes default
    public void runHealthCheck() {
        watcher.run();
    }
}
```

You can make the rate configurable in your `application.properties` file:

```properties
# Rate in milliseconds for the health check
monitoring.health.check.rate=300000 # 5 minutes
```
