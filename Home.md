## What is SLF4J-TOYS?

SLF4J-TOYS provides a logger message builder that complements SLF4J.

## What is SLF4J-TOYS good for?

By adopting SLF4J-TOYS and its suggested practices, you get in return:
 * Reduced coding effort with **conventions for consistent logging**. The **Meter** is a log message builder for this purpose.
 * **Clean and organized log files** that allow easy **monitoring** and **failure investigation**.
 * **Parsable messages** that allow automatic investigation like **statistics** and **data mining**.
 * Detailed information about your host environment with **configuration and system reports**. The **Watcher** is in charge of reporting current system resources.

## Typical example

#### Log file

With SLF4J-TOYS, your log file will look like:
```
[main] 25/11/2015 14:35:14 INFO dao.saveUser - OK [Insert]: 0,1s; 1,5MB; login=alice; 
[main] 25/11/2015 14:36:35 INFO dao.saveUser - OK [Update]: 0,1s; 1,5MB; login=bob; 
[main] 25/11/2015 14:37:27 INFO dao.saveUser - REJECT [Concurrent]: 0,1s; 1,5MB; login=bob; 
[main] 25/11/2015 14:38:52 ERROR dao.saveUser - FAIL [OutOfQuota]: 0,1s; 1,5MB
```
Log messages are printed using SLF4J and will follow the message formatting pattern from your logger framework.

A typical SLF4J-TOYS log message contains the logger name which reveals the class and operation (eg **dao.saveUser**).

The result of the operation is given by "OK", "REJECT" or "FAIL":
 * "OK" means that the operation completed successfully. Optionally, the word within braces distinguishes among several possible successful execution. In the example above, the first operation was successful and added a new user to database. The second operation was successful, but updated an existing user.
 * "REJECT" means that the operation was not possible. These are conditions foreseen in your business logic or use case. Optionally, the word within braces informs which condition was not met. In the example above, the record was changed by more than one transaction at the same time and was rolled back. No stacktrace is printed, as the condition is not considered a failure.
 * "FAIL" means that the operation was interrupted by an unexpected exception that should be investigated. The optional word within braces is an alias for the failure's cause. We try to avoid stacktrace when irrelevant. For example, one knows that "file not found" exceptions was thrown by the method that opens a file. But "index out of bound" exceptions require detailed information.

The message is followed by the operation name, execution time and memory usage after execution.
Optionally, the message ends with key/pair tuples that describe input data, parameters, output data and other relevant context information.

#### Java code

With SLF4J-TOYS, your cod will look like:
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
This code produces the messages shown above.

The **Meter** is a builder pattern. The Meter is created with a logger and operation name. Typically, one informs input data using the *ctx(...)* (context) methods. 
The operation is wrapped within a try...catch block.
At any moment, more calls to *ctx(...)* methods are allowed to provide more contextual information about the operation.

Successful operations are signaled with the *ok()* method.
There is a recommended optional parameter if the operation allows more that one valid execution flow. 

Unsuccessful conditions foreseen in your business logic are signaled with the *reject()* method.
There is a recommended optional parameter to inform an identifier of the condition. 

Failures are reported with the *fail()* method.