This page suggests **Meter** logging patterns to report code flow of an operation.

### Code Flow

Your business logic may execute one of many possible paths and report them using Meter. For example, the application may choose to update or to insert a record, depending if the it already exists or not.

Your business logic may also reject the operation due to unsatisfied business rules and report this situation to Meter. For example, the application may reject to update a record that after it has been marked as 'published'.

### Usage pattern 1

Create and start the Meter. Run one operation or other, depending on some state condition. Stop the Meter with `ok(PathIdentifier)`, or with just `ok() for the default or most common/important path. The _PathIdentifier_ may be a string, an enumeration or any constant (final static) object with a reasonable toString() method. The example below assumes that the record is inserted or updated.

	final Meter m = MeterFactory.getMeter(logger, "saveUser").start();
	// Check if record exists in database
	boolean exist = ...;
	if (exist) {
		// Insert record into database
		// ...
		m.ok("Insert");
		return;
	} 
	// Update record in database
	// ...
	m.ok("Update");

The log messages will look like:

	[main] DEBUG example - Started: example/example2; 24,8us; 1,5MB
	[main] INFO example - OK [Update]: example/example2; 2,0s; 1,5MB

### Usage pattern 2

Create and start the Meter. Run one operation or other, depending on some state condition, inform path identifier with `flow()`. Stop the Meter with `ok()`.

	final Meter m = MeterFactory.getMeter(logger, "saveUser").start();
	// Check if record exists in database
	boolean exist = ...;
	if (exist) {
		// Insert record into database
		// ...
		m.flow("Insert");
	} else {
		// Update record in database
		// ...
		m.flow("Update");
	}
	m.ok();

### Usage pattern for rejection

Create and start the meter. Report business rules that hinder execution with `reject(RejectionIdentifier)`. The _RejectionIdentifier_ may be a string, an enumeration, an exception or any constant (final static) object with a reasonable toString() method. The example executes a database update depending on user permissions:

	final Meter m = MeterFactory.getMeter(logger, "updateUser").start();
	if (no update permissions) {
		m.reject("Unauthorized");
		return;
	}
	// Update database
	// ...
	m.ok();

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

### Readability advices ###

For readability, _PathIdentifier_ and _RejectionIdentifier_ should be short strings. Hifens are more readable that camel-case: prefer "over-quota" than "overQuota". 

You may prefer declaring _PathIdentifier_ and _RejectionIdentifier_ as enums or strings constants instead of inline, hard-coded strings.

### Big example

An usage pattern putting everything together.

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