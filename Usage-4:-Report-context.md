This page suggests coding patterns to report context at different parts of your operation.

Context may be any information like input parameters, output parameters, relevant outcomes during execution and return values. The context is a map of key/value properties.

### Context

Create the Meter. Before starting, report input parameters with ctx(). Start the Meter and run stuff. Report relevant outcomes with ctx(). A the end, report output parameters or report values with ctx(), too.

Following example searches for the best date:

	final Meter m = MeterFactory.getMeter(logger, "operation")
		.ctx("criteria", criteria).start();
	// Run SQL query using criteria
	// Do something and count results
	m.ctx("quantity", count);
	// Find best fit
	m.ctx("best", bestResultSet).ok();

A call to ctx() is reported on the next message print to the log:

	[main] DEBUG example - Started: example/operation; 9,2ms; 3,6MB; criteria=Bob
	[main] INFO example - OK: example/operation; 61,1ms; 3,9MB; quantity=5; best=Alice

### All together

	final Meter m = MeterFactory.getMeter(logger, "operation")
		.ctx("criteria", criteria).start();
	try {
		// Run SQL query using criteria
		if (nothing found) {
			m.reject("NotFound");
			return;
		}
		// Do something and count results
		m.ctx("quantity", count);
		// Find best fit
		m.ctx("best", bestResultSet).ok();
	} catch (SQLException e) {
		m.fail(e);
		throw new IllegalStateException(e);
	}