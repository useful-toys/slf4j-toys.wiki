In order to ease your parsing implementation, SLF4J-TOS provides methods that recognize and parse a log `Meter` or `Watcher` line to a value object.

`MeterData` is the value object for TRACE messages produces by `Meter`. 
`WatcherData` is the value object for TRACE messages produces by `Watcher`. 
Both contain a `read(String logMessage)` method that recognizes a log message.
If the logMessage contains a valid `W{...}` or `M{...}` structure, it copies all attributes into the object properties and returns `true`. Otherwise, it keep the object unmodified and returns false.

Following example parses a log file and extracts `Meter` and `Watcher` TRACE messages.

    /* Value objects that temporarily keep parsed attributes. */
    final MeterData meterData = new MeterData();
    final WatcherData watcherData = new WatcherData();
    String line;
    try (BufferedReader reader = new BufferedReader(new FileReader(logFileName))) {
        while ((line = reader.readLine()) != null) {
            if (meterData.read(line)) {
                /* line contains a valid M{...} structure. Values were copied into metarData.
                   Do something with meterData. */
            } else if (meterData.read(line)) {
                /* line contains a valid M{...} structure. Values were copied into metarData.
                   Do something with meterData. */
            }
        }
    } catch (IOException ex) {
        Logger.getLogger(Parser.class.getName()).log(Level.SEVERE, null, ex);
    }

