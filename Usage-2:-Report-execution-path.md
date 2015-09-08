This page suggests coding patterns to report code flow of an operation. Your business logic may execute one of many possible paths and report them using Meter. For example, the application may choose to update or to insert a record, depending if the it already exists or not.

Your business logic may also reject the operation as a whole and report this to Meter. For example, the application may reject to delete a record that is considered read-only.

For simplicity, the examples do not report failure.

### Single execution path

Create and start the Meter. Run stuff. Confirm success with ok(). Recommended when only one path is possible.

	final Meter m1 = MeterFactory.getMeter(logger, "example1").start();
	// ...
	// run operation
	// ...
	m1.ok();	

(you could have combined this example with the [try-with-resources statement](https://github.com/useful-toys/slf4j-toys/wiki/Usage-1:-Report-execution-time#try-with-resources-statement))

### Multiple execution paths

Create and start the Meter. Run some operation or other, depending on some condition. Confirm success for each possible path with ok(FlowIdentifier), or with ok() for the default or most important path.

	final Meter m2 = MeterFactory.getMeter(logger, "example2").start();
	// Check if user exists in database
	if (user does not exist) {
		// Insert user into database
		m2.ok("Insert");
	} else {
		// Update user in database
		m2.ok("Update");
	}

(you could have combined this example with the [try-with-resources statement](https://github.com/useful-toys/slf4j-toys/wiki/Usage-1:-Report-execution-time#try-with-resources-statement))

**Log example:** (supposing the operation decided to update)

	[main] DEBUG example - Started: example/example2; 24,8us; 1,5MB
	[main] TRACE example - M{s=3530982f3fef4742b839d600eeb17ff5;c=example;n=example2;p=1;...}
	[main] INFO example - OK [Update]: example/example2; 2,0s; 1,5MB
	[main] TRACE example - M{s=3530982f3fef4742b839d600eeb17ff5;c=example;n=example2;p=1;r=OK;rf=Update;...}

### Reject path

Create and start the Meter. If all necessary conditions were met, run operation and confirm success with ok() or ok(FlowIdentifier). Report adverse conditions that hinder execution with reject(RejectionIdentifier).

**Example:** Executed a database update depending on user permissions.

	final Meter m3 = MeterFactory.getMeter(logger, "example3").start();
	if (user has update permissions) {
		// Update database
		m3.ok();
	} else { 
		m3.reject("Unauthorized");
	}