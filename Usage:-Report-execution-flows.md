Essentially, Meter is better described as a coding pattern than a logger framework. This page describes coding patterns that report which flow was executed. This patters might be combined with error handling patterns.

### Just measure execution time

It evidences execution and timing of relevant code. There is only one execution flow and failures are not expected.

Create and start the Meter. Run stuff. Confirm success with ok().

	final Meter m1 = MeterFactory.getMeter(logger, "example1").start();
	// ...
	// run stuff
	// ...
	m1.ok();	

* **Pros:** Minimal coding.
* **Cons:** On failure (bug or unforeseen condition), no evidence is produced.

### Measure execution time and report alternative flows

It evidences the execution and timing. There is more that one execution flow, but failures are not expected.

Create and start the Meter. Run some stuff or other, depending on some condition. Confirm success for each possible flow with ok(FlowIdentifier), or with ok() for the default flow.

	final Meter m2 = MeterFactory.getMeter(logger, "example2").start();
	// ...
	if (condition for case A) {
		// run some stuff
		m2.ok("CaseA");
	} else if (condition for case B) {
		// run other stuff
		m2.ok("CaseB");
	} else {
		// run default stuff
		m2.ok();
	}

 * **Pros:** Little coding. Reports which flow was executed.
 * **Cons:** On failure (bug or unforeseen condition), no evidence is produced.
