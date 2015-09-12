This page suggests coding patterns to report unexpected exceptions and failures of a piece of code. 

We consider failure as a condition that does not belong to your business logic, like an interrupted connection, data inconsistency or even bugs (eg. NullPointerException).

### Try-with-resources statement

Meter implements Closeable for convenience with the try-with-resources statement. Create and start the Meter within a try statement. Run stuff within the try block. Confirm success with ok(). Recommended when do not care about the reason.

        try (Meter m = MeterFactory.getMeter(logger, "operation").start()) {
            // ...
            // Run stuff...
            // ...
            m.ok();
        } 

**Log message example on success:**

	[main] DEBUG example - Started: example/operation; 19,3ms; 1,3MB
	[main] TRACE example - M{s=0cd50...;c=example;n=operation;p=1;...}
	[main] INFO example - OK: example/operation; 1,1s; 1,5MB
	[main] TRACE example - M{s=0cd50...;c=example;n=operation;p=1;r=OK;...}

If stuff fails, execution will leave the try-with-resources statement without calling ok() and will automatically close the Meter. A "closed" Meter without "ok" is assumed as "failed".

**Log messages on failure:** If an exception is thrown, ok() is not called and the meter get "lost".

	[main] DEBUG example - Started: example/operation; 28,1us; 769,7kB
	[main] TRACE example - M{s=0f1963...;c=example;n=operation;p=4;...}
	[main] ERROR example - FAIL [try-with-resources]: example/operation; 504,6ms; 769,7kB
		org.usefultoys.slf4j.meter.Meter$TryWithResourcesFailed
		at org.usefultoys.slf4j.examples.MeasureExecutionTime.example4(MeasureExecutionTime.java:81)
		at org.usefultoys.slf4j.examples.MeasureExecutionTime.main(MeasureExecutionTime.java:46)
	[main] TRACE example - M{s=0f1963...;c=example;n=operation;p=4;r=FAIL;...}

### Try-catch statement

Create and start the Meter within a try statement. Run stuff within the try block. Stop the Meter with ok(), ok(PathIdentifier) or reject(PathIdentifier). Catch exceptions and report them with fail(Exception). Optionally, re-throw the exception.

        final Meter m = MeterFactory.getMeter(logger, "operation").start();
        try {
            // ...
            // Run stuff...
            // ...
            m.ok();
        } catch (RuntimeException e) {
            m.fail(e);
            throw e;
        }