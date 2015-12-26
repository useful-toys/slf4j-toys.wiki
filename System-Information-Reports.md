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

The method prints to logger named `report`. It runs on the current thread and generated one report after the other. The file system and network interfaces are not reported by default, otherwise the method might take considerable amount of time.

The default report may be customized with system properties. The report is sent to the logger given by the `slf4jtoys.report.name` system property. Set following properties to `true` in order to include the respective report to `Session.runDefaultReport()`, or unset them or set them to `false`: `slf4jtoys.report.vm`, `slf4jtoys.report.fileSystem`, `slf4jtoys.report.memory`, `slf4jtoys.report.user`, `slf4jtoys.report.physicalSystem`, `slf4jtoys.report.operatingSystem`, `slf4jtoys.report.calendar`, `slf4jtoys.report.locale`, `slf4jtoys.report.charset`, `slf4jtoys.report.networkInterface`.

### Usage pattern: custom report

Generating the System Information Report by yourself has some advantages: your may control which logger outputs the report, which reports are printed and generate them in background and in parallel threads, as some reports may require considerable amount of time.

Create an executor of your choice and a logger, the call `Reporter.logReport(...)`. The method schedules each report on the executor for background/parallel execution and returns immediately.

        Executor executor = Executors.newFixedThreadPool(3);
        Reporter reporter = new Reporter(LoggerFactory.getLogger("customreport"));
        reporter.logDefaultReports(executor);

The file system and network interfaces are not reported by default, but the default report may be configured with system properties already explained above.

Or you may choose explicitly which reports to generate:

        Executor executor = Executors.newFixedThreadPool(3);
        Reporter reporter = new Reporter(LoggerFactory.getLogger("customreport"));
        executor.execute(reporter.new ReportPhysicalSystem());
        executor.execute(reporter.new ReportMemory());
        ...

### Example

```
[main] INFO report - Physical system
 - processors: 4

[main] INFO report - Operating System
 - architecture: amd64
 - name: Windows 7
 - version: 6.1
 - file separator: 5c
 - path separator: 3b
 - line separator: d

[main] INFO report - User:
 - name: (user name goes here)
 - home: C:\Users\(user name goes here)

[main] INFO report - Java Virtual Machine
 - vendor: Oracle Corporation
 - version: 1.8.0_66
 - installation directory: C:\Program Files\Java\jdk1.8.0_66\jre

[main] INFO report - Memory:
 - maximum allowed: 908,1MB
 - currently allocated: 62,4MB (845,7MB more available)
 - currently used: 2,6MB (59,8MB free)

[main] INFO report - File system root: C:\
 - total space: 119,9GB
 - currently free space: 21,3GB (21,3GB usable)

File system root: D:\
 - total space: 0B
 - currently free space: 0B (0B usable)

[main] INFO report - Calendar
 - current date/time: 26/12/2015 15:43:56 - default timezone: Fuso horário de Brasília (America/Sao_Paulo); DST=60min; observesDT=true; useDT=true; inDT=true; offset=-180min
 - available IDs: Africa/Abidjan; Africa/Accra; Africa/Addis_Ababa; Africa/Algiers; 
      Africa/Asmara; Africa/Asmera; Africa/Bamako; Africa/Bangui; Africa/Banjul; 
      Africa/Bissau; Africa/Blantyre; Africa/Brazzaville; Africa/Bujumbura; Africa/Cairo;
      ... 
      NET; NST; PLT; PNT; PRT; 
      PST; SST; VST; 
[main] INFO report - Locale
 - default locale: português (Brasil); language=português (pt); country=Brasil (BR); script= (); variant= ()
 - available locales: ; árabe (Emirados Árabes Unidos); árabe (Jordânia); árabe (Síria); 
      croata (Croácia); francês (Bélgica); espanhol (Panamá); maltês (Malta); espanhol (Venezuela); 
      búlgaro; chinês (Taiwan); italiano; coreano; ucraniano; 
      ...
      grego (Chipre); espanhol (México); russo (Rússia); espanhol (Honduras); chinês (Hong Kong, Região Admin. Especial da China); 
      norueguês (Noruega,Nynorsk); húngaro (Hungria); tailandês (Tailândia); árabe (Iraque); espanhol (Chile); 
      finlandês; árabe (Marrocos); irlandês (Irlanda); macedônio; turco (Turquia); 
      ...
      macedônio (Macedônia); bielo-russo (Belarus); esloveno (Eslovênia); espanhol (Peru); indonésio (Indonésia); 
      inglês (Reino Unido); 
[main] INFO report - Charset
 - default charset: UTF-8; name=UTF-8; canEncode=true
 - available charsets: Big5; Big5-HKSCS; CESU-8; EUC-JP; 
      EUC-KR; GB18030; GB2312; GBK; IBM-Thai; 
      IBM00858; IBM01140; IBM01141; IBM01142; IBM01143; 
      ...
      x-windows-50220; x-windows-50221; x-windows-874; x-windows-949; x-windows-950; 
      x-windows-iso2022jp; 
[main] INFO report - Network Interface lo:
 - display name: Software Loopback Interface 1
 - properties: mtu=-1; loopback; UP; multicast; 
 - hardware address: n/a
 - NET address (IPV4): 127.0.0.1
      host name: 127.0.0.1
      canonical host name : 127.0.0.1
      properties: loopback; reachable; 
 - NET address (IPV6): 0:0:0:0:0:0:0:1
      host name: 0:0:0:0:0:0:0:1
      canonical host name : 0:0:0:0:0:0:0:1
      properties: loopback; reachable; 

[main] INFO report - Network Interface net0:
 - display name: WAN Miniport (SSTP)
 - properties: mtu=-1; multicast; 
 - hardware address: n/a

[main] INFO report - Network Interface wlan0:
 - display name: Miniplaca de WLAN de meia altura DW1501 Wireless-N
 - properties: mtu=1500; UP; multicast; 
 - hardware address: 1C 65 9D 82 DD B5 
 - NET address (IPV4): 192.168.0.170
      host name: Lappisch
      canonical host name : Lappisch
      properties: site-local; reachable; 
 - NET address (IPV6): fe80:0:0:0:a9b8:134f:3bdd:f06b%wlan0
      host name: Lappisch
      canonical host name : Lappisch
      properties: link-local; reachable; 
```