# Logging as Streams

The primary motivation for this feature is to allow the creation of large, structured, or complex log messages as a single, cohesive log entry. Instead of generating many small log messages, you can use a stream to build a detailed, multi-line message. This is ideal for logging structured data, such as tables with aligned columns or comma-separated values (CSV). The resulting single log entry is easy to read and can be copied and pasted directly into other tools, like a spreadsheet, for more detailed analysis.

The secondary motivation is to allow logging of binary data (as long as certain conditions are met).

Using a `PrintStream` for logging is particularly convenient as it allows the use of familiar and powerful methods like `print`, `println`, and especially `printf` for string formatting with alignment and various data types.

The `LoggerFactory` provides `get<Level>PrintStream()` and `get<Level>OutputStream()` methods for all standard log levels (e.g., `getInfoPrintStream()`, `getDebugPrintStream()`).

> **Important:**
> The log message is buffered and written to the logger only when the stream is closed.

Usually, you would use a `try-with-resources` block to ensure the stream is closed.
Alternatively, Lombok's `@Cleanup` annotation can be used. While convenient, this approach can be less clear as it's not immediately obvious when the stream is closed.

## Use Case 1: Logging Tabular Data

Imagine you want to log a summary of processed records in a table format.

**Example:**
```java
import org.usefultoys.slf4j.LoggerFactory;
import org.slf4j.Logger;
import java.io.PrintStream;
import java.util.List;

public class ReportGenerator {
    private static final Logger logger = LoggerFactory.getLogger(ReportGenerator.class);

    public void generateProcessingReport(List<Record> records) {
        try (PrintStream infoStream = LoggerFactory.getInfoPrintStream(logger)) {
            infoStream.println("Processing Report:");
            infoStream.println("---------------------------------");
            infoStream.printf("%-10s | %-8s | %s%n", "ID", "STATUS", "MESSAGE");
            infoStream.println("---------------------------------");
            for (Record record : records) {
                infoStream.printf("%-10s | %-8s | %s%n", record.getId(), record.getStatus(), record.getMessage());
            }
            infoStream.println("---------------------------------");
        }
        // The try-with-resources block ensures the stream is closed,
        // and the entire buffered content is logged as one message.
    }
}
```
This produces a clean, single log entry that is much easier to read than multiple `logger.info()` calls.

## Use Case 2: Logging Hierarchical Data (Tree Format)

When a log message contains many fields or nested attributes, generating a single-line message can become cluttered and hard to read. A hierarchical representation, formatted as a tree, makes the message much more legible, even though it spans multiple lines.

**Example:**
Imagine an event is observed in the system. Instead of logging all its attributes individually or in a long line, you can log a tree-like structure.

```java
import org.usefultoys.slf4j.LoggerFactory;
import org.slf4j.Logger;
import java.io.PrintStream;
import java.util.UUID;

// Assume these record classes exist
record Origin(String ip, String country, String region, String clientId) {}
record EventDetails(String type, String code, String description) {}
record ObservedEvent(UUID uuid, Origin origin, EventDetails details) {}

public class EventProcessor {
    private static final Logger logger = LoggerFactory.getLogger(EventProcessor.class);

    public void process(ObservedEvent event) {
        // Log the complex event object in a readable, tree-like format.
        try (PrintStream infoStream = LoggerFactory.getInfoPrintStream(logger)) {
            infoStream.println("Observed System Event:");
            infoStream.printf("  %-12s: %s%n", "UUID", event.uuid());
            infoStream.println("  Origin:");
            infoStream.printf("    %-12s: %s%n", "IP Address", event.origin().ip());
            infoStream.printf("    %-12s: %s%n", "Country", event.origin().country());
            infoStream.printf("    %-12s: %s%n", "Region", event.origin().region());
            infoStream.printf("    %-12s: %s%n", "Client ID", event.origin().clientId());
            infoStream.println("  Event:");
            infoStream.printf("    %-12s: %s%n", "Type", event.details().type());
            infoStream.printf("    %-12s: %s%n", "Code", event.details().code());
            infoStream.printf("    %-12s: %s%n", "Description", event.details().description());
        }
        // The entire multi-line block is logged as a single, cohesive INFO message.
    }
}
```
This approach is far superior to a long, single-line log entry, as it preserves the structure and relationship of the data, making it much easier to debug and analyze.

## Use Case 3: Integrating with Stream-Based Libraries

This functionality is also perfect for integrating with legacy code or third-party libraries that are designed to write to a `PrintStream`. Instead of letting them write to the console (`System.out`), you can capture their output directly into your application's logs.

**Example:**
Imagine you are using a third-party library that provides a debugging utility to dump the state of a complex object to a stream.

```java
// A hypothetical third-party library class
class ThirdPartyJsonDebugger {
    public void debug(PrintStream ps) {
        ps.println("{");
        ps.println("  \"status\": \"active\",");
        ps.println("  \"values\": [1, 2, 3]");
        ps.println("}");
    }
}

// Your application code
import org.usefultoys.slf4j.LoggerFactory;
import org.slf4j.Logger;

public class MyService {
    private static final Logger logger = LoggerFactory.getLogger(MyService.class);
    private final ThirdPartyJsonDebugger jsonDebugger = new ThirdPartyJsonDebugger();

    public void doSomething() {
        logger.debug("About to perform a complex operation. Dumping object state for debugging:");

        // Get a PrintStream that writes to our logger at DEBUG level
        try (PrintStream debugStream = LoggerFactory.getDebugPrintStream(logger)) {
            // Pass the stream to the third-party library
            jsonDebugger.debug(debugStream);
        }
        // The entire JSON debug output is now in your logs as a single DEBUG message,
        // associated with the 'MyService' logger.
    }
}
```
This approach seamlessly integrates external, stream-based tools into your structured logging workflow, ensuring all diagnostic information is captured in one place.

## Use Case 4: Logging Binary Data (e.g., an Image)

This is a more advanced and specific use case. It allows you to log binary data, such as an image, directly through the logging framework. This can be useful for capturing dynamically generated images, like charts or QR codes, for debugging or archival purposes. The advantage of this approach is the ability to reuse the existing logging infrastructure for archiving evidence, avoiding the need to invent a parallel mechanism for storing such files.

> **Crucial Prerequisite:**
> This will only work if the logger is configured with a special appender that writes the raw binary data to a file. If the binary data is mixed with text-based log formatting (like timestamps, log levels, etc.), the resulting output will be corrupted and unusable as an image.
>
> You must configure your logging backend (e.g., Logback, Log4j2) to handle these specific log messages differently. Typically, this involves:
> 1.  Using a dedicated logger name for binary logging (e.g., `ImageLogger`).
> 2.  Assigning a `FileAppender` to this logger.
> 3.  Configuring the appender's layout/encoder to output *only* the message content, with no additional decorations. For Logback, you might use a pattern layout like `%m%n`.

**Example:**
Imagine you have a service that generates a QR code as a byte array. You want to log this QR code to a file for later inspection.

```java
// Your application code
import org.usefultoys.slf4j.LoggerFactory;
import org.slf4j.Logger;
import java.io.OutputStream;
import java.io.IOException;

public class QrCodeService {
    // A dedicated logger for binary image data
    private static final Logger imageLogger = LoggerFactory.getLogger("ImageLogger");

    // A hypothetical method that generates a QR code
    private byte[] generateQrCode(String data) {
        // ... image generation logic returns byte[] ...
        return new byte[100]; // Placeholder for generated image bytes
    }

    public void processAndLogQrCode(String data) {
        byte[] qrCodeBytes = generateQrCode(data);

        // Use an OutputStream for binary data
        try (OutputStream debugStream = LoggerFactory.getDebugOutputStream(imageLogger)) {
            debugStream.write(qrCodeBytes);
        } catch (IOException e) {
            imageLogger.error("Failed to log QR code image", e);
        }
        // When the stream is closed, the byte[] is passed to the logging framework.
        // The "ImageLogger" appender must be configured to write this data to a file
        // like "qrcode-123.png", without any text formatting.
    }
}
```

With the correct appender configuration, this code would result in a valid image file being created by the logging framework. This powerful feature allows for advanced auditing and debugging scenarios, but it requires careful setup.

## Conclusion

Logging as a stream transforms your logging framework from a simple text-output mechanism into a versatile and powerful tool. As demonstrated, this approach gracefully handles a wide variety of use cases, from simple multi-line messages and structured tabular data to complex hierarchical objects and even raw binary content.

By leveraging the familiar `PrintStream` and `OutputStream` APIs, you can create rich, readable, and contextually complete log entries, all while reusing the robust and configurable infrastructure of your existing logging system. This makes it an invaluable technique for advanced diagnostics, debugging, and data archival.
