## Checklist

**Monitor system-level resource utilization in real time**

For this prototype, we used the IBM Bluemix PaaS application development platform. Bluemix offers an app monitoring and analytics service which provides a built-in logging mechanism that produces log files for your apps as they run. The logs can show errors, warnings, and informational messages and can also be configured to log custom messages from your apps. To make sense of the logs and the availability of your apps, Bluemix offers the Monitoring and Analytics service, which monitors your application's performance and includes features for log analysis. The Monitoring and Analytics service provides several advantages:
* Instant visibility and transparency into your application's performance and health without the need to learn or deploy other tools
* Faster innovation, as you spend less time fixing bugs and addressing performance issues and more time developing new features
* Quick identification of the root cause of an issue, through the use of line-of-code diagnostics
* Faster time to resolution of your application's problems, as you can use embedded analytics to search log and metric data
* Reduced maintenance costs, as you can keep your application running with minimal effort

**Monitor system performance in real-time (e.g. response time, latency, throughput, and error rates)**

In addition to the Bluemix Monitoring and Analytics service, there are other tools that may be used for real-time performance monitoring. Bluemix lists the following services as potential solutions:
* New Relic
* Pingdom
* Datadog
* Uptime
* Sensu

**Ensure monitoring can measure median, 95th percentile, and 98th percentile performance**

The services listed above have many configurable performance monitoring parameters, analytics and reporting capabilities.

**Create automated alerts based on this monitoring**

The services listed above have automatic altering capabilities.

**Track concurrent users in real-time, and monitor user behaviors in the aggregate to determine how well the service meets user needs**

The services listed above allow for tracking of users in real-time and monitoring aggregate user behaviors.

**Publish metrics internally**

The services listed above provide capabilities to publish analytic results, reports and metrics.

**Publish metrics externally**

The services listed above provide capabilities to publish analytic results, reports and metrics.

**Use an experimentation tool that supports multivariate testing in production**

Multivariate and A/B testing in production is possible in the Bluemix environment.
