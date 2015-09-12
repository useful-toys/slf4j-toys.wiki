This page suggests coding patterns to report context at different parts of your operation.

Context may be any information like input parameters, output parameters, relevant outcomes during execution and return values. The context is a map of key/value properties.

### Context

Create the Meter. Before starting, report input parameters with ctx(). Start the Meter and run stuff. Report relevant outcomes with ctx(). A the end, report output parameters or report values with ctx(), too.

	final Meter m = MeterFactory.getMeter(logger, "operation")
		.ctx("criteria", criteria).start();
	// Run SQL query using criteria
	// Do something and count results
	m.ctx("quantity", count);
	// Find best fit
	m.ctx("best", bestResultSet).ok();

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