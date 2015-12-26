The System Information Report is a summary about then environment running your application.
It is a convenience to understand the underlying JVM when investigating issues on your application.

### Features:

The System Information Report does not use native calls and is limited to data provided by the JVM itself. Following reports are available:

* **Physical system**: number o processors
* **Operating System**: name, architecture, version
* **User**: name, home directory
* **JVM**: vendor, version, directory
* **Memory**: maximum, allocated and used by JVM.
* **Calendar**: current timezone and its details, available timezones
* **Locale**: current locale and it's details, available locales
* **Charset**: current charset and it's details, available charsets
* **Network Interfaces**: name, addresses and it's details

### Usage pattern: default report

Call the `Session.runDefaultReport()` method. 

        Session.runDefaultReport();

The method prints to logger named `report`. It runs on the current thread and generated one report after the other. Depending on the JVM, it may take some time to obtain some information and the method call may block for some seconds. The network interfaces are not reported by default, as the may require up to minutes to be read.

The default report may be customized with system properties. The report is sent to the logger given by the `slf4jtoys.report.name` system property. Set following properties to `true` in order to include the respective report to `Session.runDefaultReport()`, or unset them or set them to `false`: `slf4jtoys.report.vm`, `slf4jtoys.report.fileSystem`, `slf4jtoys.report.memory`, `slf4jtoys.report.user`, `slf4jtoys.report.physicalSystem`, `slf4jtoys.report.operatingSystem`, `slf4jtoys.report.calendar`, `slf4jtoys.report.locale`, `slf4jtoys.report.charset`, `slf4jtoys.report.networkInterface`