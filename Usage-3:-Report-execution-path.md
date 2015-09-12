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

Create and start the Meter. Run some operation or other, depending on some condition. Confirm success for each possible path with ok(_PathIdentifier_), or with ok() for the default or most important path. The _PathIdentifier_ may be a string, an enumeration or any constant (final static) object with a reasonable toString() method.

The example assumes that the database record is updated if it already exists.

	final Meter m2 = MeterFactory.getMeter(logger, "example2").start();
	// Check if record exists in database
	boolean exist = ...;
	if (exist) {
		// Insert record into database
		m2.ok("Insert");
	} else {
		// Update record in database
		m2.ok("Update");
	}

(you could have combined this example with the [try-with-resources statement](https://github.com/useful-toys/slf4j-toys/wiki/Usage-1:-Report-execution-time#try-with-resources-statement))

**Log messages:** (supposing the operation decided to update)

	[main] DEBUG example - Started: example/example2; 24,8us; 1,5MB
	[main] TRACE example - M{s=35309...;c=example;n=example2;p=1;...}
	[main] INFO example - OK [Update]: example/example2; 2,0s; 1,5MB
	[main] TRACE example - M{s=35309...;c=example;n=example2;p=1;r=OK;rf=Update;...}

### Reject path

Create and start the Meter. If all necessary conditions were met, run operation and confirm success with ok() or ok(FlowIdentifier). Report adverse conditions that hinder execution with reject(_RejectionIdentifier_). The _RejectionIdentifier_ may be a string, an enumeration, an exception or any constant (final static) object with a reasonable toString() method.

The example executes a database update depending on user permissions:

	final Meter m3 = MeterFactory.getMeter(logger, "example3").start();
	if (user has update permissions) {
		// Update database
		m3.ok();
	} else { 
		m3.reject("Unauthorized");
	}

Or, using a try-catch, where the exception is used as _RejectionIdentifier_.

	final Meter m3 = MeterFactory.getMeter(logger, "example3").start();
	try {
		// Update database
		m3.ok();
	} catch (UnauthorizedException e) {
		m3.reject(e);
	}

Log messages: (supposing the operation decided to reject)

	[main] DEBUG example - Started: example/operation3; 28,0us; 1,6MB
	[main] TRACE example - M{s=be937...;c=example;n=operation3;p=1;...}
	[main] INFO example - REJECT [Unauthorized]: example/operation3; 13,1s; 1,6MB
	[main] TRACE example - M{s=be937...;c=example;n=operation3;p=1;r=REJECT;rr=Unauthorized...}
