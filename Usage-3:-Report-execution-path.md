This page suggests coding patterns to report code flow of an operation.

Your business logic may execute one of many possible paths and report them using Meter. For example, the application may choose to update or to insert a record, depending if the it already exists or not.

Your business logic may also reject the operation as a whole and report this to Meter. For example, the application may reject to delete a record that is considered read-only.

### Successful path

Create and start the Meter. Run one operation or other, depending on some condition. Stop the Meter with ok(_PathIdentifier_), or with ok() for the default or most important path. The _PathIdentifier_ may be a string, an enumeration or any constant (final static) object with a reasonable toString() method.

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

Log messages if the operation decided to update:

	[main] DEBUG example - Started: example/example2; 24,8us; 1,5MB
	[main] INFO example - OK [Update]: example/example2; 2,0s; 1,5MB

### Rejection

Report expected conditions that hinder execution with reject(_RejectionIdentifier_). The _RejectionIdentifier_ may be a string, an enumeration, an exception or any constant (final static) object with a reasonable toString() method.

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
	[main] INFO example - REJECT [Unauthorized]: example/operation3; 13,1s; 1,6MB

### Successful path, rejection and failure all together

Both examples could be combined:

	final Meter m2 = MeterFactory.getMeter(logger, "operation").start();
	try {
		// Check if record exists in database	
		boolean exist = ...;
		if (exist) {
			// Insert record into database
			m2.ok("Insert");
		} else {
			// Update record in database
			m2.ok("Update");
		}
	} catch (UnauthorizedException e) {
		m2.reject(e);
	} catch (SQLException e) {
		m2.fail(e);
		throw new IllegalStateException(e);
	}