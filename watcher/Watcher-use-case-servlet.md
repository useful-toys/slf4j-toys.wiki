# Watcher use case 4: On-Demand Monitoring with `WatcherServlet`

For web applications, `slf4j-toys` provides the `WatcherServlet`, a simple way to trigger a health check on-demand via
an HTTP GET request. This is useful for:

* **Manual Checks**: An administrator can access the URL to get an immediate snapshot of the application's health.
* **Automated Probes**: An external monitoring system (like a load balancer or a health checker) can periodically call
  the URL.

When the servlet's URL is accessed, it simply runs the default `Watcher` instance, causing the current system status to
be printed to the logs.

You can register the servlet in your application's `web.xml` deployment descriptor.

```xml

<servlet>
    <servlet-name>WatcherServlet</servlet-name>
    <servlet-class>org.usefultoys.slf4j.watcher.WatcherServlet</servlet-class>
</servlet>
<servlet-mapping>
<servlet-name>WatcherServlet</servlet-name>
<url-pattern>/admin/health-check</url-pattern>
</servlet-mapping>
```

## :Warning: Security Warning

**It is critical to protect this endpoint.** Exposing an application's internal status to the public can be a security
risk. Ensure that only authorized users or systems can access this URL.

You should protect this servlet using the security mechanisms of your framework or application server, for example, by:

* Requiring a specific user role (`<security-constraint>`).
* Restricting access to specific IP addresses.
* Placing it behind a firewall or API gateway that handles authentication and authorization.
