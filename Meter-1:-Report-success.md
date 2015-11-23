This page suggests Meter logging patterns to report success and execution time a piece of code. 

### Usage pattern

Create and start the Meter. Run operation. Confirm success with `ok()`. Recommended when no failure is expected or you do not care about failure.

	final Meter m = MeterFactory.getMeter(logger, "example1").start();
	// ...
	// run operation
	// ...
	m.ok();

Log message example:

	[main] DEBUG example - Started: example/operation; 19,3ms; 1,3MB
	[main] INFO example - OK: example/operation; 1,1s; 1,5MB

### Try-with-resources statement

Meter implements Closeable for convenience with the try-with-resources statement. Create and start the Meter within a try statement. Run stuff within the try block. Confirm success with ok(). Recommended when no failure is expected or you do not care about the cause.

	try (Meter m1 = MeterFactory.getMeter(logger, "example2").start()) {
		// ...
		// run stuff
		// ...
		m1.ok();    
	}

The Meter is not intended for micro-benchmarking as it was not designed for accuracy on individual instructions. The Meter should be used to measure execution time of operations like business logic, data base access, remote calls.
