This page suggests coding patterns to measure execution time of an operation. The Meter is not intended for micro-benchmarking as it was not designed for accuracy on individual instructions. The Meter should be user to measure execution time of operations like business logic, data base access, remote calls.

### Meter surrounds operation

Create and start the Meter. Run operation. Confirm success with ok(). Recommended when nothing is expected to go wrong, or when you just do not care about Meter reporting failure.

	final Meter m = MeterFactory.getMeter(logger, "example1").start();
	// ...
	// run operation
	// ...
	m.ok();

Log evidences:

 * **Pros:** Minimal coding.
 * **Cons:** No evidence on failure.

### Try-with-resources statement

Meter also implements Closeable for compatibility with the try-with-resources statement. Create and start the Meter within a try statement. Run stuff within the try block. Confirm success with ok(). Recommended when you want to measure execution time and want to know about failures.

	try (Meter m1 = MeterFactory.getMeter(logger, "example1").start()) {
		// ...
		// run stuff
		// ...
		m1.ok();    
	}

Log evidences:

 * If stuff fails, execution will leave the try-with-resources statement without calling ok() and will automatically close the Meter. A "closed" Meter without "ok" is assumed as "failed".
 * **Pros:** Minimal coding. Benefit of Java 7 try-with-resources statement.
 * **Cons:** Failure evidence does not report the exception.
