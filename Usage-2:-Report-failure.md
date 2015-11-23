This page suggests **Meter** logging patterns to report unexpected exceptions and failures of a piece of code. 

### Failure

We consider failure as a condition that does not belong to your business logic, like an interrupted connection, data inconsistency or even bugs (eg. `NullPointerException` or `IndexOutOfBoundsException`).

### Usage pattern: try-with-resources statement

Meter implements Closeable for convenience with the try-with-resources statement. Create and start the Meter within a try statement. Run stuff within the try block. Stop the Meter with ok(). Recommended when you do not care about reporting details about the failure cause.

        try (Meter m = MeterFactory.getMeter(logger, "operation").start()) {
            // ...
            // Run stuff...
            // ...
            m.ok();
        } 

Log message example on success:

	[main] DEBUG example - Started: example/operation; 19,3ms; 1,3MB
	[main] INFO example - OK: example/operation; 1,1s; 1,5MB

If 'stuff' fails, execution will leave the try-with-resources statement without calling ok() and will automatically close the Meter. A "closed" Meter without "ok" is assumed as "failed" with a reason denoted by "try-with-resources".

	[main] DEBUG example - Started: example/operation; 28,1us; 769,7kB
	[main] ERROR example - FAIL [try-with-resources]: example/operation; 504,6ms; 769,7kB
		org.usefultoys.slf4j.meter.Meter$TryWithResourcesFailed
		at org.usefultoys.slf4j.examples.MeasureExecutionTime.example4(MeasureExecutionTime.java:81)
		at org.usefultoys.slf4j.examples.MeasureExecutionTime.main(MeasureExecutionTime.java:46)

### Usage pattern: try-catch statement

Create and start the Meter before a try statement. Run stuff within the try block. On success, call `ok()`, `ok(PathIdentifier)` or `reject(PathIdentifier)`. Catch exceptions and report them with `fail(Exception)` or `fail(FailureIdentifier)`. Optionally, re-throw the exception.

        final Meter m = MeterFactory.getMeter(logger, "operation").start();
        try {
            // ...
            // Run stuff...
            // ...
            m.ok();
        } catch (FileNotFoundException e) {
            m.fail("file-not-found");
            throw e;
        } catch (RuntimeException e) {
            m.fail(e);
            throw e;
        }

### Readability advices

If you know that the stacktrace for certain exception will not useful, prefer `fail(FailureIdentifier)` over `fail(exception)`. Unnecessary stacktraces reduce readability. For example, FileNotFoundException will be thrown always by the same line when opening a stream, the stacktrace has no relevant information.

For readability, PathIdentifier and RejectionIdentifier should be short strings. Hifens are more readable that camel-case: prefer "over-quota" than "overQuota".

You may prefer declaring PathIdentifier and RejectionIdentifier as enums or strings constants instead of inline, hard-coded strings.