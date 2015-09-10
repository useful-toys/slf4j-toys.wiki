This page suggests coding patterns to report failure of an operation. We consider failure as a condition that does not belong to your business logic, like an interrupted connection, data base inconsistency or even bugs (eg. NullPointerException).

### Report failure without exception

Create and start the Meter within a try statement. Run stuff within the try block. Confirm success with ok(). Recommended when you do not care about the reason.

        try (Meter m = MeterFactory.getMeter(logger, "operation").start()) {
            // ...
            // Run stuff...
            // ...
            m.ok();
        } 

### Report failure with exception

Create and start the Meter. Run some operation within a try-catch block. Confirm success with ok() or ok(PathIdentifier). Catch exceptions and report them with fail(Exception). Optionally, re-throw the exception.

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