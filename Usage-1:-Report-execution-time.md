This page suggests coding patterns to measure execution time of a piece of code.

The Meter is not intended for micro-benchmarking as it was not designed for accuracy on individual instructions. The Meter should be used to measure execution time of operations like business logic, data base access, remote calls.

For simplicity, following examples do handle exceptions.

### Meter surrounds operation

Create and start the Meter. Run operation. Confirm success with ok(). Recommended when nothing is expected to go wrong or when you do not care about Meter reporting failure.

	final Meter m = MeterFactory.getMeter(logger, "example1").start();
	// ...
	// run operation
	// ...
	m.ok();

**Log message example:**

	[main] DEBUG example - Started: example/operation; 19,3ms; 1,3MB
	[main] TRACE example - M{s=0cd50...;c=example;n=operation;p=1;...}
	[main] INFO example - OK: example/operation; 1,1s; 1,5MB
	[main] TRACE example - M{s=0cd50...;c=example;n=operation;p=1;r=OK;...}

### Try-with-resources statement

Meter also implements Closeable for compatibility with the try-with-resources statement. Create and start the Meter within a try statement. Run stuff within the try block. Confirm success with ok(). Recommended when you want to measure execution time and want to know about failures.

	try (Meter m1 = MeterFactory.getMeter(logger, "example2").start()) {
		// ...
		// run stuff
		// ...
		m1.ok();    
	}


