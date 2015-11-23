This page suggests **Meter** logging patterns to report values at different moments of your operation.

### Context

The *context* is a set of key-value tuples or single keys. They may represent any relevant information like input parameters, relevant calculations, current state and return values. The context entries are appended to the end of the next message sent to logger.

### Usage pattern

Create the Meter. Before starting, report input parameters and initial state with `ctx()`. Start the Meter and run stuff. Report relevant outcomes and state changes with `ctx()`. A the end, report output parameters and final state with `ctx()`, too.

### Code example

Following example searches for the best dating partner:

	final Meter m = MeterFactory.getMeter(logger, "findBestFit")
		.ctx("person", person).start();
	// Do something and count results
	// ...
	m.ctx("quantity", count);
	// Calculate best fit
	// ...
	m.ctx("best", bestResultSet).ok();

The log messages will look like:

	[main] DEBUG example - Started: example/findBestFit; 9,2ms; 3,6MB; person=Bob
	[main] INFO example - OK: example/findBestFit; 61,1ms; 3,9MB; quantity=5; best=Alice

### Readability advices

For readability, keys should be short, one-word string identifiers. Any characters is allowed, but characters like parentheses and punctuation are not recommended, as the decrease readability and add complexity to automatic log file parser. Hifens are more readable that camel-case: prefer "user-id" over "userId".

Values should be short representations of the value or object. By default, the `ctx(...)` method calls `toString()` to render the value representation. Automatic generation of `toString()` methods is usually very verbose. Prefer implementations that report only relevant attributes. If possible, do not return class name or prefer the simple class name.

Ideal `toString()` for Meter:

        @Override
        public String toString() {
            return '{' + "id=" + this.getID() + ", login=" + this.getLogin() + '}';
        }

Still reasonable for Meter:

        @Override
        public String toString() {
            return this.getClass().getSimpleName()+'{' + "id=" + this.getID() + ", login=" + this.getLogin() + '}';
        }

Not recommended for Meter, it will be difficult to read and will be very difficult to parse:

        @Override
        public String toString() {
            return this.getClass().getName()+'{' + "id=" + this.getID() + ", login=" + this.getLogin() + ", name=" + this.getName() + ", birth=" + this.getBirth() + ... + '}';
        }

### Considerations

The context entries are reported at the same order as `ctx()` methods were called. This guarantees that input parameters and initial state are reported before results and final state.

The context stores the string representation generated at the moment `ctx()` method was called. This prevents Meter from keeping internal references and interfering on objects lifecycle and garbage collection. This also guarantees that the context reports the correct state at the moment `ctx()` was called, as the value object may change it's state over time.

A context entry is reported only once, event if the Meter sends more than one message to the logger. For example, if logger level is DEBUG, `start()` will report a message with all preceding `ctx()` calls and `ok()` will report a message with all remaining `ctx()` calls.

	[main] DEBUG example - Started: example/findBestFit; 9,2ms; 3,6MB; person=Bob
	[main] INFO example - OK: example/findBestFit; 61,1ms; 3,9MB; quantity=5; best=Alice

But if logger level is INFO, all context is reported on a single message.

	[main] INFO example - OK: example/findBestFit; 61,1ms; 3,9MB; person=Bob, quantity=5; best=Alice

However, if `ctx()` is called again for the same key and after the message was sent to logger, the context entry will be reported on the next message with it's updated value.

After calling `ok()`, `reject()` or `fail()`, any further calls to `ctx()` are ignored as no more messages will be sent to logger.

### Big example

An usage pattern putting everything together.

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