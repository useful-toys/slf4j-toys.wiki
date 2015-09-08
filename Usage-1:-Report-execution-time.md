This page suggests coding patterns to measure execution time of an operation. The Meter is not intended for micro-benchmarking as it was not designed for accuracy on individual instructions. The Meter should be used to measure execution time of operations like business logic, data base access, remote calls.

For simplicity, the examples do not handle reporting failure.

### Meter surrounds operation

Create and start the Meter. Run operation. Confirm success with ok(). Recommended when nothing is expected to go wrong, or when you just do not care about Meter reporting failure.

	final Meter m = MeterFactory.getMeter(logger, "example1").start();
	// ...
	// run operation
	// ...
	m.ok();

**Pros:** Minimal coding. **Cons:** No evidence on failure.

**Log examples of success:**

	[main] DEBUG example - Started: example/operation; 19,3ms; 1,3MB
	[main] TRACE example - M{s=0cd507d42711409797062fec25af4003;c=example;n=operation;p=1;...}
	[main] INFO example - OK: example/operation; 1,1s; 1,5MB
	[main] TRACE example - M{s=0cd507d42711409797062fec25af4003;c=example;n=operation;p=1;r=OK;...}

**Log examples of failue:** Eventually, the Meter will report itself as "lost".

	[main] DEBUG example - Started: example/operation; 24,9us; 4,3MB
	[main] TRACE example - M{s=efa07b968c434f81979b90f7c264a4e6;c=example;n=operation;p=2;...}
	...
	[Finalizer] ERROR example - Meter finalized but not refused nor confirmed. id=example/operation/2
	org.usefultoys.slf4j.meter.Meter$IllegalMeterUsage: Illegal Meter usage.

### Try-with-resources statement

Meter also implements Closeable for compatibility with the try-with-resources statement. Create and start the Meter within a try statement. Run stuff within the try block. Confirm success with ok(). Recommended when you want to measure execution time and want to know about failures.

	try (Meter m1 = MeterFactory.getMeter(logger, "example2").start()) {
		// ...
		// run stuff
		// ...
		m1.ok();    
	}

If stuff fails, execution will leave the try-with-resources statement without calling ok() and will automatically close the Meter. A "closed" Meter without "ok" is assumed as "failed".

**Pros:** Minimal coding. Benefit of Java 7 try-with-resources statement. **Cons:** Failure evidence does not report the exception.

**Log examples of success:**

	[main] DEBUG example - Started: example/operation; 27,5us; 584,7kB
	[main] TRACE example - M{s=46496522443848e9964d23bc5aaf8422;c=example;n=operation;...}
	[main] INFO example - OK: example/operation; 1007,6ms; 768,3kB
	[main] TRACE example - M{s=46496522443848e9964d23bc5aaf8422;c=example;n=operation;p=3;r=OK;...}

**Log examples of failure:**

	[main] DEBUG example - Started: example/operation; 28,1us; 769,7kB
	[main] TRACE example - M{s=0f1963c491ae4aaaab9cd624ae5ff03a;c=example;n=operation;p=4;...}
	[main] ERROR example - FAIL [org.usefultoys.slf4j.meter.Meter$MeterClosedWithFailure]: example/operation; 504,6ms; 769,7kB
		org.usefultoys.slf4j.meter.Meter$MeterClosedWithFailure
		at org.usefultoys.slf4j.examples.MeasureExecutionTime.example4(MeasureExecutionTime.java:81)
		at org.usefultoys.slf4j.examples.MeasureExecutionTime.main(MeasureExecutionTime.java:46)
	[main] TRACE example - M{s=0f1963c491ae4aaaab9cd624ae5ff03a;c=example;n=operation;p=4;r=FAIL;...}


