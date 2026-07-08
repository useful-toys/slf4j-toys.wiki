# Use Case: On-Demand Monitoring with `WatcherServlet`

For web applications, `slf4j-toys` provides `WatcherServlet` (Jakarta `jakarta.servlet` API) and `WatcherJavaxServlet`
(legacy `javax.servlet` API) — identical in behavior, pick whichever matches your servlet container — as a simple way
to trigger a health check on-demand via an HTTP GET request. This is useful for:

* **Manual Checks**: An administrator can access the URL to get an immediate snapshot of the application's health.
* **Automated Probes**: An external monitoring system (like a load balancer or a health checker) can periodically call
  the URL.

Each servlet **creates and owns its own `Watcher` instance** during `init(ServletConfig)`. When the servlet's URL is
accessed, it runs that instance, causing the current system status to be printed to the logs. Concurrent requests to
the same servlet instance are serialized internally, so `Watcher.run()` never executes concurrently.

By default the watcher is named after `WatcherConfig.name` (system property `slf4jtoys.watcher.name`, defaulting to
`"watcher"`). You can override the name for this specific servlet mapping — independently of the global
`WatcherConfig` default — via the `slf4jtoys.watcher.name` `<init-param>` in `web.xml`. All other watcher settings
(logger prefixes/suffixes, data logger flag) are read from `WatcherConfig` when the servlet initializes.

You can register the servlet in your application's `web.xml` deployment descriptor.

```xml
<servlet>
    <servlet-name>WatcherServlet</servlet-name>
    <servlet-class>org.usefultoys.slf4j.watcher.WatcherServlet</servlet-class>
    <!-- Optional: override the watcher logger name for this mapping; defaults to WatcherConfig.name -->
    <init-param>
        <param-name>slf4jtoys.watcher.name</param-name>
        <param-value>my-servlet-watcher</param-value>
    </init-param>
</servlet>
<servlet-mapping>
    <servlet-name>WatcherServlet</servlet-name>
    <url-pattern>/admin/health-check</url-pattern>
</servlet-mapping>
```

For a `javax.servlet` container, use `org.usefultoys.slf4j.watcher.WatcherJavaxServlet` as the `<servlet-class>`
instead — the rest of the configuration, including the init-param, is identical.

## :Warning: Security Warning

**It is critical to protect this endpoint.** Exposing an application's internal status to the public can be a security
risk. Ensure that only authorized users or systems can access this URL.

You should protect this servlet using the security mechanisms of your framework or application server, for example, by:

* Requiring a specific user role (`<security-constraint>`).
* Restricting access to specific IP addresses.
* Placing it behind a firewall or API gateway that handles authentication and authorization.
