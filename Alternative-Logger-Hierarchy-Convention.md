# An Alternative Convention for Logger Naming

The `org.usefultoys.slf4j.LoggerFactory` is a utility class in `slf4j-toys` that serves as an enhanced alternative to the standard `org.slf4j.LoggerFactory`. It provides convenient methods for three primary purposes:

1.  Creating loggers with a consistent, hierarchical naming structure.
2.  Supporting an alternative logger naming and hierarchy convention.
3.  Generating large, structured log messages by adapting Java `OutputStream` and `PrintStream` objects to the SLF4J framework.

This allows for more organized logger management and better integration with libraries that write to streams.

## An Alternative Convention for Logger Naming

While the standard Java ecosystem practice is to name loggers using the fully qualified class name (e.g., `com.mycompany.service.UserService`), we propose a different approach that favors clarity, brevity, and an explicitly declared structure. This approach aligns with the **semantic logging** principles of `slf4j-toys`.

This convention is built on a few core principles:

*   **Use Short, Meaningful Names:** Instead of long, auto-generated class names, use concise names that clearly represent a domain, module, or component (e.g., `app`, `app.service`, `app.database`). This simplifies reading and configuring log files.

*   **Build a Conceptual Hierarchy:** The logger hierarchy should reflect the application's conceptual domains, not its physical package structure. For example, a logger might be named `app.security.authentication`, even if the related classes are in different packages.

*   **Declare an Explicit Hierarchy:** Instead of having logger names scattered implicitly throughout the codebase, we advocate for explicitly declaring them. This starts with a single root logger for the application, from which all other loggers are derived as `public static final` constants.

This approach creates a logging structure that is lean, clear, predictable, and, most importantly, explicitly declared. It treats loggers as a public contract, making the entire logging schema of the application discoverable and manageable.

**Example:**

First, define a root logger for the entire application, perhaps in a central constants class.

```java
// In a central place, like a constants or configuration class
public final class AppLoggers {
    // 1. Define the application's root logger with a short name.
    public static final Logger ROOT = LoggerFactory.getLogger("my-app");
}
```

Then, for specific modules or components, create child loggers derived from the root or other parent loggers. Declaring them as `public` establishes a clear contract for log consumers and configuration.

```java
// In the user service module
public class UserService {
    // 2. Derive a module-specific logger from the root.
    // The resulting name will be "my-app.service"
    public static final Logger logger = LoggerFactory.getLogger(AppLoggers.ROOT, "service");

    public void someMethod() {
        logger.info("Executing a method in the user service.");
        // You can now configure logging for "my-app" or "my-app.service"
    }
    // For more details on hierarchical logger creation, refer to the LoggerFactory Usage documentation.
}
```

By adopting this convention, the entire logger hierarchy is discoverable and manageable from a central point, providing a clear map of the application's logging structure. While this differs from the common Java pattern, the gains in maintainability and clarity are significant.

## Hierarchical Logger Creation Use Cases

The `LoggerFactory` provides several overloaded `getLogger()` methods to simplify the creation of structured logger names, whether you follow the proposed convention or the standard one.

### Use Case 1: Standard Logger Creation

This is the most common way to get a logger, named after the fully qualified class name or an arbitrary name.

**Example:**
```java
import org.usefultoys.slf4j.LoggerFactory;
import org.slf4j.Logger;

public class UserService {
    // Logger will be named "com.mycompany.service.UserService"
    private static final Logger logger = LoggerFactory.getLogger(UserService.class);

    // As an alternative, you can also use a custom shorter name:
    private static final Logger logger2 = LoggerFactory.getLogger("service.UserService");

    public void someMethod() {
        logger.info("Executing someMethod in UserService.");
    }
}
```

### Use Case 2: Creating a Child Logger from a Class

Sometimes, you want to create a "child" logger nested under a class logger to control the logging for a specific feature more granularly.

**Example:**
Imagine you want to trace database operations within `UserService` separately.

```java
import org.usefultoys.slf4j.LoggerFactory;
import org.slf4j.Logger;

public class UserService {
    private static final Logger logger = LoggerFactory.getLogger(UserService.class);

    // Logger will be named "com.mycompany.service.UserService.database"
    private static final Logger dbLogger = LoggerFactory.getLogger(UserService.class, "database");

    public void saveUser(User user) {
        logger.info("Attempting to save user: {}", user.getName());
        dbLogger.trace("Executing INSERT statement for user.");
        // ... database logic ...
    }
}
```
This allows you to, for instance, enable `TRACE` level only for `com.mycompany.service.UserService.database` without flooding the logs with traces from the rest of `UserService`.

### Use Case 3: Creating a Child Logger from a Parent Logger Instance

This is similar to the previous use case but works with a `Logger` instance directly. This method is central to implementing the **Alternative Convention** mentioned earlier, but it is also useful in any scenario where you need to derive a logger from a parent instance.

**Example:**
```java
public class DatabaseHelper {
    public void performQuery(Logger parentLogger, String query) {
        // If parentLogger is "com.mycompany.service.UserService",
        // this logger will be "com.mycompany.service.UserService.queries"
        Logger queryLogger = LoggerFactory.getLogger(parentLogger, "queries");
        queryLogger.trace("Executing query: {}", query);
        // ...
    }
}
```
