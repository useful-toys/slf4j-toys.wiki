Essentially, Meter is better described as a coding pattern than a logger framework. This page describes coding patterns that report which flow was executed. This patters might be combined with error handling patterns.

### Just report execution

It evidences execution and timing of relevant code. There is only one execution flow and failures are not expected in this example.

Create and start the Meter. Run stuff. Confirm success with ok().

	final Meter m1 = MeterFactory.getMeter(logger, "example1").start();
	// ...
	// run stuff
	// ...
	m1.ok();	

* **Pros:** Minimal coding.
* **Cons:** On failure (bug or unforeseen condition), no evidence is produced.
* **Example:** Report the execution of a lengthy calculation .

### Report alternative flows

It evidences the execution and timing. There is more that one execution flow, but failures are not expected in this example.

Create and start the Meter. Run some stuff or other, depending on some condition. Confirm success for each possible flow with ok(FlowIdentifier), or with ok() for the default flow.

**Example:** Database operation with two flows: insert if data does not exist or update if data exists.

	final Meter m2 = MeterFactory.getMeter(logger, "example2").start();
	// Check if user exists in database
	if (user does not exist) {
		// Insert user into database
		m2.ok("InsertUser");
	} else {
		// Update user in database
		m2.ok("UpdateUser");
	}

 * **Pros:** Little coding. Reports which flow was executed.
 * **Cons:** On failure (bug or unforeseen condition), no evidence is produced.

### Report rejected execution

It evidences the execution and timing. There are conditions that do not allow the expected execution flow. Failures are not expected in this example.

Create and start the Meter. Run stuff if all necessary conditions were met. Confirm success with ok() or ok(FlowIdentifier). Report conditions that hinder execution with reject(RejectionIdentifier).

**Example:** Executed a database update depending on user permissions.

	final Meter m3 = MeterFactory.getMeter(logger, "example3").start();
	if (user has update permissions) {
		// Update database
		m3.ok();
	} else { 
		m3.reject("Unauthorized");
	}