## What is SLF4J-TOYS?

SLF4J-TOYS is collection of useful practices that complement SLF4J.
These practices are supported by some classes provided by this java library.

## What is SLF4J-TOYS good for?

By adopting SLF4J-TOYS and its practices, you get in return:
 * Ease monitoring and failure investigation with **clean and organized log files**.
 * Enable later automatic investigation, like statistics and data mining, with parsable messages.
 * Reduce coding effort with **conventions for consistent logging**. The **Meter** is a log message builder for this purpose.
 * Get detailed information about your host environment with **configuration and system reports**. The **Watcher** is in charge of reporting system resources and current configuration.

## Typical example

#### Log file

With SLF4J-TOYS, your log file will look like:
```
[main] 25/11/2015 14:35:14 INFO dao - OK [Insert]: dao/saveUser; 0,1s; 1,5MB; login=alice; 
[main] 25/11/2015 14:36:35 INFO dao - OK [Update]: dao/saveUser; 0,1s; 1,5MB; login=bob; 
[main] 25/11/2015 14:37:27 INFO dao - REJECT [Concurrent]: dao/saveUser; 0,1s; 1,5MB; login=bob; 
[main] 25/11/2015 14:38:52 INFO dao - FAIL [OutOfQuota]: dao/saveUser; 0,1s; 1,5MB
```
Log messages are printed using SLF4J and will follow the message pattern from your logger framework. 

Each message starts with "OK", "REJECT" or "FAIL", which means three possible outcomes of your operation:
 * "OK" means that the operation completed successfully. Optionally, the word within braces informs which execution path. In the example above, the first operation executed and insert and added a new user to database. The second operation executed and update over an existing user.
 * "REJECT" means that the operation was not possible. These are conditions foreseen in your business logic or use case. Optionally, the word within braces informs which condition was not met. In the example above, the record was changed by more than one transaction at the same time and was rolled back. No stacktrace is printed, as the condition is not considered a failure.
 * "FAIL" means that the operation was interrupted by an unexpected exception that should be investigated. The optional word within braces is an alias for the failure's cause. We try to avoid stacktrace when irrelevant. For example, one knows that "file not found" exceptions was thrown by the method that opens a file. But "index out of bound" exceptions require detailed information.

The message is followed by the operation name, execution time and memory usage after execution.
Optionally, the message ends with key/pair tuples that describe input data, parameters, output data and other relevant context information.

#### Java code

A typical java code that adheres to SLF4J-TOYS practices looks like:
```
final Meter m = MeterFactory.getMeter(LOGGER, "saveUser")
   .ctx("login", input.getUser().getLogin())
   .start();
try {
    // Check if record exists in database   
    boolean exist = ...;
    if (exist) {
        // Insert record into database
        m2.ok("Insert");
    } else {
        // Update record in database
        m2.ctx("id", userEntity.getId());
        ...
        m2.ok("Update");
    }
} catch (OutOfQuotaException e) {
    m2.reject(e);
} catch (SQLException e) {
    m2.fail(e);
    throw new IllegalStateException(e);
}
```
The **Meter** is a builder pattern. The Meter is created with a logger and operation name. Typically, one informs input data using the *ctx(...)* (context) methods. The operation is wrapped within a try...catch block, to distinguish success from failure. At any moment, more calls to *ctx(...)* methods are allowed to provide more information about the operation.

Successful operations are signaled with the *ok()* method. There is a recommended optional parameter if the operation allows more that one valid execution flow. 

Unsuccessful conditions foreseen in your business logic are signaled with the *reject()* method. There is a recommended optional parameter to inform an identifier of the condition. 

Failures are reported with the *fail()* method.