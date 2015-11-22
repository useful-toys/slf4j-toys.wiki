This page suggests **Meter** logging patterns to report context at different moments of your operation.

### About Context

The *context* is a set of key-value tuples or single keys. They may represent any relevant information like input parameters, relevant calculations, current state and return values. The context is reported at the end of the message sent to logger.

### Coding Pattern

Create the Meter. Before starting, report input parameters and initial state with ctx(). Start the Meter and run stuff. Report relevant outcomes and state changes with ctx(). A the end, report output parameters and final state with ctx(), too.

### Code example

Following example searches for the best date:

	final Meter m = MeterFactory.getMeter(logger, "findBestFit")
		.ctx("criteria", criteria).start();
	// Do something and count results
	// ...
	m.ctx("quantity", count);
	// Calculate best fit
	// ...
	m.ctx("best", bestResultSet).ok();

The log messages will look like:

	[main] DEBUG example - Started: example/findBestFit; 9,2ms; 3,6MB; criteria=Bob
	[main] INFO example - OK: example/findBestFit; 61,1ms; 3,9MB; quantity=5; best=Alice

### Readability advices

For readability, keys should be short, one-word string identifiers. Values should be short representations of the value or object. By default, the *ctx(...)* method calls *toString()* to render the value representation.

Most IDEs allow automatic generation of toString() implementations. Prefer reporting only one or tro

        @Override
        public String toString() {
            return "UserEntity{" + "id=" + this.getID() + ", login=" + this.getLogin() + '}';
        }

### Readability optimization

The context key/value pairs or single keys are reported at the same order as ctx() methods were called. A context entry 
only once, event if the Meter sends more than one message to the logger. For example, if logger level is DEBUG:

	[main] DEBUG example - Started: example/findBestFit; 9,2ms; 3,6MB; criteria=Bob
	[main] INFO example - OK: example/findBestFit; 61,1ms; 3,9MB; quantity=5; best=Alice

But if logger level is INFO:

	[main] INFO example - OK: example/findBestFit; 61,1ms; 3,9MB; criteria=Bob, quantity=5; best=Alice

### All together

	final Meter m = MeterFactory.getMeter(logger, "operationName")
		.ctx("input1", inputParameter1)
		.ctx("input2", inputParameter2)
		.ctx("initial1", initialState1)
		.ctx("initial2", initialState2).start();
	try {
		if (! business rule 1) {
			m.reject("Rule1");
			return;
		}
		// Do some business logic
		m.ctx("quantity", count);
		if (! business rule 2) {
			m.reject("Rule2");
			return;
		}
		// Do some business logic
		m.ctx("output1", result1)
		.ctx("output2", result2)
		.ctx("final1", finalState1)
		.ctx("final2", finalState2).ok();
	} catch (RuntimeException e) {
		m.fail(e);
		throw e;
	}